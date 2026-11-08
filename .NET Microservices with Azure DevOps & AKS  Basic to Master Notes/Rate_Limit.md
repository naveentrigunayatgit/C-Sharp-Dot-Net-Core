Here is a comprehensive guide to understanding and implementing rate limiting in .NET Core, from foundational concepts to advanced production patterns. This content is structured as a Markdown (`.mf` / `.md`) file, which you can save and use directly.

---

# Rate Limiting in .NET Core: From Scratch to Advanced

## 1. What Is Rate Limiting and Why Does It Matter?

Rate limiting is the practice of controlling how many requests a client can make to your API within a given time frame. Without it, a single misbehaving client—whether malicious or simply buggy—can overwhelm your infrastructure, causing slowdowns or outages for everyone else. ASP.NET Core 7.0 introduced **built-in rate limiting middleware**, eliminating the need for third-party packages in most scenarios.

The middleware sits in the request pipeline and decides whether to forward a request to your application logic or reject it with an HTTP `429 Too Many Requests` status. A typical flow can be visualized as:

```mermaid
flowchart LR
    C1[Client 1] --> RL{Rate Limiter}
    C2[Client 2] --> RL
    C3[Attacker] --> RL
    RL -->|Allowed| API[API Server]
    RL -->|429 Rejected| C3
```

This simple gatekeeping mechanism provides several benefits:

- **Prevents abuse** – stops bad actors from hammering your API.
- **Ensures fairness** – no single client can monopolize resources.
- **Protects costs** – prevents runaway cloud bills from unexpected traffic.
- **Improves reliability** – keeps your API responsive under load.

---

## 2. The Four Built‑In Algorithms (with “Animation” via Diagrams)

ASP.NET Core provides four rate limiting algorithms. Each behaves differently and is suited to different scenarios. Below, each is explained with a conceptual diagram that acts as a static “animation” of its behavior.

### 2.1 Fixed Window Limiter

**Concept:** A counter resets at fixed intervals (e.g., every 10 seconds). If the limit is 10 requests per 10 seconds, the 11th request within that window is rejected.

**Diagram (simulating request flow over time):**

```mermaid
gantt
    title Fixed Window: 5 requests per 10 seconds
    dateFormat  X
    axisFormat  %s
    section Window 1 (0-10s)
    Request 1 : 0, 1
    Request 2 : 1, 1
    Request 3 : 2, 1
    Request 4 : 3, 1
    Request 5 : 4, 1
    Request 6 (Rejected) : 5, 1
    section Window 2 (10-20s)
    Counter Reset : 10, 1
    Request 1 : 11, 1
    Request 2 : 12, 1
```

**Configuration in C#:**

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("fixed", config =>
    {
        config.PermitLimit = 10;
        config.Window = TimeSpan.FromSeconds(10);
        config.QueueLimit = 2; // Allow 2 requests to wait
    });
});
```

**Best for:** Simple API throttling where occasional bursts at window boundaries are acceptable.

---

### 2.2 Sliding Window Limiter

**Concept:** The window is divided into segments, and the limit is calculated across the segments that fall within the sliding window. This smooths out the boundary‑burst problem of fixed windows.

**Diagram (sliding window with 3 segments):**

```mermaid
timeline
    title Sliding Window: 6 requests per 15s (3 segments of 5s)
    section Window at t=10s
        5s-10s : 2 requests
        10s-15s : 4 requests
    section Window at t=15s
        10s-15s : 4 requests
        15s-20s : 1 request
    section Window at t=20s
        15s-20s : 1 request
        20s-25s : 3 requests
```

The limiter continuously “slides” forward, dropping expired segments and incorporating new ones. This prevents a client from exploiting the reset boundary of a fixed window.

**Configuration:**

```csharp
options.AddSlidingWindowLimiter("sliding", config =>
{
    config.PermitLimit = 10;
    config.Window = TimeSpan.FromSeconds(10);
    config.SegmentsPerWindow = 5; // 5 segments of 2 seconds each
});
```

**Best for:** Smoother traffic control where boundary bursts must be avoided.

---

### 2.3 Token Bucket Limiter

**Concept:** Imagine a bucket that holds tokens. Each request consumes one token. Tokens are replenished at a fixed rate. If the bucket is empty, requests are rejected (or queued). This allows short bursts (as long as tokens are available) while enforcing an average rate over time.

**Diagram (bucket filling and draining):**

```mermaid
stateDiagram-v2
    [*] --> BucketFull: Tokens = Capacity (e.g., 8)
    BucketFull --> RequestArrives: Request consumes 1 token
    RequestArrives --> BucketNotEmpty: Tokens > 0
    BucketNotEmpty --> RequestArrives: Another request
    RequestArrives --> BucketEmpty: Tokens = 0
    BucketEmpty --> Rejected: Request rejected (429)
    BucketEmpty --> Refill: Timer ticks (e.g., every 5s)
    Refill --> BucketNotEmpty: Add N tokens (e.g., 2)
    BucketNotEmpty --> BucketFull: Tokens reach capacity
```

**Configuration:**

```csharp
options.AddTokenBucketLimiter("token", config =>
{
    config.TokenLimit = 8;               // Maximum burst
    config.TokensPerPeriod = 2;          // Refill rate
    config.ReplenishmentPeriod = TimeSpan.FromSeconds(5);
    config.AutoReplenishment = true;
});
```

**Best for:** APIs that need to allow controlled bursts (e.g., batch operations) while maintaining a steady average rate.

---

### 2.4 Concurrency Limiter

**Concept:** Unlike the previous algorithms, the concurrency limiter does not care about time—it limits the number of **simultaneous** requests. If the limit is 10, the 11th concurrent request is rejected (or queued) until one of the active requests completes.

**Diagram (simultaneous requests):**

```mermaid
sequenceDiagram
    participant Client
    participant Limiter
    participant API
    Client->>Limiter: Request A
    Limiter->>API: Forward (active=1)
    Client->>Limiter: Request B
    Limiter->>API: Forward (active=2)
    Client->>Limiter: Request C
    Limiter->>API: Forward (active=3)
    Note over Limiter: Limit = 3 reached
    Client->>Limiter: Request D
    Limiter-->>Client: 429 Too Many Requests
    API-->>Limiter: Request A completes (active=2)
    Client->>Limiter: Request E
    Limiter->>API: Forward (active=3)
```

**Configuration:**

```csharp
options.AddConcurrencyLimiter("concurrent", config =>
{
    config.PermitLimit = 3;
    config.QueueLimit = 1; // Allow 1 request to queue
});
```

**Best for:** Protecting slow or expensive resources (e.g., database operations, file processing) where the concern is parallel load rather than request frequency.

---

## 3. Setting Up the Middleware (From Scratch)

To enable rate limiting in an ASP.NET Core application, you need to register the services and add the middleware to the pipeline.

### 3.1 Basic Global Limiter

The simplest setup is a global limiter that applies to all requests. The following example limits each IP address to 100 requests per minute using a fixed window:

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

    options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
        RateLimitPartition.GetFixedWindowLimiter(
            partitionKey: context.Connection.RemoteIpAddress?.ToString() ?? "anonymous",
            factory: _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 100,
                Window = TimeSpan.FromMinutes(1)
            }));
});

var app = builder.Build();

app.UseRateLimiter(); // Must be placed early in the pipeline

app.MapGet("/api/data", () => "Hello, World!");

app.Run();
```

**Important:** `RemoteIpAddress` is only reliable if your app is correctly configured behind a proxy or CDN. Otherwise, all users may appear to share the same IP, or the IP may be spoofable.

### 3.2 Applying Named Policies to Endpoints

Instead of a global limiter, you can define named policies and attach them to specific endpoints or controllers.

```csharp
builder.Services.AddRateLimiter(options =>
{
    options.AddFixedWindowLimiter("public", cfg =>
    {
        cfg.PermitLimit = 10;
        cfg.Window = TimeSpan.FromSeconds(10);
    });

    options.AddSlidingWindowLimiter("authenticated", cfg =>
    {
        cfg.PermitLimit = 100;
        cfg.Window = TimeSpan.FromMinutes(1);
        cfg.SegmentsPerWindow = 4;
    });
});

// In endpoint configuration:
app.MapGet("/api/public/search", SearchHandler)
   .RequireRateLimiting("public");

app.MapGet("/api/products", GetProductsHandler)
   .RequireRateLimiting("authenticated");

// Exempt an endpoint:
app.MapGet("/health", () => Results.Ok())
   .DisableRateLimiting();
```

You can also use attributes on controllers:

```csharp
[EnableRateLimiting("fixed")]
public class ProductsController : ControllerBase
{
    [DisableRateLimiting]
    public IActionResult HealthCheck() => Ok();
}
```

---

## 4. Advanced Topics

### 4.1 Partitioned Rate Limiting (Per‑User, Per‑API‑Key, Per‑Endpoint)

Partitioning allows you to apply different limits to different groups of clients. The partition key determines which limiter bucket is used.

**Per User Identity:**

```csharp
options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
    RateLimitPartition.GetFixedWindowLimiter(
        partitionKey: context.User.Identity?.Name ?? "anonymous",
        factory: _ => new FixedWindowRateLimiterOptions
        {
            PermitLimit = 100,
            Window = TimeSpan.FromMinutes(1)
        }));
```

**Per API Key (with tiered limits):**

```csharp
options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
{
    string apiKey = context.Request.Headers["X-API-Key"].ToString() ?? "no-key";
    return apiKey switch
    {
        "premium-key" => RateLimitPartition.GetFixedWindowLimiter(
            apiKey, _ => new FixedWindowRateLimiterOptions { PermitLimit = 1000, Window = TimeSpan.FromMinutes(1) }),
        _ => RateLimitPartition.GetFixedWindowLimiter(
            apiKey, _ => new FixedWindowRateLimiterOptions { PermitLimit = 100, Window = TimeSpan.FromMinutes(1) })
    };
});
```

**Per Endpoint Path (different limits for different routes):**

```csharp
options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
{
    string path = context.Request.Path.ToString();
    if (path.StartsWith("/api/public"))
    {
        return RateLimitPartition.GetFixedWindowLimiter(
            $"{context.Connection.RemoteIpAddress}-public",
            _ => new FixedWindowRateLimiterOptions { PermitLimit = 30, Window = TimeSpan.FromSeconds(10) });
    }
    return RateLimitPartition.GetFixedWindowLimiter(
        context.Connection.RemoteIpAddress?.ToString() ?? "unknown",
        _ => new FixedWindowRateLimiterOptions { PermitLimit = 100, Window = TimeSpan.FromMinutes(1) });
});
```

### 4.2 Chained Limiters

You can combine multiple limiters so that a request must pass **all** of them. This is useful when you want to enforce, for example, both a per‑IP limit and a per‑user limit.

```csharp
options.GlobalLimiter = PartitionedRateLimiter.CreateChained(
    PartitionedRateLimiter.Create<HttpContext, string>(context =>
        RateLimitPartition.GetFixedWindowLimiter(
            context.Connection.RemoteIpAddress?.ToString() ?? "ip",
            _ => new FixedWindowRateLimiterOptions { PermitLimit = 50, Window = TimeSpan.FromMinutes(1) })),
    PartitionedRateLimiter.Create<HttpContext, string>(context =>
        RateLimitPartition.GetFixedWindowLimiter(
            context.User.Identity?.Name ?? "user",
            _ => new FixedWindowRateLimiterOptions { PermitLimit = 20, Window = TimeSpan.FromMinutes(1) }))
);
```

The `CreateChained` API runs each limiter in sequence; if any rejects the request, the request is rejected.

### 4.3 Custom Rejection Handling (Retry‑After Header)

By default, a rejected request returns a bare `429` status. You can customize the response to include a `Retry-After` header and a message.

```csharp
options.OnRejected = async (context, cancellationToken) =>
{
    if (context.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retryAfter))
    {
        context.HttpContext.Response.Headers.RetryAfter =
            ((int)retryAfter.TotalSeconds).ToString(NumberFormatInfo.InvariantInfo);
    }
    context.HttpContext.Response.StatusCode = StatusCodes.Status429TooManyRequests;
    await context.HttpContext.Response.WriteAsync("Too many requests. Please try again later.", cancellationToken);
};
```

This is especially useful because clients can use `Retry-After` to implement intelligent back‑off. Note that the `RetryAfter` metadata is available for token bucket, fixed window, and sliding window limiters, but **not** for the concurrency limiter (which cannot predict when a permit will be available).

### 4.4 Using Polly for Resilience Pipelines

While the built‑in middleware is sufficient for many ASP.NET Core scenarios, **Polly** offers a rate limiter strategy that integrates with `System.Threading.RateLimiting` and is useful for outbound calls or non‑HTTP scenarios. Install `Polly.RateLimiting`:

```bash
dotnet add package Polly.RateLimiting
```

Then build a resilience pipeline:

```csharp
var pipeline = new ResiliencePipelineBuilder()
    .AddRateLimiter(new SlidingWindowRateLimiter(
        new SlidingWindowRateLimiterOptions
        {
            PermitLimit = 100,
            Window = TimeSpan.FromMinutes(1),
            SegmentsPerWindow = 4
        }))
    .Build();

try
{
    await pipeline.ExecuteAsync(async ct => await CallExternalApiAsync(ct), cancellationToken);
}
catch (RateLimiterRejectedException ex)
{
    // Handle rejection
}
```

Polly supports concurrency, fixed window, sliding window, token bucket, and partitioned limiters. It is particularly valuable when you need to rate‑limit **outgoing** requests or when you want to compose rate limiting with retries, circuit breakers, and timeouts.

---

## 5. Best Practices and Pitfalls

| Consideration | Recommendation |
|---------------|----------------|
| **IP spoofing / proxy chains** | Do not trust `RemoteIpAddress` blindly. Configure `ForwardedHeaders` middleware so the limiter sees the real client IP. |
| **Choose the right algorithm** | Fixed window for simplicity; sliding window to avoid boundary bursts; token bucket for controlled bursts; concurrency for protecting slow resources. |
| **Partition key design** | Use stable identifiers (API key, user ID, tenant ID). Avoid volatile keys (e.g., raw `Host` header) that can be easily changed. |
| **Queue limits** | Queuing can smooth spikes, but excessive queuing increases latency. Set `QueueLimit` conservatively. |
| **Rejection response** | Always return `429` with a `Retry-After` header when possible. This helps well‑behaved clients recover gracefully. |
| **Distributed environments** | The built‑in limiters are **in‑memory**. In a multi‑instance deployment, you need a distributed store (e.g., Redis) or a gateway‑level rate limiter. |
| **Monitoring** | Log rejected requests and partition keys to detect abuse patterns and tune limits. |

---

## 6. Summary

Rate limiting in .NET Core is a first‑class feature thanks to the `Microsoft.AspNetCore.RateLimiting` middleware. You can start with a simple global fixed‑window limiter in just a few lines of code, and then progress to partitioned, chained, and algorithm‑specific configurations as your API grows.

- **Start simple:** `AddRateLimiter` + `UseRateLimiter` with a global fixed window.
- **Match the algorithm to the problem:** sliding window for smoothness, token bucket for bursts, concurrency for resource protection.
- **Go granular:** use partitioning to apply different limits per user, API key, or endpoint.
- **Handle rejections gracefully:** customize the `429` response with `Retry-After`.
- **Scale out:** for distributed systems, move rate limiting to a shared store or API gateway.

With these patterns, you can protect your APIs from abuse, ensure fair resource allocation, and keep your services reliable under load.