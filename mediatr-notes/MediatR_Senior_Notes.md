# MediatR in .NET: The 7-Year Senior Engineer’s Field Guide

> [!IMPORTANT]
> **The 7-Year Mental Model in One Sentence:**  
> MediatR is **not** a distributed message bus and **not** CQRS on its own—it is an **in-process, weakly-coupled request/response and notification dispatcher** whose real superpower is its **open-generic Russian-doll middleware pipeline (`IPipelineBehavior<TRequest, TResponse>`)** for Vertical Slice Architecture.

---

## 1. Why We Actually Use MediatR (And When We Don't)

### Evolution of a .NET Engineer's View on MediatR
| Experience Level | How They View MediatR | Common Mistake |
| :--- | :--- | :--- |
| **Junior (0–2 YOE)** | *"It's how controllers talk to code without injecting services!"* | Putting business logic in controllers or creating 1-line pass-through handlers that just call `IOrderService`. |
| **Mid-Level (3–5 YOE)** | *"It's CQRS! Every action is a Command or Query."* | Calling `await _mediator.Send(...)` inside another `IRequestHandler` (creating a tangled call graph harder to trace than interfaces). |
| **Senior / Staff (7+ YOE)** | *"It's an in-process middleware pipeline for application use-cases (Vertical Slices) that standardizes cross-cutting concerns."* | Knows when **not** to use it; uses `ISender`/`IPublisher` segregation; pairs `INotification` with an Outbox instead of treating it as a durable queue. |

### Where MediatR Shines
1. **Unified Cross-Cutting Pipeline**: Every command and query flows through an explicit, ordered chain of `IPipelineBehavior<TRequest, TResponse>` (Logging, FluentValidation, EF Core Transactions, Caching, Idempotency, Auditing, OpenTelemetry spans).
2. **Vertical Slice Architecture**: Eliminates bloated `OrderService` classes with 25 constructor dependencies and 3,000 lines of code. Each use-case (`PlaceOrder`, `CancelOrder`, `GetOrderById`) lives in a single cohesive file or folder.
3. **Zero-Bloat Endpoints**: Minimal APIs and Controllers inject **only** `ISender`, keeping HTTP concerns (status codes, headers, model binding) strictly separated from application orchestration.

---

## 2. Core Primitives & Interface Segregation (MediatR v12+)

In modern MediatR (`v12.x`), registration is built directly into the core package (`services.AddMediatR(cfg => ...)`). Always respect the **Interface Segregation Principle (ISP)** when injecting MediatR:

| Interface | Responsibility | Where to Inject |
| :--- | :--- | :--- |
| `ISender` | `Send<TResponse>(IRequest<TResponse>)` & `CreateStream(...)` | **Controllers, Minimal APIs, gRPC Services, Background Consumers**. Communicates intent: *"I only dispatch commands/queries."* |
| `IPublisher` | `Publish<TNotification>(TNotification)` | **EF Core `SaveChanges` Interceptors, Aggregate Domain Event Dispatchers**. Communicates intent: *"I only broadcast in-process events."* |
| `IMediator` | Inherits both `ISender` + `IPublisher` | Rarely needed directly; legacy codebases. |

### The 3 Message Types
1. **`IRequest<TResponse>` / `IRequest`** (1-to-1)
   - Handled by **exactly one** `IRequestHandler<TRequest, TResponse>`.
   - Used for **Commands** (mutate state) and **Queries** (read state).
2. **`INotification`** (1-to-Many, Zero-or-More)
   - Handled by **0 to $N$** `INotificationHandler<TNotification>` implementations.
   - Used for **In-Process Domain Events** (e.g., `OrderPlacedDomainEvent` updating a read model or enqueuing an Outbox message in the same transaction).
3. **`IStreamRequest<TResponse>`** (1-to-1 Streaming via `IAsyncEnumerable<TResponse>`)
   - Handled by `IStreamRequestHandler<TRequest, TResponse>`.
   - Ideal for streaming large datasets, Server-Sent Events (SSE), or real-time AI token streams without buffering in memory.

---

## 3. Architecture of the "Russian Doll" Pipeline

When you call `await sender.Send(new PlaceOrderCommand(...))`, MediatR constructs an execution pipeline around your handler.

> [!CAUTION]
> **DI Registration Order = Execution Wrapping Order!**  
> The **first** `IPipelineBehavior` registered in `Program.cs` is the **outermost** layer (executes first on the way in, and last on the way out). Getting this order wrong (e.g., putting `TransactionBehavior` outside `ValidationBehavior`) means opening database transactions for invalid requests!

```mermaid
sequenceDiagram
    autonumber
    actor API as Minimal API (ISender)
    participant Pre as 1. RequestPreProcessor
    participant Log as 2. LoggingBehavior (Outer)
    participant Val as 3. ValidationBehavior
    participant Tx as 4. TransactionBehavior (Inner)
    participant Hdl as 5. PlaceOrderHandler
    participant Post as 6. RequestPostProcessor

    API->>Pre: Send(PlaceOrderCommand)
    Pre->>Log: Process() (Enrich Context / Telemetry)
    Note over Log: Start Stopwatch & Log Request
    Log->>Val: await next()
    Note over Val: Run FluentValidation Validators
    alt Validation Fails
        Val-->>Log: Short-Circuit! Return Result.Failure(Errors)
        Log-->>API: Log Warning & Return Failure (DB never touched!)
    else Validation Succeeds
        Val->>Tx: await next()
        Note over Tx: Begin EF Core Transaction
        Tx->>Hdl: await next()
        Note over Hdl: Domain Logic + DbContext.SaveChangesAsync()
        Hdl-->>Tx: Return Result.Success(OrderId)
        Note over Tx: Commit Transaction & Publish Domain Events
        Tx-->>Post: Return Response
        Post-->>Log: Execute Post-Processing
        Note over Log: Stop Stopwatch & Log Duration (ms)
        Log-->>API: Return Result.Success(OrderId)
    end
```

### Nested Execution Flow
```
  [HTTP Request]
        │
        ▼
┌───────────────────────────────────────────────────────────────────┐
│ 1. UnhandledExceptionBehavior  (Catches & logs fatal exceptions)  │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │ 2. Logging / OpenTelemetry Behavior  (Starts Activity/Timer)│  │
│  │  ┌───────────────────────────────────────────────────────┐  │  │
│  │  │ 3. AuthorizationBehavior  (Checks Policies/Claims)    │  │  │
│  │  │  ┌─────────────────────────────────────────────────┐  │  │  │
│  │  │  │ 4. ValidationBehavior  (Short-circuits on error)│  │  │  │
│  │  │  │  ┌───────────────────────────────────────────┐  │  │  │  │
│  │  │  │  │ 5. Caching / Idempotency Behavior         │  │  │  │  │
│  │  │  │  │  ┌─────────────────────────────────────┐  │  │  │  │  │
│  │  │  │  │  │ 6. TransactionBehavior (ICommand)   │  │  │  │  │  │
│  │  │  │  │  │  ┌───────────────────────────────┐  │  │  │  │  │  │
│  │  │  │  │  │  │  🎯 IRequestHandler.Handle()  │  │  │  │  │  │  │
│  │  │  │  │  │  └───────────────────────────────┘  │  │  │  │  │  │
│  │  │  │  │  └─────────────────────────────────────┘  │  │  │  │  │
│  │  │  │  └───────────────────────────────────────────┘  │  │  │  │
│  │  │  └─────────────────────────────────────────────────┘  │  │  │
│  │  └───────────────────────────────────────────────────────┘  │  │
│  └─────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────┘
```

---

## 4. Production-Grade Vertical Slice & CQRS Implementation

A 7-year engineer avoids stringly-typed behaviors or applying database transactions to read-only queries. Instead, we use **marker interfaces with constraints** (`where TRequest : ICommand<TResponse>`) so the DI container **only** injects `TransactionBehavior` into Commands, and **only** injects `CachingBehavior` into Queries!

### Step 1: Marker Interfaces & Result Pattern
Instead of throwing exceptions for expected validation or domain failures (which is slow and pollutes APM error logs), senior engineers return a `Result<T>` type.

```csharp
namespace Application.Abstractions.Messaging;

using MediatR;

// Marker interfaces for Command vs Query separation
public interface ICommand<TResponse> : IRequest<TResponse>, IBaseCommand;
public interface IBaseCommand; // Non-generic marker for open generic constraints

public interface IQuery<TResponse> : IRequest<TResponse>;

public interface ICacheableQuery<TResponse> : IQuery<TResponse>
{
    string CacheKey { get; }
    TimeSpan? Expiration { get; }
}
```

### Step 2: The Vertical Slice (`PlaceOrder.cs`)
Everything for the feature—Command, Validator, Handler, and Endpoint—lives together in `Features/Orders/PlaceOrder.cs`:

```csharp
namespace Application.Features.Orders;

using Application.Abstractions.Messaging;
using FluentValidation;
using MediatR;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Routing;

public static class PlaceOrder
{
    // 1. Immutable Command Record
    public sealed record Command(
        Guid CustomerId,
        string Currency,
        IReadOnlyList<OrderItemDto> Items,
        Guid IdempotencyKey) : ICommand<Result<Guid>>;

    public sealed record OrderItemDto(Guid ProductId, int Quantity, decimal UnitPrice);

    // 2. FluentValidation Validator (Automatically discovered & executed by ValidationBehavior)
    public sealed class Validator : AbstractValidator<Command>
    {
        public Validator()
        {
            RuleFor(x => x.CustomerId).NotEmpty();
            RuleFor(x => x.Currency).NotEmpty().Length(3);
            RuleFor(x => x.Items).NotEmpty().WithMessage("Order must contain at least one item.");
            RuleForEach(x => x.Items).ChildRules(item =>
            {
                item.RuleFor(i => i.Quantity).GreaterThan(0);
                item.RuleFor(i => i.UnitPrice).GreaterThanOrEqualTo(0);
            });
        }
    }

    // 3. The Handler (Pure Domain Orchestration — Zero Logging/Validation/Transaction Boilerplate!)
    internal sealed class Handler(
        IApplicationDbContext dbContext,
        TimeProvider timeProvider) : IRequestHandler<Command, Result<Guid>>
    {
        public async Task<Result<Guid>> Handle(Command request, CancellationToken ct)
        {
            var customer = await dbContext.Customers
                .FirstOrDefaultAsync(c => c.Id == request.CustomerId, ct);

            if (customer is null)
                return Result.Failure<Guid>(Error.NotFound("Customer.NotFound", "Customer does not exist."));

            var order = Order.Create(
                customer.Id,
                request.Currency,
                timeProvider.GetUtcNow(),
                request.Items);

            // Order.Create raises `OrderPlacedDomainEvent` internally on the Aggregate Root
            dbContext.Orders.Add(order);
            await dbContext.SaveChangesAsync(ct);

            return Result.Success(order.Id);
        }
    }

    // 4. Minimal API Endpoint (Injects ISender, NOT IMediator)
    public static void MapEndpoint(IEndpointRouteBuilder app)
    {
        app.MapPost("/api/orders", async (
            Command command,
            ISender sender,
            CancellationToken ct) =>
        {
            var result = await sender.Send(command, ct);
            return result.IsSuccess
                ? Results.Created($"/api/orders/{result.Value}", new { OrderId = result.Value })
                : result.ToProblemDetails();
        });
    }
}
```

### Step 3: The Production Pipeline Behaviors

#### A. Structured Logging & Performance Behavior
```csharp
public sealed class LoggingBehavior<TRequest, TResponse>(
    ILogger<LoggingBehavior<TRequest, TResponse>> logger)
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : notnull
{
    private const int SlowRequestThresholdMs = 500;

    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken ct)
    {
        var requestName = typeof(TRequest).Name;
        var sw = Stopwatch.StartNew();

        logger.LogInformation("Executing request {RequestName}", requestName);

        var response = await next();

        sw.Stop();
        if (sw.ElapsedMilliseconds > SlowRequestThresholdMs)
        {
            logger.LogWarning(
                "Slow Request Detected: {RequestName} took {ElapsedMs}ms {@Request}",
                requestName, sw.ElapsedMilliseconds, request);
        }
        else
        {
            logger.LogInformation(
                "Completed request {RequestName} in {ElapsedMs}ms",
                requestName, sw.ElapsedMilliseconds);
        }

        return response;
    }
}
```

#### B. Validation Behavior (Short-Circuits Before DB Transaction)
```csharp
public sealed class ValidationBehavior<TRequest, TResponse>(
    IEnumerable<IValidator<TRequest>> validators)
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : notnull
{
    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken ct)
    {
        if (!validators.Any())
            return await next();

        var context = new ValidationContext<TRequest>(request);

        var validationResults = await Task.WhenAll(
            validators.Select(v => v.ValidateAsync(context, ct)));

        var failures = validationResults
            .SelectMany(r => r.Errors)
            .Where(f => f is not null)
            .ToList();

        if (failures.Count == 0)
            return await next();

        // Short-circuit! Never hits TransactionBehavior or Handler.
        throw new ValidationException(failures); // Or construct Result.ValidationFailure<TResponse>(failures)
    }
}
```

#### C. Command-Only Transaction Behavior (Compile-Time Constrained!)
Notice `where TRequest : IBaseCommand`—MediatR and .NET DI automatically skip this behavior for all `IQuery<TResponse>` requests at zero runtime reflection cost!

```csharp
public sealed class TransactionBehavior<TRequest, TResponse>(
    IApplicationDbContext dbContext,
    IPublisher publisher,
    ILogger<TransactionBehavior<TRequest, TResponse>> logger)
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IBaseCommand // <-- ONLY runs on Commands!
{
    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken ct)
    {
        if (dbContext.HasActiveTransaction)
            return await next();

        var strategy = dbContext.Database.CreateExecutionStrategy();

        return await strategy.ExecuteAsync(async () =>
        {
            await using var transaction = await dbContext.Database.BeginTransactionAsync(ct);
            try
            {
                var response = await next();

                // Dispatch in-process Domain Events before committing the transaction
                var domainEvents = dbContext.GetAndClearDomainEvents();
                foreach (var domainEvent in domainEvents)
                {
                    await publisher.Publish(domainEvent, ct);
                }

                await dbContext.SaveChangesAsync(ct);
                await transaction.CommitAsync(ct);

                return response;
            }
            catch (Exception ex)
            {
                logger.LogError(ex, "Transaction rolled back for {CommandName}", typeof(TRequest).Name);
                await transaction.RollbackAsync(ct);
                throw;
            }
        });
    }
}
```

#### D. Query-Only Caching Behavior (Compile-Time Constrained!)
```csharp
public sealed class QueryCachingBehavior<TRequest, TResponse>(
    HybridCache cache,
    ILogger<QueryCachingBehavior<TRequest, TResponse>> logger)
    : IPipelineBehavior<TRequest, TResponse>
    where TRequest : ICacheableQuery<TResponse> // <-- ONLY runs on Cacheable Queries!
{
    public async Task<TResponse> Handle(
        TRequest request,
        RequestHandlerDelegate<TResponse> next,
        CancellationToken ct)
    {
        return await cache.GetOrCreateAsync(
            request.CacheKey,
            async cancel =>
            {
                logger.LogDebug("Cache miss for {CacheKey}", request.CacheKey);
                return await next();
            },
            new HybridCacheEntryOptions { Expiration = request.Expiration ?? TimeSpan.FromMinutes(5) },
            cancellationToken: ct);
    }
}
```

### Step 4: Wiring It All Together in `Program.cs`
```csharp
builder.Services.AddMediatR(cfg =>
{
    cfg.RegisterServicesFromAssembly(typeof(ApplicationAssemblyMarker).Assembly);

    // Notification Publisher Strategy (Default is ForeachAwaitPublisher)
    cfg.NotificationPublisher = new ForeachAwaitPublisher();

    // ⚠️ ORDER MATTERS: First registered = Outermost Russian Doll!
    cfg.AddOpenBehavior(typeof(LoggingBehavior<,>));        // 1. Outermost: Measure total time
    cfg.AddOpenBehavior(typeof(ValidationBehavior<,>));     // 2. Reject invalid input fast
    cfg.AddOpenBehavior(typeof(QueryCachingBehavior<,>));   // 3. Only attaches to ICacheableQuery<T>
    cfg.AddOpenBehavior(typeof(TransactionBehavior<,>));    // 4. Innermost: Only attaches to IBaseCommand
});
```

---

## 5. Under the Hood: How MediatR Actually Works Internally

A 7-year engineer knows what happens inside `Mediator.Send()` so they can debug DI lifetime issues and performance bottlenecks:

1. **Why Wrapper Classes Exist (`RequestHandlerWrapperImpl<TRequest, TResponse>`)**:
   - Calling `ISender.Send<TResponse>(IRequest<TResponse> request)` only knows the **compile-time** type of `TResponse`, while `request` is typed as the interface `IRequest<TResponse>`, not the concrete `PlaceOrderCommand`.
   - To avoid slow `MethodInfo.Invoke` reflection on every request, MediatR uses a `ConcurrentDictionary<Type, RequestHandlerBase>` cache (`_requestHandlers`).
   - On the **first** call for `PlaceOrderCommand`, MediatR uses `Activator.CreateInstance` once to build a strongly-typed `RequestHandlerWrapperImpl<PlaceOrderCommand, Result<Guid>>` and caches it as a singleton wrapper.
   - Every subsequent request hits the dictionary cache in nanoseconds and invokes strongly-typed generic delegates (`Aggregate` reverse loop over `IEnumerable<IPipelineBehavior<TRequest, TResponse>>`).
2. **How the Pipeline Chain Is Built**:
   ```csharp
   // Inside MediatR's RequestHandlerWrapperImpl.Handle:
   RequestHandlerDelegate<TResponse> Handler() => 
       serviceProvider.GetRequiredService<IRequestHandler<TRequest, TResponse>>()
           .Handle((TRequest)request, cancellationToken);

   return serviceProvider
       .GetServices<IPipelineBehavior<TRequest, TResponse>>()
       .Reverse() // <-- THIS is why first registered = outermost!
       .Aggregate(
           (RequestHandlerDelegate<TResponse>)Handler,
           (next, pipeline) => () => pipeline.Handle((TRequest)request, next, cancellationToken))();
   ```

---

## 6. `INotification` Publishers & The EF Core Concurrency Trap

In MediatR v12+, you can configure how `IPublisher.Publish(notification)` invokes multiple `INotificationHandler<T>`:

| Publisher Strategy | Execution Model | Behavior on Exception | EF Core `DbContext` Safe? |
| :--- | :--- | :--- | :--- |
| **`ForeachAwaitPublisher`** *(Default)* | Sequential `foreach` + `await` | Stops at the first throwing handler | ✅ **Yes** (One handler uses the scoped `DbContext` at a time) |
| **`TaskWhenAllPublisher`** | Parallel `Task.WhenAll(...)` | Runs all concurrently; throws `AggregateException` | ❌ **NO!** (`InvalidOperationException: A second operation was started on this context instance...`) |

> [!WARNING]
> **The `TaskWhenAllPublisher` Trap:**  
> `IPublisher.Publish()` resolves all `INotificationHandler<T>` instances from the **same DI Scope** as the HTTP request. If you switch to `TaskWhenAllPublisher` and two notification handlers inject the same scoped `AppDbContext`, they will execute queries concurrently on a single non-thread-safe `DbContext` and crash in production! If you need parallel handlers with EF Core, inject `IDbContextFactory<AppDbContext>` or create an explicit child `IServiceScope` per handler.

---

## 7. Seven-Year Battle Scars: Anti-Patterns & Rules of Thumb

### ❌ Anti-Pattern 1: "MediatR Inception" (Handler Calling Handler)
```csharp
// ❌ BAD: Calling ISender.Send inside another Handler
public class PlaceOrderHandler(ISender sender) : IRequestHandler<PlaceOrderCommand, Guid>
{
    public async Task<Guid> Handle(PlaceOrderCommand cmd, CancellationToken ct)
    {
        // Re-runs the entire Logging + Validation + Transaction pipeline nested inside itself!
        var stock = await sender.Send(new CheckInventoryQuery(cmd.ProductId), ct);
        await sender.Send(new DeductWalletCommand(cmd.CustomerId, cmd.Total), ct);
        ...
    }
}
```
**Why it hurts:**
- It turns compile-time call graphs into invisible runtime dispatches.
- It executes nested `IPipelineBehavior` chains (double logging, nested transactions).
- **The Senior Fix:** A Command/Query represents a **top-level use-case boundary** (1 HTTP request / 1 Queue message = 1 `Send()`). If two handlers need shared domain logic, extract a **Domain Service** or **Aggregate Root method**, or publish an **In-Process Domain Event (`INotification`)** for side effects.

### ❌ Anti-Pattern 2: Treating `INotification` as a Durable Event Bus
- `IPublisher.Publish()` is **100% in-memory and synchronous to the current process**.
- If Handler #1 charges a credit card and `INotificationHandler` #2 calls an external Shipping API and the process crashes—your event is lost forever.
- **The Senior Fix:** Use `INotification` **only** for atomic, in-transaction side effects (updating a local table or writing an `OutboxMessage` row to the same database). Use a background worker (Quartz / Hangfire / HostedService) or MassTransit to publish the Outbox messages to RabbitMQ / Azure Service Bus / Kafka.

### ❌ Anti-Pattern 3: Swallowing Exceptions by Accident in `IRequestExceptionHandler`
- MediatR has `IRequestExceptionHandler<TRequest, TResponse, TException>` and `IRequestExceptionAction<TRequest, TException>`.
- `IRequestExceptionAction` **cannot** swallow exceptions (used for logging/metrics).
- `IRequestExceptionHandler` **only** swallows the exception if you call `state.SetHandled(fallbackResponse)`. Most senior teams prefer an explicit `UnhandledExceptionBehavior : IPipelineBehavior<TRequest, TResponse>` because standard `try/catch` around `await next()` is far easier for the whole team to reason about.
