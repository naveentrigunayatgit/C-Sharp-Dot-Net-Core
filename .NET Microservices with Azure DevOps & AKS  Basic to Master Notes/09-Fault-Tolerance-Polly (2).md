# 🛡️ Section 9: Fault Tolerance using Polly

> **🔰 Beginner Tip:** What happens if the Users or Products microservice crashes or slows down? Without fault tolerance, the Orders microservice crashes too (a **cascading failure**)! **Polly** is a .NET resilience library that acts like an airbag + backup generator for your HTTP calls!

---

## 📌 9.1 Introduction to Fault Tolerance & Polly

### 🎬 Animated Explanation: Cascading Failures vs Fault Tolerance

```
❌ WITHOUT FAULT TOLERANCE (Domino Effect!):
Client ──► 🛒 Orders Service ──► 📦 Products Service (💥 CRASH!)
Client ◄── 💥 500 Error      ◄── 💥 Unhandled Exception!

✅ WITH FAULT TOLERANCE (Graceful Recovery!):
Client ──► 🛒 Orders Service ──► 🛡️ Polly Policy ──► 📦 Products Service (💥 CRASH!)
                                       │
                                       ├── 🔄 Retry 3 times (maybe it's a 1s glitch?)
                                       ├── ⚡ Circuit Breaker (stop hammering dead server!)
                                       └── 🪂 Fallback (return safe default / cached data)
Client ◄── ✅ 200 OK (with "Temporarily Unavailable" placeholder)
```

### 📦 NuGet Package Setup
Install in the **Orders Microservice API / Infrastructure** project:
```
📦 Microsoft.Extensions.Http.Polly (v8.0.6)
   ├── Includes: Polly
   └── Includes: Polly.Extensions.Http
```

---

## 📌 9.2 Retry Policy & Exponential Backoff

### 🎬 Fixed Delay vs Exponential Backoff

```
❌ FIXED DELAY PROBLEM (Port Exhaustion):
100,000 clients fail at 0s ──► All 100,000 retry at 2s! 💥 Server crushed!

✅ EXPONENTIAL BACKOFF ($2^{\text{attempt}}$ seconds):
Attempt 1 fails ──► Wait $2^1 = 2$ seconds  ⏳
Attempt 2 fails ──► Wait $2^2 = 4$ seconds  ⏳⏳
Attempt 3 fails ──► Wait $2^3 = 8$ seconds  ⏳⏳⏳⏳
Gives the struggling server breathing room to recover! 🌬️
```

### 📝 Implementing `WaitAndRetryAsync` with Exponential Backoff

```csharp
public IAsyncPolicy<HttpResponseMessage> GetRetryPolicy(int retryCount)
{
    return Policy
        .HandleResult<HttpResponseMessage>(r => !r.IsSuccessStatusCode)
        .WaitAndRetryAsync(
            retryCount: retryCount, // e.g., 3 retries
            sleepDurationProvider: retryAttempt => 
                TimeSpan.FromSeconds(Math.Pow(2, retryAttempt)), // 2s, 4s, 8s
            onRetry: (outcome, timespan, retryAttempt, context) =>
            {
                _logger.LogInformation(
                    "Retry {Attempt} after {Seconds}s", 
                    retryAttempt, timespan.TotalSeconds);
            });
}
```

---

## 📌 9.3 Circuit Breaker Policy

### 🎬 How an Electrical Circuit Breaker Works in Software

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : Failure count >= Threshold (e.g. 3 failures)
    Open --> HalfOpen : Break duration expires (e.g. 1 min)
    HalfOpen --> Closed : 1 Test Request Succeeds ✅
    HalfOpen --> Open : 1 Test Request Fails ❌
```

```
🟢 CLOSED (Normal State):
   Requests flow normally to Users Service.
   If 3 consecutive requests fail ──► TRIP THE SWITCH! ⚡

🔴 OPEN (Blocked State):
   All requests are BLOCKED immediately for 2 minutes!
   Throws BrokenCircuitException right away (saves network & CPU).

🟡 HALF-OPEN (Test State):
   After 2 minutes, allows ONE single test request through:
   ├── If it succeeds ✅ ──► Reset to CLOSED!
   └── If it fails ❌    ──► Back to OPEN for another 2 minutes!
```

### 📝 Implementing `CircuitBreakerAsync` & Catching `BrokenCircuitException`

```csharp
public IAsyncPolicy<HttpResponseMessage> GetCircuitBreakerPolicy(
    int eventsAllowedBeforeBreaking, TimeSpan durationOfBreak)
{
    return Policy
        .HandleResult<HttpResponseMessage>(r => !r.IsSuccessStatusCode)
        .CircuitBreakerAsync(
            handledEventsAllowedBeforeBreaking: eventsAllowedBeforeBreaking, // e.g., 3
            durationOfBreak: durationOfBreak, // e.g., TimeSpan.FromMinutes(1)
            onBreak: (outcome, timespan) =>
            {
                _logger.LogWarning("Circuit breaker OPEN for {Minutes} min", timespan.TotalMinutes);
            },
            onReset: () =>
            {
                _logger.LogInformation("Circuit breaker CLOSED (Reset)");
            });
}
```

```csharp
// Catching BrokenCircuitException in UsersMicroserviceClient.cs
try
{
    HttpResponseMessage response = await _httpClient.GetAsync($"/api/users/{userID}");
    // ...
}
catch (BrokenCircuitException ex)
{
    _logger.LogError(ex, "Request failed because circuit breaker is in OPEN state.");
    return new UserDTO(
        UserID: Guid.Empty,
        PersonName: "Temporarily Unavailable",
        Email: "Temporarily Unavailable",
        Gender: "Temporarily Unavailable");
}
```

---

## 📌 9.4 Fallback Policy

### 🎬 What is a Fallback Policy?

```
When a request to Products Service fails:
Instead of throwing an error, intercept the failed response and return
a dummy/default HTTP 200 OK response with safe placeholder data! 🪂
```

```csharp
public IAsyncPolicy<HttpResponseMessage> GetFallbackPolicy()
{
    return Policy
        .HandleResult<HttpResponseMessage>(r => !r.IsSuccessStatusCode)
        .FallbackAsync(async (context) =>
        {
            _logger.LogWarning("Fallback triggered: Returning dummy Product data");

            var dummyProduct = new ProductDTO(
                ProductID: Guid.Empty,
                ProductName: "Temporarily Unavailable (Fallback)",
                Category: "Temporarily Unavailable",
                UnitPrice: 0,
                QuantityInStock: 0
            );

            var response = new HttpResponseMessage(System.Net.HttpStatusCode.OK)
            {
                Content = new StringContent(
                    JsonSerializer.Serialize(dummyProduct),
                    Encoding.UTF8,
                    "application/json")
            };
            return await Task.FromResult(response);
        });
}
```

---

## 📌 9.5 Timeout & Bulkhead Isolation Policies

### 🎬 Timeout Policy (`TimeoutAsync`)

```
What if Users Service hangs forever without responding? 🐢
⏱️ Timeout Policy says: "If no response in 1500ms, cancel & throw TimeoutRejectedException!"
```

```csharp
public IAsyncPolicy<HttpResponseMessage> GetTimeoutPolicy(TimeSpan timeout)
{
    return Policy.TimeoutAsync<HttpResponseMessage>(timeout); // e.g., 1500ms
}
```

### 🎬 Bulkhead Isolation Policy (`BulkheadAsync`)

> 💡 **Analogy:** A ship's hull is divided into watertight compartments (**bulkheads**) 🚢. If one compartment floods, the whole ship doesn't sink!

```
Without Bulkhead:
1000 requests flood Products Service ──► Consumes ALL memory/threads! 💥

With Bulkhead (maxParallelization: 2, maxQueuingActions: 40):
┌───────────────────────────────────────────┐
│ 🏃 Active Execution Slots: [Req 1] [Req 2]│  (Max 2 concurrent requests)
│ 📋 Waiting Queue:          [Req 3...Req42]│  (Max 40 queued requests)
│ 🚫 Req 43 arrives ──► BulkheadRejectedException! (Saves memory!)
└───────────────────────────────────────────┘
```

```csharp
public IAsyncPolicy<HttpResponseMessage> GetBulkheadIsolationPolicy(
    int maxParallelization, int maxQueuingActions)
{
    return Policy.BulkheadAsync<HttpResponseMessage>(
        maxParallelization: maxParallelization,   // e.g., 2
        maxQueuingActions: maxQueuingActions,     // e.g., 40
        onBulkheadRejectedAsync: context =>
        {
            _logger.LogWarning("BulkheadIsolation triggered: Queue is full!");
            throw new BulkheadRejectedException("Bulkhead queue is full");
        });
}
```

---

## 📌 9.6 Combined Policy (`Policy.WrapAsync`)

### 🎬 Wrapping Multiple Policies Together like Onion Layers

```mermaid
flowchart LR
    Req["📤 Outgoing Request"] --> Wrap
    subgraph Wrap ["🧅 Combined Polly Policy (Policy.WrapAsync)"]
        direction LR
        P1["1️⃣ Fallback / Retry"] --> P2["2️⃣ Circuit Breaker"] --> P3["3️⃣ Timeout / Bulkhead"]
    end
    Wrap --> Target["🎯 Target Microservice"]
```

```csharp
// Combining Retry + CircuitBreaker + Timeout into a single PolicyWrap
public IAsyncPolicy<HttpResponseMessage> GetCombinedPolicy()
{
    var retryPolicy = GetRetryPolicy(3);
    var circuitBreakerPolicy = GetCircuitBreakerPolicy(3, TimeSpan.FromMinutes(2));
    var timeoutPolicy = GetTimeoutPolicy(TimeSpan.FromSeconds(5));

    return Policy.WrapAsync(retryPolicy, circuitBreakerPolicy, timeoutPolicy);
}

// Registering in Program.cs:
builder.Services.AddHttpClient<UsersMicroserviceClient>(...)
    .AddPolicyHandler(
        builder.Services.BuildServiceProvider()
            .GetRequiredService<IUsersMicroservicePolicies>()
            .GetCombinedPolicy());
```

### 📝 Summary Comparison of All 5 Polly Policies

| Policy | Problem Solved | Exception Thrown |
|--------|---------------|------------------|
| 🔄 **WaitAndRetry** | Transient (brief) network glitches | Original HTTP error (after all retries fail) |
| ⚡ **CircuitBreaker** | Repeatedly calling a dead service | `BrokenCircuitException` |
| 🪂 **Fallback** | Returning raw crashes to users | None (returns substitute `HttpResponseMessage`) |
| ⏱️ **Timeout** | Slow / hanging service calls | `TimeoutRejectedException` |
| 🚢 **Bulkhead** | One service consuming all threads/RAM | `BulkheadRejectedException` |

### 📝 Key Takeaways
- [ ] Always protect synchronous `HttpClient` calls with **Polly** policies
- [ ] Use **Exponential Backoff** ($2^n$) instead of fixed retry intervals to avoid port exhaustion
- [ ] **Circuit Breaker** stops requests when failure threshold is reached (`Closed` → `Open` → `Half-Open`)
- [ ] **Fallback** provides graceful degradation with default/dummy responses
- [ ] **Timeout** prevents indefinite waiting; **Bulkhead** caps concurrent parallel requests
- [ ] Combine policies cleanly using `Policy.WrapAsync(...)`

> 🚀 **Next:** How do we avoid making repeated network calls for the same Product or User data? **Distributed Caching with Redis**!
