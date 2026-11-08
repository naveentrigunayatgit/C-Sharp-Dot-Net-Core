# ⚡ Section 10: Distributed Caching using Redis

> **🔰 Beginner Tip:** Imagine asking a librarian for the same book 1,000 times a day 📚. Instead of walking to the basement archive every single time (100ms), the librarian keeps a copy right on the front desk (less than 10ms)! That front desk is **Redis Cache**.

---

## 📌 10.1 Introduction to Caching (Theory)

### 🎬 Animated Explanation: The Cache-Aside Pattern

```mermaid
flowchart TD
    Req["🛒 Orders Service needs Product #123"] --> Check{"🔍 Is 'product:123'<br>in Redis Cache?"}
    Check -->|✅ CACHE HIT!<br>< 10ms| Fast["⚡ Return Product from Redis RAM"]
    Check -->|❌ CACHE MISS!| Slow["🌐 Call Products Microservice via HTTP<br>~100ms"]
    Slow --> Save["💾 Save 'product:123' in Redis<br>(with Expiration Timer)"]
    Save --> Return["📤 Return Product to Caller"]
```

### 🔄 Three Types of Caching

```
1️⃣ IN-MEMORY CACHING (Inside App Server RAM)
   ┌──────────────┐   ┌──────────────┐
   │ App Server 1 │   │ App Server 2 │
   │ [Cache: P1]  │   │ [Cache: ???] │ ◄── ❌ Server 2 doesn't see Server 1's cache!
   └──────────────┘   └──────────────┘

2️⃣ CENTRALIZED CACHING (Single Redis Server)
   ┌──────────────┐   ┌──────────────┐
   │ App Server 1 │   │ App Server 2 │
   └──────┬───────┘   └───────┬──────┘
          └─────────┬─────────┘
                    ▼
           ┌─────────────────┐
           │ ⚡ Redis Server  │ ◄── ✅ Shared across ALL instances & services!
           │ [Cache: P1, U1] │
           └─────────────────┘

3️⃣ DISTRIBUTED CACHING (Redis Cluster with Multiple Nodes)
   Central Redis Server manages Node 1 [Items 1-3], Node 2 [Items 4-8], Node 3 [Items 9-10]
   ──► Massive horizontal scalability! 🚀
```

| Caching Type | Speed | Shared Across Instances? | Scalability |
|-------------|-------|--------------------------|-------------|
| **In-Memory** | ⚡⚡⚡ Fastest | ❌ No | Low |
| **Centralized (Redis)** | ⚡⚡ Very Fast | ✅ Yes | Medium-High |
| **Distributed (Redis Cluster)** | ⚡⚡ Fast | ✅ Yes | Very High |

---

## 📌 10.2 Setting Up Redis in Docker Compose

### 📝 Adding Redis Container to `docker-compose.yml`

```yaml
services:
  # ... other containers ...

  redis:
    image: redis:latest
    container_name: redis
    ports:
      - "6379:6379" # Default Redis port: 6379
    volumes:
      - C:\microservices\redis-cache:/data # Persist cache snapshots
    networks:
      - ecommerce-network
```

Also expose `REDIS_HOST=redis` and `REDIS_PORT=6379` in the `orders-microservice` environment variables!

---

## 📌 10.3 Redis NuGet Package & Registration

### 📦 NuGet Packages (in Orders Business Logic Layer)
```
📦 Microsoft.Extensions.Caching.StackExchangeRedis (v8.0.6)
   └── Automatically installs StackExchange.Redis (low-level driver)
```

> 💡 **Why `Microsoft.Extensions.Caching.StackExchangeRedis`?** It gives us the unified **`IDistributedCache`** interface! Whether you use single-node Redis or a massive Redis Cluster, your C# code stays 100% identical.

### 📝 Registering Redis in `DependencyInjection.cs`

```csharp
// Orders Microservice: BusinessLogicLayer/DependencyInjection.cs
services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = $"{configuration["REDIS_HOST"]}:{configuration["REDIS_PORT"]}";
    // Resolves to "redis:6379"
});
```

---

## 📌 10.4 Reading & Writing to Redis Cache

### 🎬 How Keys & Values Are Stored in Redis

```
Redis is a KEY-VALUE Dictionary in RAM:
┌──────────────────────────┬──────────────────────────────────────────────────┐
│ 🔑 KEY                   │ 📄 VALUE (JSON String)                           │
├──────────────────────────┼──────────────────────────────────────────────────┤
│ "product:9f8b-4a1c..."   │ {"ProductID":"9f8b...","ProductName":"Laptop"}   │
│ "user:3c2d-8b7e..."      │ {"UserID":"3c2d...","PersonName":"Alice"}        │
└──────────────────────────┴──────────────────────────────────────────────────┘
```

### 📝 Complete Code in `ProductsMicroserviceClient.cs`

```csharp
public class ProductsMicroserviceClient
{
    private readonly HttpClient _httpClient;
    private readonly IDistributedCache _distributedCache;

    public ProductsMicroserviceClient(
        HttpClient httpClient, 
        IDistributedCache distributedCache)
    {
        _httpClient = httpClient;
        _distributedCache = distributedCache;
    }

    public async Task<ProductDTO?> GetProductByProductID(Guid productID)
    {
        // 1️⃣ Check Redis Cache first!
        string cacheKey = $"product:{productID}";
        string? cachedProduct = await _distributedCache.GetStringAsync(cacheKey);

        if (cachedProduct != null)
        {
            // ✅ CACHE HIT! Deserialize and return immediately (<10ms)
            return JsonSerializer.Deserialize<ProductDTO>(cachedProduct);
        }

        // 2️⃣ CACHE MISS: Make HTTP request to Products Microservice
        HttpResponseMessage response = await _httpClient
            .GetAsync($"/api/products/search/product-id/{productID}");

        if (!response.IsSuccessStatusCode)
        {
            if (response.StatusCode == HttpStatusCode.ServiceUnavailable)
            {
                // Fallback returns 503 ServiceUnavailable so we DON'T cache dummy data!
                return await response.Content.ReadFromJsonAsync<ProductDTO>();
            }
            // ... handle 404/400 ...
        }

        ProductDTO? product = await response.Content.ReadFromJsonAsync<ProductDTO>();

        // 3️⃣ Store valid product in Redis Cache with Expiration Policy!
        if (product != null)
        {
            string productJson = JsonSerializer.Serialize(product);
            var cacheOptions = new DistributedCacheEntryOptions()
                .SetAbsoluteExpiration(TimeSpan.FromSeconds(300)) // Max 5 min lifetime
                .SetSlidingExpiration(TimeSpan.FromSeconds(100)); // Reset timer if accessed within 100s

            await _distributedCache.SetStringAsync(cacheKey, productJson, cacheOptions);
        }

        return product;
    }
}
```

### 🎬 Absolute vs Sliding Expiration

```
⏱️ SLIDING EXPIRATION (e.g., 100 seconds):
   If someone reads the cached item at 80s, the timer resets to 100s!
   If nobody reads it for 100s straight ──► Deleted from cache! 🗑️

🛑 ABSOLUTE EXPIRATION (e.g., 300 seconds):
   Even if people keep reading it every second, after 300s (5 mins) total,
   it is FORCIBLY deleted so stale data doesn't live forever! 🗑️
```

> **⚠️ Critical Gotcha (Don't Cache Dummy Fallback Data!):**
> In Section 9, our Fallback Policy returned `200 OK` with `"Temporarily Unavailable"`. If Redis sees `200 OK`, it would cache the fake data!
> **Solution:** Change Fallback Policy status code to `503 ServiceUnavailable` so `ProductsMicroserviceClient` returns the fallback data to the user **without** writing it into Redis!

### 📝 Key Takeaways
- [ ] **Caching** stores frequently read `GET` responses in RAM to avoid slow network/database roundtrips
- [ ] Use **`IDistributedCache`** with `Microsoft.Extensions.Caching.StackExchangeRedis`
- [ ] Always follow a consistent naming convention for keys: `"product:{productID}"` and `"user:{userID}"`
- [ ] Combine **Sliding Expiration** (keeps hot items alive) and **Absolute Expiration** (prevents infinite stale data)
- [ ] Never cache fallback/dummy responses (use `503 ServiceUnavailable` to distinguish fallback from real data)

> 🚀 **Next:** How do clients talk to all our microservices through a single unified door? **API Gateway using Ocelot**!
