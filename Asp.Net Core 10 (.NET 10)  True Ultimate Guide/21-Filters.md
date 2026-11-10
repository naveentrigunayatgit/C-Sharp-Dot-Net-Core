# 2️⃣1️⃣ Filters in ASP.NET Core

---

## 21.1 What are Filters?

### 🧒 Simple Explanation
Earlier, we learned about **Middleware**, which handles requests across the entire application pipeline before routing.
**Filters** run **inside the MVC pipeline**, *after* routing has chosen the Controller and Action Method!
They allow you to execute code **before** or **after** specific stages in the action execution lifecycle.

---

## 21.2 The 5 Types of Filters (The Filter Pipeline)

```mermaid
flowchart TD
    Req["Incoming Request (from Routing)"] --> AF["1. Authorization Filters<br/>(Is user logged in / permitted?)"]
    AF --> RF["2. Resource Filters<br/>(Runs before Model Binding! Good for caching)"]
    RF --> MB["Model Binding Engine"]
    MB --> AcF["3. Action Filters<br/>(Inspect/modify action arguments & ModelState)"]
    AcF --> Act["Action Method Executes"]
    Act --> EF["4. Exception Filters<br/>(Catches unhandled action exceptions)"]
    Act --> ResF["5. Result Filters<br/>(Runs before & after View/Json rendering)"]
    ResF --> Resp["Response to Client"]
```

| Filter Type | Interface | Primary Purpose | Runs... |
|-------------|-----------|-----------------|---------|
| **1. Authorization** | `IAuthorizationFilter` | Security checks, roles, claims | First before anything else. |
| **2. Resource** | `IResourceFilter` | Caching, performance short-circuiting | Before Model Binding occurs! |
| **3. Action** | `IActionFilter` | Validate arguments, modify `ViewData`, log duration | Surrounding the Action method. |
| **4. Exception** | `IExceptionFilter` | Handle unhandled exceptions from actions/filters | When an exception occurs. |
| **5. Result** | `IResultFilter` | Modify headers/data right before View/JSON renders | Surrounding the Action Result execution. |

---

## 21.3 Creating an Action Filter

```csharp
using Microsoft.AspNetCore.Mvc.Filters;

public class PersonsListActionFilter : IAsyncActionFilter
{
    private readonly ILogger<PersonsListActionFilter> _logger;

    public PersonsListActionFilter(ILogger<PersonsListActionFilter> logger)
    {
        _logger = logger;
    }

    public async Task OnActionExecutionAsync(ActionExecutingContext context, ActionExecutionDelegate next)
    {
        // 1. BEFORE logic: Runs before action method executes
        _logger.LogInformation("Before executing action: {ActionName}", context.ActionDescriptor.DisplayName);

        // Call the next filter or target action:
        ActionExecutedContext resultContext = await next();

        // 2. AFTER logic: Runs after action method executes
        _logger.LogInformation("After executing action. Status: {StatusCode}", resultContext.HttpContext.Response.StatusCode);
    }
}
```

---

## 21.4 Applying Filters: `[TypeFilter]` and `[ServiceFilter]`

If your filter has dependencies (like `ILogger` or services) injected via constructor:
1. **`[TypeFilter(typeof(MyFilter))]`**: Instantiates the filter using DI without requiring explicit registration in `Program.cs`.
2. **`[ServiceFilter(typeof(MyFilter))]`**: Requires registering `builder.Services.AddScoped<MyFilter>()` in `Program.cs`.

```csharp
// Applying to a single action:
[TypeFilter(typeof(PersonsListActionFilter))]
public IActionResult Index() { return View(); }

// Or applying to an entire Controller:
[TypeFilter(typeof(PersonsListActionFilter))]
public class PersonsController : Controller { ... }

// Or applying Globally to ALL controllers in Program.cs:
builder.Services.AddControllersWithViews(options =>
{
    options.Filters.Add<PersonsListActionFilter>();
});
```

---

## 21.5 Middleware vs Filters

| Feature | Middleware | Filters |
|---------|------------|---------|
| **Scope** | Application-wide (all HTTP requests, static files, routes) | MVC only (runs only when a Controller Action is matched) |
| **Context** | Has only raw `HttpContext` | Has full MVC context (`ActionDescriptor`, `ModelState`, `ViewData`, `Result`) |
| **Model Binding** | No knowledge of models or parameters | Full access to action arguments and model binding state |

---

### 🎯 Interview Questions & Answers

1. **What is the difference between Middleware and Filters?**
   *Answer:* Middleware operates on the entire HTTP request pipeline before MVC routing. Filters run within the MVC execution context and have access to controller actions, arguments, and model state.
2. **Which filter runs before Model Binding?**
   *Answer:* Resource Filters (`IResourceFilter` / `IAsyncResourceFilter`).
3. **What is the difference between `[TypeFilter]` and `[ServiceFilter]`?**
   *Answer:* `[ServiceFilter]` requires the filter type to be pre-registered in the DI container. `[TypeFilter]` instantiates the filter on-demand via `ObjectFactory` while still resolving its dependencies through DI.
