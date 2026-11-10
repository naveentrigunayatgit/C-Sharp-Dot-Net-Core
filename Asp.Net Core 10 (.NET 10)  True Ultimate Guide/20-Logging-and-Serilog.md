# 2️⃣0️⃣ Logging & Serilog

---

## 20.1 Why Logging Matters

### 🧒 Simple Explanation
When a user encounters a bug on the production server, you won't be standing behind them watching their screen.
**Logging** is like an airplane's **Black Box Flight Recorder** ✈️:
It records every request, every query, every warning, and every unexpected crash with timestamps, so developers can diagnose exactly what went wrong!

---

## 20.2 Built-In Logging with `ILogger<T>`

ASP.NET Core has built-in logging support. Inject `ILogger<T>` where `T` is the category (typically the class name):

```csharp
public class PersonsController : Controller
{
    private readonly ILogger<PersonsController> _logger;

    public PersonsController(ILogger<PersonsController> logger)
    {
        _logger = logger;
    }

    [Route("persons/index")]
    public IActionResult Index()
    {
        _logger.LogInformation("Persons Index action invoked at {Time}", DateTime.UtcNow);

        try
        {
            // Business logic
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Failed to load persons list!");
        }

        return View();
    }
}
```

---

## 20.3 Log Levels (Severity Hierarchy)

From lowest to highest severity:

| Level | Method | When to use |
|-------|--------|-------------|
| **Trace** (0) | `LogTrace()` | Super detailed diagnostic messages (e.g. byte arrays, loop counters). |
| **Debug** (1) | `LogDebug()` | Development debugging info. |
| **Information** (2) | `LogInformation()` | General app flow (e.g. "Order #123 placed"). |
| **Warning** (3) | `LogWarning()` | Unexpected event, but app keeps running (e.g. "Retry attempt 2"). |
| **Error** (4) | `LogError()` | Current operation failed (e.g. database query exception). |
| **Critical** (5) | `LogCritical()` | Entire application or subsystem crashed! 💥 |

---

## 20.4 Serilog (Structured Logging) 🪵

### 🧒 Traditional Text Logs vs Structured Logs
- **Traditional Text Log:** `"User John with ID 42 bought 3 items."` (Hard to search, parse, or query).
- **Structured Log (Serilog):**
  ```json
  {
    "Timestamp": "2026-11-10T12:00:00",
    "MessageTemplate": "User {UserName} with ID {UserId} bought {ItemCount} items",
    "UserName": "John",
    "UserId": 42,
    "ItemCount": 3
  }
  ```
  Now you can query your logs like a SQL database: `UserId == 42 AND ItemCount > 1`!

### 🪜 Setting up Serilog
1. Install NuGet packages: `Serilog.AspNetCore`, `Serilog.Sinks.File`, `Serilog.Sinks.Seq`.
2. Configure Serilog in `Program.cs`:

```csharp
// Program.cs
using Serilog;

var builder = WebApplication.CreateBuilder(args);

// Configure Serilog
builder.Host.UseSerilog((HostBuilderContext context, IServiceProvider services, LoggerConfiguration configuration) =>
{
    configuration
        .ReadFrom.Configuration(context.Configuration) // Reads Serilog section from appsettings.json
        .ReadFrom.Services(services)
        .Enrich.FromLogContext()
        .WriteTo.Console()
        .WriteTo.File("Logs/log-.txt", rollingInterval: RollingInterval.Day);
});

var app = builder.Build();
```

---

## 20.5 Seq (Centralized Log Dashboard) 📊

**Seq** is an ultra-fast search engine and visual dashboard for structured Serilog logs:
- Add Sink: `.WriteTo.Seq("http://localhost:5341")`.
- You can filter by request ID, status codes, user identity, and response times visually in real time!

---

### 🎯 Interview Questions & Answers

1. **What is Structured Logging?**
   *Answer:* A logging practice where log events are preserved as structured key-value data (typically JSON) rather than plain text strings, enabling powerful querying and analytical filtering.
2. **What are Log Sinks in Serilog?**
   *Answer:* Sinks are destinations where Serilog routes log events, such as Console, Files, SQL Server, Elasticsearch, or Seq.
3. **What is the difference between `LogError` and `LogCritical`?**
   *Answer:* `LogError` represents a failure in a specific operation, whereas `LogCritical` indicates a catastrophic failure requiring immediate attention (e.g. disk full, database down).
