# 🚪 Section 11: API Gateway using Ocelot

> **🔰 Beginner Tip:** Think of an **API Gateway** like the front reception desk of a giant hotel 🏨. Guests (Angular/Mobile apps) don't need to know the room numbers or internal phone extensions of Housekeeping, Kitchen, or Billing. They just call **Reception (`localhost:4000/gateway/...`)**, and Reception routes the call to the right department!

---

## 📌 11.1 Introduction to API Gateway (Theory)

### 🎬 Animated Explanation: Before vs After API Gateway

```
❌ WITHOUT API GATEWAY (Chaos for Frontend Developers!):
Angular App ──► http://users-service:9090/api/auth/login
Angular App ──► http://products-service:8080/api/products
Angular App ──► http://orders-service:7070/api/orders
😰 Frontend has to track every microservice's hostname & port!

✅ WITH API GATEWAY (Single Unified Entry Point!):
                          ┌──────────────────────┐
                          │   🚪 API GATEWAY      │
                          │   (Ocelot :4000)     │
Angular App ─────────────►│                      ├──► 👤 Users Service (:8080)
http://localhost:4000/    │ • Routing            ├──► 📦 Products Service (:8080)
  gateway/orders          │ • Rate Limiting      └──► 🛒 Orders Service (:8080)
  gateway/products        │ • Caching            │
  gateway/users           │ • Polly QoS          │
                          └──────────────────────┘
```

### 🌟 Key Benefits of an API Gateway
1. **Single Point of Entry:** Clients & microservices only talk to ONE base URL.
2. **Location Transparency:** Hide internal container names and ports (`orders-microservice.api:8080`) from the outside world.
3. **Cross-Cutting Concerns in One Place:**
   - 🛡️ **Rate Limiting** (prevent DDoS / API abuse)
   - ⚡ **Response Caching** (cache full endpoint responses at the gateway)
   - 🔄 **QoS / Fault Tolerance** (Polly retries, timeouts, circuit breakers)
   - 🔐 **Authentication & Authorization**

---

## 📌 11.2 Upstream vs Downstream Routes

### 🎬 Understanding Upstream & Downstream

```mermaid
flowchart LR
    Client["🖥️ Client App"] -->|1. Request to UPSTREAM<br>http://localhost:4000/gateway/orders| GW["🚪 Ocelot API Gateway"]
    GW -->|2. Forwards to DOWNSTREAM<br>http://orders-microservice.api:8080/api/orders| Service["🛒 Orders Microservice"]
```

| Term | Meaning | Example |
|------|---------|---------|
| **⬆️ Upstream** | The public URL exposed BY the API Gateway TO clients | `/gateway/orders` |
| **⬇️ Downstream** | The internal URL of the target microservice that Ocelot forwards to | `/api/orders` on `orders-microservice.api:8080` |

---

## 📌 11.3 Setting Up Ocelot in ASP.NET Core

### 📦 Step 1: Create Project & Install NuGet Packages
1. Create an **ASP.NET Core Empty** project named `ApiGateway`.
2. Install NuGet packages:
   - `Ocelot` (v23.3.x)
   - `Ocelot.Provider.Polly` (v23.3.x) — for QoS Fault Tolerance
   - `Ocelot.Cache.CacheManager` (v23.3.x) — for File/Response Caching

### 📝 Step 2: Configure `Program.cs`

```csharp
var builder = WebApplication.CreateBuilder(args);

// 1️⃣ Load ocelot.json configuration file
builder.Configuration.AddJsonFile("ocelot.json", optional: false, reloadOnChange: true);

// 2️⃣ Add Ocelot + Polly + CacheManager to DI container
builder.Services
    .AddOcelot()
    .AddPolly()
    .AddCacheManager(x => x.WithDictionaryHandle());

var app = builder.Build();

// 3️⃣ Enable Ocelot Middleware in pipeline
await app.UseOcelot();

app.Run();
```

---

## 📌 11.4 Configuring `ocelot.json` (Routes, QoS, Rate Limits, Caching)

### 📝 Complete `ocelot.json` Example

```json
{
  "Routes": [
    {
      "UpstreamPathTemplate": "/gateway/Orders",
      "DownstreamPathTemplate": "/api/Orders",
      "DownstreamScheme": "http",
      "DownstreamHostAndPorts": [
        {
          "Host": "orders-microservice.api",
          "Port": 8080
        }
      ],
      "UpstreamHttpMethod": [ "GET", "POST", "OPTIONS" ],
      "FileCacheOptions": {
        "TtlSeconds": 30,
        "Region": "Orders"
      }
    },
    {
      "UpstreamPathTemplate": "/gateway/Products",
      "DownstreamPathTemplate": "/api/Products",
      "DownstreamScheme": "http",
      "DownstreamHostAndPorts": [
        {
          "Host": "products-microservice",
          "Port": 8080
        }
      ],
      "UpstreamHttpMethod": [ "GET", "POST", "PUT", "OPTIONS" ],
      "QoSOptions": {
        "ExceptionsAllowedBeforeBreaking": 3,
        "DurationOfBreak": 100000,
        "TimeoutValue": 5000,
        "RetryCount": 3,
        "RetryOnServerError": true
      },
      "RateLimitOptions": {
        "ClientWhitelist": [ "Client1", "Client2" ],
        "EnableRateLimiting": true,
        "Period": "1m",
        "PeriodTimespan": 30,
        "Limit": 3
      }
    },
    {
      "UpstreamPathTemplate": "/gateway/Users/{userID}",
      "DownstreamPathTemplate": "/api/Users/{userID}",
      "DownstreamScheme": "http",
      "DownstreamHostAndPorts": [
        {
          "Host": "users-microservice",
          "Port": 8080
        }
      ],
      "UpstreamHttpMethod": [ "GET" ]
    }
  ],
  "GlobalConfiguration": {
    "BaseUrl": "http://localhost:4000",
    "RateLimitOptions": {
      "ClientIdHeader": "Client-Id",
      "HttpStatusCode": 429
    }
  }
}
```

> **⚠️ Browser CORS Tip:** Always include `"OPTIONS"` in `UpstreamHttpMethod` for routes that accept `POST`, `PUT`, or `DELETE`! Browsers send an HTTP `OPTIONS` preflight handshake before making cross-origin state-changing requests.

---

## 📌 11.5 Deep Dive: Polly QoS, Rate Limiting & Caching in Ocelot

### 🎬 1. Polly Quality of Service (`QoSOptions`) — Zero C# Code Needed!
```
"QoSOptions": {
  "ExceptionsAllowedBeforeBreaking": 3,  ──► Open Circuit Breaker after 3 errors
  "DurationOfBreak": 100000,             ──► Keep Circuit Open for 100s (100,000ms)
  "TimeoutValue": 5000,                  ──► Timeout after 5s (5,000ms)
  "RetryCount": 3,                       ──► Retry 3 times before failing
  "RetryOnServerError": true             ──► Retry on HTTP 500 errors
}
```

### 🎬 2. Rate Limiting (`RateLimitOptions`) — Prevent API Abuse!
```
Scenario: Limit = 3 requests per 1 minute ("1m"), PeriodTimespan = 30s

Request 1 (00:05) ──► ✅ 200 OK
Request 2 (00:10) ──► ✅ 200 OK
Request 3 (00:15) ──► ✅ 200 OK
Request 4 (00:20) ──► 🚫 429 Too Many Requests! (Blocked at Gateway!)
... Wait 30 seconds (PeriodTimespan) ...
Request 5 (00:51) ──► ✅ 200 OK (Counter Reset!)

🔓 VIP Bypass: Any request with header "Client-Id: Client1" bypasses rate limits!
```

### 🎬 3. Response Caching (`FileCacheOptions`)
```
"FileCacheOptions": { "TtlSeconds": 30, "Region": "Orders" }
├── 1st Request to /gateway/Orders ──► Calls Orders Service (~13ms) & caches JSON
├── 2nd Request within 30 seconds  ──► Served directly by Ocelot (~6ms)! ⚡
└── After 30 seconds (TTL expires) ──► Cache invalidated, fetches fresh data
```

### 📝 Key Takeaways
- [ ] **Ocelot** is a lightweight, JSON-driven API Gateway for .NET microservices
- [ ] **Upstream** = client-facing route (`/gateway/...`); **Downstream** = internal container route (`/api/...`)
- [ ] Always include `"OPTIONS"` in `UpstreamHttpMethod` for browser CORS compatibility
- [ ] Configure **Polly** (`QoSOptions`), **Rate Limiting** (`RateLimitOptions`), and **Caching** (`FileCacheOptions`) declaratively in `ocelot.json`
- [ ] Even inter-service calls (`Orders` → `Users`) can route through the API Gateway to decouple hostnames!

> 🚀 **Next:** What if Products Service updates a product name or deletes a product? How does Orders Service invalidate its cache or update records **without** waiting? **Async Microservice Communication using RabbitMQ**!
