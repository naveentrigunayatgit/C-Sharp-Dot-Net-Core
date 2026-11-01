# ASP.NET Core Web API — Complete Interview Guide
### For 7-Year Experienced Senior .NET Developers

> **Coverage:** 302 Questions + 4 Senior Exercises | Theory + Real-World Examples + Working Code

---

## Table of Contents

- [A. ASP.NET Core Fundamentals and Hosting (Q1–18)](#section-a)
- [B. Middleware and Request Pipeline (Q19–35)](#section-b)
- [C. Dependency Injection and Service Lifetimes (Q36–50)](#section-c)
- [D. Controllers, Routing, Filters, and API Behavior (Q51–70)](#section-d)
- [E. REST API and HTTP Fundamentals (Q71–90)](#section-e)
- [F. Authentication, Authorization, and Security (Q91–114)](#section-f)
- [G. Caching and State Management (Q115–130)](#section-g)
- [H. API Performance and Scalability (Q131–150)](#section-h)
- [I. API Architecture and Maintainability (Q151–172)](#section-i)
- [Scenario Questions Part 1: Middleware / Performance / Caching (Q173–200)](#scenarios-1)
- [Scenario Questions Part 2: Auth / REST / Bulk / Architecture (Q201–240)](#scenarios-2)
- [Coding Questions Part 1: Middleware / DI / Auth (Q241–272)](#coding-1)
- [Coding Questions Part 2: Cache / DB / Architecture + Exercises (Q273–302)](#coding-2)

---



# Section A: ASP.NET Core Fundamentals and Hosting (Q1â€“18)

---

## Q1. What is the difference between .NET Framework, .NET Core, and modern .NET?

**Definition:** These are three generations of Microsoft's development platform. .NET Framework is Windows-only, .NET Core is cross-platform, and modern .NET (5+) is the unified successor.

**Real-World Example:** In our HRMS project, we started on .NET Framework 4.6 in 2017. When we needed to deploy on Linux containers in AWS, we migrated to .NET Core 3.1. When .NET 6 LTS came out, we upgraded and dropped the "Core" branding.

**Answer:**

| Aspect | .NET Framework | .NET Core | Modern .NET (5+) |
|--------|---------------|-----------|-----------------|
| Platform | Windows only | Cross-platform | Cross-platform |
| Open Source | Partial | Fully | Fully |
| Deployment | Machine-wide GAC | Side-by-side, self-contained | Side-by-side, self-contained |
| Performance | Good | Better | Best (each release improves) |
| Support | Maintenance mode (4.8.x) | EOL (except 3.1 LTS ended) | Active LTS releases |
| Hosting | IIS only | Kestrel + reverse proxy | Kestrel + reverse proxy |

```
.NET Framework 4.8 â†’ maintenance only, no new features
.NET Core 1.0 â†’ 3.1 â†’ evolved into...
.NET 5 â†’ 6 (LTS) â†’ 7 â†’ 8 (LTS) â†’ 9 â†’ unified platform
```

**Key takeaway:** If starting a new project today, always use the latest LTS version of modern .NET (currently .NET 8). .NET Framework is only for maintaining legacy apps.

---

## Q2. What are the major features and advantages of ASP.NET Core?

**Definition:** ASP.NET Core is a high-performance, cross-platform framework for building modern web APIs, web apps, and microservices.

**Real-World Example:** When we rebuilt our payroll API, we chose ASP.NET Core because we needed Linux deployment on Kubernetes, built-in DI, and the performance to handle 3,000 requests/second.

**Answer:**

1. **Cross-platform** â€” Runs on Windows, Linux, macOS. We deploy to Linux containers saving 40% on cloud costs.
2. **Built-in Dependency Injection** â€” First-class DI container, no need for third-party IoC like Autofac for most cases.
3. **High Performance** â€” Kestrel is one of the fastest web servers. TechEmpower benchmarks consistently rank ASP.NET Core near the top.
4. **Middleware Pipeline** â€” Clean, composable request/response pipeline.
5. **Unified MVC + Web API** â€” Single controller model for views and API endpoints.
6. **Minimal APIs** â€” Lightweight endpoints without controller boilerplate (.NET 6+).
7. **Configuration System** â€” JSON, environment variables, secrets, Azure Key Vault â€” layered and extensible.
8. **Built-in Logging** â€” Pluggable logging with structured logging support.
9. **OpenAPI / Swagger** â€” First-class support for API documentation.
10. **gRPC, SignalR, Blazor** â€” Rich ecosystem beyond REST.

---

## Q3. What are the limitations or trade-offs of ASP.NET Core?

**Real-World Example:** When migrating our legacy WCF-based employee sync service, we couldn't directly port WCF server hosting â€” we had to switch to gRPC or REST.

**Answer:**

- **No WCF Server** â€” Only WCF client is supported. Server-side WCF must be replaced with gRPC or CoreWCF.
- **No WebForms** â€” Legacy WebForms apps cannot be migrated; they need a rewrite.
- **Smaller ecosystem for legacy libraries** â€” Some old .NET Framework NuGet packages don't support .NET Core.
- **Learning curve for older devs** â€” Middleware, DI, and the new hosting model are different from Global.asax + Web.config.
- **Linux tooling gaps** â€” Some Windows-specific features (Windows Auth, Registry, COM interop) are not available cross-platform.
- **Rapid version churn** â€” STS releases (odd versions) go out of support in 18 months, which means regular upgrades.

---

## Q4. Explain the startup process of an ASP.NET Core Web API

**Definition:** The startup process involves building the host, configuring services, building the middleware pipeline, and starting the HTTP server.

**Real-World Example:** When our API starts in production, it reads config from Azure Key Vault, registers 50+ services, sets up middleware for auth/logging/error handling, then Kestrel starts listening on port 5000.

**Answer (Modern .NET 6+ flow):**

```csharp
// 1. Entry point â€” Program.cs
var builder = WebApplication.CreateBuilder(args);

// 2. Configure Services (DI container)
builder.Services.AddControllers();
builder.Services.AddScoped<IEmployeeService, EmployeeService>();
builder.Services.AddDbContext<HrDbContext>(o => 
    o.UseSqlServer(builder.Configuration.GetConnectionString("Default")));

// 3. Build the application
var app = builder.Build();

// 4. Configure Middleware Pipeline
app.UseExceptionHandler("/error");
app.UseHttpsRedirection();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();

// 5. Start listening for HTTP requests
app.Run(); // Kestrel starts listening on configured ports
```

**Sequence:**
1. `WebApplication.CreateBuilder()` â†’ creates `WebApplicationBuilder` with default config, logging, DI
2. Register services â†’ `builder.Services.Add*()`
3. `builder.Build()` â†’ validates DI registrations, creates `WebApplication`
4. Configure middleware â†’ `app.Use*()` in order
5. `app.Run()` â†’ starts Kestrel, begins accepting HTTP connections

---

## Q5. What is the Generic Host and how does it differ from the Web Host?

**Definition:** The Generic Host (`IHost`) is a base hosting abstraction for any .NET application. The Web Host (`IWebHost`) is specifically for HTTP workloads. In modern .NET, `WebApplication` builds on the Generic Host.

**Real-World Example:** Our background job processor (no HTTP) uses Generic Host with `IHostedService`. Our API uses `WebApplication` which internally uses Generic Host + Kestrel.

**Answer:**

| Feature | Generic Host (`IHost`) | Web Host (`IWebHost`) |
|---------|----------------------|---------------------|
| HTTP Support | No (add manually) | Built-in |
| Use Case | Console apps, workers, services | Web APIs, MVC apps |
| DI, Config, Logging | Yes | Yes (inherits from Generic Host) |
| Middleware Pipeline | No | Yes |
| Available Since | .NET Core 2.1 | .NET Core 1.0 |

```csharp
// Generic Host (background worker)
Host.CreateDefaultBuilder(args)
    .ConfigureServices(services => {
        services.AddHostedService<PayrollProcessor>();
    })
    .Build()
    .Run();

// Web Host (modern - WebApplication uses Generic Host internally)
var builder = WebApplication.CreateBuilder(args); // Generic Host + Kestrel
var app = builder.Build();
app.MapGet("/", () => "Hello");
app.Run();
```

**Key insight:** `WebApplication.CreateBuilder()` internally creates a Generic Host and adds Kestrel, routing, and the HTTP pipeline on top. They're not competing â€” Web Host is built on Generic Host.

---

## Q6. Explain Program.cs, Startup.cs, WebApplicationBuilder, and WebApplication

**Real-World Example:** In .NET 5, our API had `Program.cs` (host setup) + `Startup.cs` (services + middleware). After upgrading to .NET 6, we merged everything into a minimal `Program.cs`.

**Answer:**

**Program.cs** â€” The entry point. In .NET 6+, uses top-level statements.

**Startup.cs** â€” Used in .NET 5 and earlier. Had two methods:
- `ConfigureServices(IServiceCollection services)` â€” register DI
- `Configure(IApplicationBuilder app)` â€” set up middleware

**WebApplicationBuilder** â€” The .NET 6+ replacement. Exposes `Services`, `Configuration`, `Logging`, `Host`, `WebHost` properties.

**WebApplication** â€” The built app. Implements both `IHost` and `IEndpointRouteBuilder`. Used to configure middleware and map endpoints.

```csharp
// .NET 5 style
public class Program {
    public static void Main(string[] args) {
        Host.CreateDefaultBuilder(args)
            .ConfigureWebHostDefaults(web => web.UseStartup<Startup>())
            .Build().Run();
    }
}

public class Startup {
    public void ConfigureServices(IServiceCollection services) { /* DI */ }
    public void Configure(IApplicationBuilder app) { /* middleware */ }
}

// .NET 6+ style (minimal hosting)
var builder = WebApplication.CreateBuilder(args);   // WebApplicationBuilder
builder.Services.AddControllers();                   // ConfigureServices equivalent
var app = builder.Build();                           // WebApplication
app.UseAuthorization();                              // Configure equivalent
app.MapControllers();
app.Run();
```

---

## Q7. What is the difference between ConfigureServices() and Configure()?

**Definition:** `ConfigureServices()` registers services into the DI container. `Configure()` sets up the HTTP request pipeline (middleware).

**Real-World Example:** In `ConfigureServices`, we register `IEmployeeRepository` so it can be injected. In `Configure`, we add authentication middleware so every request is checked before reaching the controller.

**Answer:**

| Aspect | ConfigureServices() | Configure() |
|--------|-------------------|-------------|
| Purpose | Register dependencies | Build middleware pipeline |
| When Called | Once at startup | Once at startup (after services built) |
| Parameter | `IServiceCollection` | `IApplicationBuilder`, `IWebHostEnvironment` |
| Order Matters? | No (registration order doesn't matter) | **Yes** (middleware order is critical) |
| .NET 6+ Equivalent | `builder.Services.Add*()` | `app.Use*()` / `app.Map*()` |

```csharp
// ConfigureServices â€” WHAT is available
services.AddScoped<IEmployeeService, EmployeeService>();
services.AddDbContext<HrDbContext>();

// Configure â€” HOW requests are processed
app.UseExceptionHandler("/error");  // Must be first
app.UseAuthentication();            // Before authorization
app.UseAuthorization();             // Before endpoints
app.MapControllers();               // Endpoints
```

---

## Q8. Can we use Startup.cs in .NET 6 and later? How?

**Answer:** Yes. The minimal hosting model is the default, but you can still use `Startup.cs` in two ways:

**Approach 1: Use `WebApplicationBuilder` with Startup class manually:**

```csharp
var builder = WebApplication.CreateBuilder(args);

var startup = new Startup(builder.Configuration);
startup.ConfigureServices(builder.Services);

var app = builder.Build();
startup.Configure(app, app.Environment);
app.Run();
```

**Approach 2: Use the Generic Host approach (still works):**

```csharp
Host.CreateDefaultBuilder(args)
    .ConfigureWebHostDefaults(webBuilder => {
        webBuilder.UseStartup<Startup>();
    })
    .Build()
    .Run();
```

**When I'd use Startup.cs:** Large enterprise projects with 200+ service registrations where a single `Program.cs` becomes unreadable. We split into `Startup.cs` with extension methods like `services.AddHrmsServices()`.

---

## Q9. What changed between .NET 5 and .NET 6 regarding application hosting?

**Answer:**

| Change | .NET 5 | .NET 6+ |
|--------|--------|---------|
| Entry point | `Main()` method + `Startup` class | Top-level statements in `Program.cs` |
| Host builder | `Host.CreateDefaultBuilder()` | `WebApplication.CreateBuilder()` |
| Startup class | Required (convention) | Optional |
| Implicit usings | No | Yes (`global using`) |
| Nullable context | Opt-in | Enabled by default |
| Hot reload | Limited | Full support |
| Minimal APIs | Not available | `app.MapGet()`, etc. |

```csharp
// .NET 5 â€” 2 files, ceremony
public class Program {
    public static void Main(string[] args) =>
        Host.CreateDefaultBuilder(args)
            .ConfigureWebHostDefaults(wb => wb.UseStartup<Startup>())
            .Build().Run();
}

// .NET 6 â€” 1 file, minimal
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();
app.MapGet("/", () => "Hello");
app.Run();
```

---

## Q10. What are Kestrel, IIS, and reverse proxies? How do they work together?

**Definition:**
- **Kestrel** â€” ASP.NET Core's built-in, cross-platform HTTP server.
- **IIS** â€” Windows-only web server, acts as reverse proxy for ASP.NET Core.
- **Reverse Proxy** â€” Front-end server that forwards requests to Kestrel (Nginx, Apache, IIS, YARP).

**Real-World Example:** In production, we run Kestrel behind Nginx on Linux. Nginx handles SSL termination, static files, and load balancing. Kestrel handles the .NET application logic.

**Answer:**

```
Client â†’ [Nginx/IIS/Apache] â†’ [Kestrel] â†’ ASP.NET Core App
           (Reverse Proxy)     (App Server)
```

**Why use a reverse proxy?**
- SSL termination
- Load balancing
- Request buffering and rate limiting
- Static file serving
- Security (hides Kestrel from direct internet exposure)

**Kestrel alone** is production-ready (.NET 5+) but a reverse proxy is recommended for internet-facing APIs.

```csharp
// Configure Kestrel
builder.WebHost.ConfigureKestrel(options => {
    options.ListenAnyIP(5000);
    options.ListenAnyIP(5001, listenOptions => {
        listenOptions.UseHttps("cert.pfx", "password");
    });
    options.Limits.MaxRequestBodySize = 10 * 1024 * 1024; // 10MB
});
```

---

## Q11. Difference between appsettings.json, appsettings.Development.json, environment variables, and command-line configuration

**Answer:** ASP.NET Core's configuration system is **layered** â€” later sources override earlier ones.

**Loading order (last wins):**
1. `appsettings.json` â€” base settings
2. `appsettings.{Environment}.json` â€” environment overrides
3. User Secrets (Development only)
4. Environment variables
5. Command-line arguments

```jsonc
// appsettings.json
{ "ConnectionStrings": { "Default": "Server=proddb;..." } }

// appsettings.Development.json (overrides in Development)
{ "ConnectionStrings": { "Default": "Server=localhost;..." } }
```

```bash
# Environment variable (overrides JSON)
ConnectionStrings__Default="Server=staging-db;..."

# Command-line (highest priority)
dotnet run --ConnectionStrings:Default="Server=test;..."
```

**Real-World Example:** We use `appsettings.json` for defaults, environment variables in Docker/K8s for connection strings, and Azure Key Vault for secrets.

---

## Q12. How does ASP.NET Core select the environment?

**Answer:** ASP.NET Core reads the `ASPNETCORE_ENVIRONMENT` environment variable. If not set, it defaults to `Production`.

```bash
# Set environment
ASPNETCORE_ENVIRONMENT=Development   # Linux
$env:ASPNETCORE_ENVIRONMENT="Staging" # PowerShell
```

Common values: `Development`, `Staging`, `Production`

```csharp
// Check environment in code
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
else
{
    app.UseExceptionHandler("/error");
    app.UseHsts();
}
```

**launchSettings.json** sets it for local development:
```json
{
  "profiles": {
    "MyApi": {
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```

**Key point:** `launchSettings.json` is **NOT** deployed to production. In production, set the variable in your hosting environment (Docker, App Service, IIS, systemd).

---

## Q13. What is the Options pattern? Explain IOptions<T>, IOptionsSnapshot<T>, and IOptionsMonitor<T>

**Definition:** The Options pattern binds configuration sections to strongly-typed C# classes, providing compile-time safety and DI integration.

**Real-World Example:** Our email service reads SMTP settings via `IOptions<SmtpSettings>` instead of calling `Configuration["Smtp:Host"]` everywhere.

**Answer:**

```csharp
// 1. Define the options class
public class SmtpSettings
{
    public string Host { get; set; }
    public int Port { get; set; }
    public string ApiKey { get; set; }
}

// 2. Register in Program.cs
builder.Services.Configure<SmtpSettings>(
    builder.Configuration.GetSection("Smtp"));

// 3. Inject and use
public class EmailService
{
    private readonly SmtpSettings _settings;
    public EmailService(IOptions<SmtpSettings> options) {
        _settings = options.Value;
    }
}
```

| Interface | Lifetime | Reloads on Change? | Use When |
|-----------|----------|-------------------|----------|
| `IOptions<T>` | Singleton | No â€” reads once at startup | Config that never changes |
| `IOptionsSnapshot<T>` | Scoped | Yes â€” per-request | Web requests needing fresh config |
| `IOptionsMonitor<T>` | Singleton | Yes â€” via `OnChange()` callback | Singletons needing live reload |

```csharp
// IOptionsMonitor â€” reacts to config changes in a singleton
public class CacheService
{
    private CacheSettings _settings;
    public CacheService(IOptionsMonitor<CacheSettings> monitor) {
        _settings = monitor.CurrentValue;
        monitor.OnChange(updated => _settings = updated);
    }
}
```

---

## Q14. Difference between IWebHostEnvironment and IHostEnvironment

**Answer:**

| Feature | `IHostEnvironment` | `IWebHostEnvironment` |
|---------|-------------------|---------------------|
| Namespace | `Microsoft.Extensions.Hosting` | `Microsoft.AspNetCore.Hosting` |
| Available in | Any .NET host (console, worker, web) | Web applications only |
| Properties | `EnvironmentName`, `ApplicationName`, `ContentRootPath` | All of IHostEnvironment + `WebRootPath` |
| Use in services | Yes (preferred for non-web services) | Only when you need `wwwroot` path |

```csharp
// IHostEnvironment â€” use in services shared between web and worker projects
public class ReportService(IHostEnvironment env)
{
    public string GetTempPath() => Path.Combine(env.ContentRootPath, "temp");
}

// IWebHostEnvironment â€” use when you need static files path
public class FileController(IWebHostEnvironment env)
{
    public string GetUploadPath() => Path.Combine(env.WebRootPath, "uploads");
}
```

---

## Q15. How do you configure logging providers and log levels in ASP.NET Core?

**Answer:**

```jsonc
// appsettings.json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Warning",
      "MyApp.Services": "Debug"
    },
    "Console": {
      "LogLevel": { "Default": "Information" }
    }
  }
}
```

```csharp
// Program.cs â€” configure providers
builder.Logging.ClearProviders();
builder.Logging.AddConsole();
builder.Logging.AddDebug();
builder.Logging.AddApplicationInsights();  // Azure
// Or Serilog:
builder.Host.UseSerilog((ctx, cfg) => cfg
    .ReadFrom.Configuration(ctx.Configuration)
    .WriteTo.Console()
    .WriteTo.Seq("http://localhost:5341"));

// Usage in a service
public class EmployeeService(ILogger<EmployeeService> logger)
{
    public async Task<Employee> GetById(int id)
    {
        logger.LogInformation("Fetching employee {EmployeeId}", id); // structured
        // ...
    }
}
```

**Best practice:** Use **structured logging** with Serilog or OpenTelemetry. Never use string interpolation in log messages â€” use message templates with named placeholders.

---

## Q16. Framework-dependent vs self-contained deployment

**Answer:**

| Aspect | Framework-Dependent | Self-Contained |
|--------|-------------------|----------------|
| Requires .NET runtime on target | Yes | No (bundles runtime) |
| Publish size | Small (~5 MB) | Large (~70+ MB, trimmed ~15 MB) |
| Command | `dotnet publish` | `dotnet publish -r win-x64 --self-contained` |
| Updates | Gets runtime patches automatically | Must republish for runtime updates |
| Use When | Server has shared runtime | Docker, client machines, isolated deploy |

```bash
# Framework-dependent (default)
dotnet publish -c Release -o ./publish

# Self-contained for Linux
dotnet publish -c Release -r linux-x64 --self-contained -o ./publish

# Single-file + trimmed
dotnet publish -c Release -r linux-x64 --self-contained \
  -p:PublishSingleFile=true -p:PublishTrimmed=true
```

**Real-World:** We use framework-dependent in Docker (base image has the runtime) and self-contained for on-premises clients where we can't control the installed runtime.

---

## Q17. Differences between runtime, SDK, and target framework

**Answer:**

| Concept | What It Is | Example |
|---------|-----------|---------|
| **Runtime** | Executes compiled .NET apps | .NET Runtime 8.0.4 |
| **SDK** | Development tools (compiler, CLI, templates) | .NET SDK 8.0.300 |
| **Target Framework** | API surface your code compiles against | `net8.0` in `.csproj` |

```xml
<!-- .csproj -->
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>  <!-- Target Framework -->
  </PropertyGroup>
</Project>
```

- **SDK** includes the runtime + build tools. Install SDK on dev machines.
- **Runtime** only runs apps. Install runtime on production servers (unless self-contained).
- **Target Framework** (`net8.0`) decides which APIs are available at compile time.

---

## Q18. How do you handle application shutdown gracefully?

**Real-World Example:** Our API processes background jobs. On shutdown (deployment), we need to finish current batches and flush logs before the process exits.

**Answer:**

```csharp
// 1. Listen to application lifetime events
var lifetime = app.Services.GetRequiredService<IHostApplicationLifetime>();

lifetime.ApplicationStarted.Register(() => 
    Console.WriteLine("Application started"));

lifetime.ApplicationStopping.Register(() => 
    Console.WriteLine("Shutting down... finishing in-flight work"));

lifetime.ApplicationStopped.Register(() => 
    Console.WriteLine("All cleanup complete"));

// 2. Configure shutdown timeout (default 30 seconds)
builder.Host.ConfigureHostOptions(opts => opts.ShutdownTimeout = TimeSpan.FromSeconds(60));

// 3. In BackgroundService â€” respect cancellation
public class PayrollWorker : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            await ProcessNextBatchAsync(stoppingToken); // Pass token everywhere
            await Task.Delay(5000, stoppingToken);
        }
        // Cleanup: flush queues, close connections
        await FlushPendingRecordsAsync();
    }
}
```

**Key practices:**
- Always propagate `CancellationToken` to async operations
- Use `IHostApplicationLifetime` for custom cleanup
- Increase `ShutdownTimeout` if background work needs more time
- In Kubernetes, set `terminationGracePeriodSeconds` to match


---



# Section B: Middleware and Request Pipeline (Q19â€“35)

---

## Q19. What is middleware in ASP.NET Core?

**Definition:** Middleware is a component assembled into the application pipeline to handle HTTP requests and responses. Each middleware can perform work before and after the next component, or short-circuit the pipeline.

**Real-World Example:** In our HRMS API, we have middleware for: exception handling â†’ request logging â†’ CORS â†’ authentication â†’ authorization â†’ routing â†’ controllers. Each one processes the request in order.

**Answer:**

```
Request â†’ [ExceptionHandler] â†’ [Logging] â†’ [Auth] â†’ [Routing] â†’ [Controller]
Response â† [ExceptionHandler] â† [Logging] â† [Auth] â† [Routing] â† [Controller]
```

Middleware is like a series of pipes â€” each one can:
1. Process the request and pass it to the next middleware (`await next()`)
2. Process the response on the way back
3. Short-circuit (stop the pipeline and return immediately)

```csharp
app.Use(async (context, next) =>
{
    // Before â€” runs on request
    Console.WriteLine($"Request: {context.Request.Path}");
    
    await next(context); // Call next middleware
    
    // After â€” runs on response
    Console.WriteLine($"Response: {context.Response.StatusCode}");
});
```

---

## Q20. How does middleware process an HTTP request and response?

**Answer:** The middleware pipeline follows the **Russian doll model** (or onion model):

```
â†’ Middleware 1 (before) â†’ Middleware 2 (before) â†’ Middleware 3 (endpoint)
â† Middleware 1 (after)  â† Middleware 2 (after)  â† Response generated
```

Each middleware:
1. Receives `HttpContext` and a `RequestDelegate next`
2. Does pre-processing (logging, header checks, etc.)
3. Calls `await next(context)` to invoke the next middleware
4. Does post-processing (modify response, log status code)

```csharp
app.Use(async (context, next) =>
{
    // PRE-PROCESSING: runs for every request going in
    var stopwatch = Stopwatch.StartNew();
    
    await next(context);  // hand off to next middleware
    
    // POST-PROCESSING: runs for every response going out
    stopwatch.Stop();
    context.Response.Headers["X-Response-Time"] = $"{stopwatch.ElapsedMilliseconds}ms";
});
```

---

## Q21. What is a request delegate?

**Definition:** A `RequestDelegate` is a function that takes an `HttpContext` and returns a `Task`. It represents the next middleware in the pipeline.

**Answer:**

```csharp
// Signature
public delegate Task RequestDelegate(HttpContext context);

// When you call next(context), you're invoking the next RequestDelegate
app.Use(async (HttpContext context, RequestDelegate next) =>
{
    await next(context); // Invoke the next RequestDelegate
});
```

The entire middleware pipeline is a chain of `RequestDelegate` instances. `app.Build()` compiles them into a single `RequestDelegate`.

---

## Q22. Explain app.Use(), app.Run(), and app.Map()

**Answer:**

| Method | Purpose | Calls next? | Use Case |
|--------|---------|------------|----------|
| `app.Use()` | Add middleware that can call next | Yes (optional) | Logging, headers, timing |
| `app.Run()` | Terminal middleware | No (never) | Final handler, fallback |
| `app.Map()` | Branch pipeline by path | New branch | Separate pipeline for a path |

```csharp
// Use â€” passes to next middleware
app.Use(async (context, next) =>
{
    context.Response.Headers.Append("X-Custom", "value");
    await next(context);
});

// Map â€” branches the pipeline for /api/health
app.Map("/api/health", healthApp =>
{
    healthApp.Run(async context =>
    {
        await context.Response.WriteAsync("Healthy");
    });
});

// Run â€” terminal, no next() call
app.Run(async context =>
{
    await context.Response.WriteAsync("End of pipeline");
});
```

There's also `app.MapWhen()` for conditional branching:
```csharp
app.MapWhen(ctx => ctx.Request.Query.ContainsKey("debug"), debugApp =>
{
    debugApp.UseMiddleware<DiagnosticsMiddleware>();
});
```

---

## Q23. What happens if middleware does not call next()?

**Answer:** The pipeline is **short-circuited**. No downstream middleware or endpoint executes. The response is returned immediately from that middleware.

```csharp
app.Use(async (context, next) =>
{
    if (!context.Request.Headers.ContainsKey("X-Api-Key"))
    {
        context.Response.StatusCode = 401;
        await context.Response.WriteAsync("API key required");
        return; // Does NOT call next() â€” short-circuits
    }
    await next(context); // Only called if API key exists
});
```

**Real-World Example:** Our rate-limiting middleware returns 429 without calling `next()` when a client exceeds their quota. The controller never executes, saving server resources.

**Warning:** If you forget to call `next()` accidentally, you'll get blank responses. This is a common debugging issue.

---

## Q24. What is middleware short-circuiting?

**Definition:** Short-circuiting means a middleware intentionally stops the request from flowing further down the pipeline and generates a response directly.

**Answer:** Common short-circuit scenarios:
- **Authentication middleware** â€” returns 401 if no valid token
- **CORS middleware** â€” handles preflight OPTIONS requests
- **Rate limiting** â€” returns 429 Too Many Requests
- **Static files middleware** â€” serves the file directly, no need for MVC
- **Health check middleware** â€” returns health status

```csharp
// CORS preflight is a real short-circuit example
// The CORS middleware handles OPTIONS requests without hitting controllers

// Custom short-circuit: maintenance mode
app.Use(async (context, next) =>
{
    if (MaintenanceMode.IsEnabled)
    {
        context.Response.StatusCode = 503;
        await context.Response.WriteAsJsonAsync(new { message = "Under maintenance" });
        return; // Short-circuit
    }
    await next(context);
});
```

---

## Q25. How does middleware ordering affect authentication, authorization, routing, and exception handling?

**Answer:** **Order is critical.** The correct order is:

```csharp
app.UseExceptionHandler("/error");   // 1. Must be FIRST to catch everything
app.UseHsts();                        // 2. Security headers
app.UseHttpsRedirection();            // 3. Redirect HTTP â†’ HTTPS
app.UseStaticFiles();                 // 4. Serve static files (short-circuits)
app.UseCors();                        // 5. CORS before auth
app.UseAuthentication();              // 6. WHO are you?
app.UseAuthorization();               // 7. WHAT can you do?
app.UseRateLimiter();                 // 8. Rate limiting
app.MapControllers();                 // 9. Endpoints (terminal)
```

**Why this order matters:**
- Exception handler **first** â†’ catches exceptions from ALL downstream middleware
- Authentication **before** authorization â†’ can't authorize an unknown user
- CORS **before** auth** â†’ preflight requests don't have tokens
- Routing **before** authorization â†’ authorization needs to know which endpoint is being accessed

**Real-World Bug:** We once placed `UseAuthorization()` before `UseAuthentication()`. Result: every request returned 401 because the auth middleware hadn't set the user identity yet.

---

## Q26. How do you create custom middleware?

**Answer:** Two approaches:

**Approach 1: Convention-based (most common)**
```csharp
public class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestTimingMiddleware> _logger;

    public RequestTimingMiddleware(RequestDelegate next, 
        ILogger<RequestTimingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var sw = Stopwatch.StartNew();
        
        await _next(context);
        
        sw.Stop();
        _logger.LogInformation("Request {Method} {Path} completed in {ElapsedMs}ms",
            context.Request.Method, context.Request.Path, sw.ElapsedMilliseconds);
    }
}

// Register
app.UseMiddleware<RequestTimingMiddleware>();
```

**Approach 2: Extension method (clean)**
```csharp
public static class MiddlewareExtensions
{
    public static IApplicationBuilder UseRequestTiming(this IApplicationBuilder builder)
        => builder.UseMiddleware<RequestTimingMiddleware>();
}

// Usage
app.UseRequestTiming();
```

---

## Q27. When should you use middleware instead of MVC filters?

**Answer:**

| Use Middleware When | Use MVC Filters When |
|-------------------|---------------------|
| Applies to ALL requests (including static files, health checks) | Applies only to MVC/API controller actions |
| Cross-cutting concerns (logging, CORS, timing) | Controller-specific concerns (validation, auth attributes) |
| You need to run BEFORE routing | You need access to `ActionContext`, model binding results |
| Simple request/response transformation | Need to modify action arguments or results |

**Real-World Example:**
- **Middleware:** Request logging (every request, including `/health`)
- **Filter:** Validate that a `DepartmentId` header matches the user's department (only on specific controllers)

---

## Q28. Difference between conventional middleware and IMiddleware

**Answer:**

| Aspect | Conventional | `IMiddleware` |
|--------|-------------|---------------|
| Lifetime | **Singleton** (created once) | **Per-request** (resolved from DI per request) |
| DI Injection | Constructor: singleton only | Constructor: any lifetime |
| Registration | `app.UseMiddleware<T>()` | `services.AddTransient<T>()` + `app.UseMiddleware<T>()` |

```csharp
// IMiddleware â€” per-request, can inject scoped services
public class AuditMiddleware : IMiddleware
{
    private readonly IAuditService _audit; // Can be SCOPED

    public AuditMiddleware(IAuditService audit) => _audit = audit;

    public async Task InvokeAsync(HttpContext context, RequestDelegate next)
    {
        await _audit.LogRequestAsync(context);
        await next(context);
    }
}

// Registration
builder.Services.AddScoped<IAuditService, AuditService>();
builder.Services.AddTransient<AuditMiddleware>(); // MUST register in DI
app.UseMiddleware<AuditMiddleware>();
```

---

## Q29. How do you inject scoped services into custom middleware?

**Answer:** Conventional middleware is a singleton, so you **cannot** inject scoped services via constructor. Two solutions:

**Solution 1: Inject via `InvokeAsync` parameter (preferred)**
```csharp
public class AuditMiddleware
{
    private readonly RequestDelegate _next;

    public AuditMiddleware(RequestDelegate next) => _next = next;

    // Scoped services injected as method parameters
    public async Task InvokeAsync(HttpContext context, IAuditService auditService)
    {
        await auditService.LogAsync(context.Request.Path);
        await _next(context);
    }
}
```

**Solution 2: Use `IMiddleware` (created per-request from DI)**
```csharp
public class AuditMiddleware : IMiddleware { /* inject in constructor */ }
```

**Solution 3: Resolve manually from HttpContext**
```csharp
var auditService = context.RequestServices.GetRequiredService<IAuditService>();
```

---

## Q30. How would you implement request/response logging without exposing sensitive data?

**Real-World Example:** We log every request for debugging, but we must never log passwords, tokens, credit card numbers, or SSNs.

**Answer:**

```csharp
public class SafeLoggingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<SafeLoggingMiddleware> _logger;
    private static readonly HashSet<string> SensitiveHeaders = new(StringComparer.OrdinalIgnoreCase)
    {
        "Authorization", "Cookie", "X-Api-Key", "X-Auth-Token"
    };
    private static readonly string[] SensitiveFields = 
        { "password", "ssn", "creditCard", "token", "secret" };

    public async Task InvokeAsync(HttpContext context)
    {
        // Log request (safe headers only)
        var safeHeaders = context.Request.Headers
            .Where(h => !SensitiveHeaders.Contains(h.Key))
            .ToDictionary(h => h.Key, h => h.Value.ToString());

        _logger.LogInformation("Request {Method} {Path} Headers: {@Headers}",
            context.Request.Method, context.Request.Path, safeHeaders);

        // Buffer and log body (with redaction)
        context.Request.EnableBuffering();
        var body = await new StreamReader(context.Request.Body).ReadToEndAsync();
        context.Request.Body.Position = 0;
        
        var redactedBody = RedactSensitiveFields(body);
        _logger.LogDebug("Request body: {Body}", redactedBody);

        await _next(context);

        _logger.LogInformation("Response {StatusCode} for {Method} {Path}",
            context.Response.StatusCode, context.Request.Method, context.Request.Path);
    }

    private string RedactSensitiveFields(string json)
    {
        // Use regex or JSON parsing to replace sensitive field values with "***"
        foreach (var field in SensitiveFields)
        {
            json = Regex.Replace(json, 
                $"\"{field}\"\\s*:\\s*\"[^\"]*\"", 
                $"\"{field}\":\"***REDACTED***\"", 
                RegexOptions.IgnoreCase);
        }
        return json;
    }
}
```

---

## Q31. How do you implement correlation IDs and propagate them between services?

**Answer:**

```csharp
public class CorrelationIdMiddleware
{
    private readonly RequestDelegate _next;
    private const string CorrelationHeader = "X-Correlation-ID";

    public CorrelationIdMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context)
    {
        // Get or generate correlation ID
        var correlationId = context.Request.Headers[CorrelationHeader].FirstOrDefault()
            ?? Guid.NewGuid().ToString();

        // Store in HttpContext.Items for downstream access
        context.Items["CorrelationId"] = correlationId;

        // Add to response headers
        context.Response.OnStarting(() =>
        {
            context.Response.Headers[CorrelationHeader] = correlationId;
            return Task.CompletedTask;
        });

        // Add to logging scope
        using (context.RequestServices.GetRequiredService<ILogger<CorrelationIdMiddleware>>()
            .BeginScope(new Dictionary<string, object> { ["CorrelationId"] = correlationId }))
        {
            await _next(context);
        }
    }
}

// Propagate to downstream HTTP calls via DelegatingHandler
public class CorrelationIdHandler : DelegatingHandler
{
    private readonly IHttpContextAccessor _accessor;
    
    protected override Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, CancellationToken ct)
    {
        var correlationId = _accessor.HttpContext?.Items["CorrelationId"]?.ToString();
        if (correlationId != null)
            request.Headers.Add("X-Correlation-ID", correlationId);
        
        return base.SendAsync(request, ct);
    }
}
```

---

## Q32. How would you handle exceptions thrown by downstream middleware?

**Answer:** Place exception-handling middleware **first** in the pipeline so it wraps everything:

```csharp
app.UseExceptionHandler(errorApp =>
{
    errorApp.Run(async context =>
    {
        var exception = context.Features.Get<IExceptionHandlerFeature>()?.Error;
        
        var problemDetails = new ProblemDetails
        {
            Status = 500,
            Title = "Internal Server Error",
            Detail = app.Environment.IsDevelopment() ? exception?.Message : "An error occurred",
            Instance = context.Request.Path
        };

        context.Response.StatusCode = 500;
        context.Response.ContentType = "application/problem+json";
        await context.Response.WriteAsJsonAsync(problemDetails);
    });
});

// Everything below is "downstream" â€” exceptions bubble up to the handler above
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

---

## Q33. How do you measure request execution time using middleware?

**Answer:**

```csharp
public class RequestTimingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestTimingMiddleware> _logger;

    public RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var stopwatch = Stopwatch.StartNew();

        // Add Server-Timing header on response start
        context.Response.OnStarting(() =>
        {
            stopwatch.Stop();
            context.Response.Headers.Append("Server-Timing", 
                $"total;dur={stopwatch.ElapsedMilliseconds}");
            return Task.CompletedTask;
        });

        try
        {
            await _next(context);
        }
        finally
        {
            stopwatch.Stop();
            var elapsed = stopwatch.ElapsedMilliseconds;

            if (elapsed > 3000)
                _logger.LogWarning("Slow request: {Method} {Path} took {Elapsed}ms",
                    context.Request.Method, context.Request.Path, elapsed);
            else
                _logger.LogInformation("{Method} {Path} completed in {Elapsed}ms",
                    context.Request.Method, context.Request.Path, elapsed);
        }
    }
}
```

---

## Q34. What are endpoint routing and endpoint metadata?

**Definition:** Endpoint routing separates matching a request to an endpoint (routing) from executing it. Endpoint metadata is additional data attached to endpoints (authorization policies, CORS policies, rate-limit policies).

**Answer:**

```csharp
// Endpoint with metadata
app.MapGet("/api/employees", GetEmployees)
    .RequireAuthorization("HrPolicy")      // Authorization metadata
    .WithName("GetEmployees")              // Name metadata
    .WithTags("Employees")                 // OpenAPI metadata
    .RequireRateLimiting("fixed");         // Rate limit metadata

// Access metadata in middleware
app.Use(async (context, next) =>
{
    var endpoint = context.GetEndpoint();
    var authMetadata = endpoint?.Metadata.GetMetadata<AuthorizeAttribute>();
    
    if (authMetadata != null)
        Console.WriteLine($"Endpoint requires auth: {authMetadata.Policy}");
    
    await next(context);
});
```

---

## Q35. Difference between UseRouting()/UseEndpoints() and modern endpoint mapping

**Answer:**

```csharp
// .NET 5 style â€” explicit UseRouting + UseEndpoints
app.UseRouting();               // Matches request to endpoint
app.UseAuthentication();        // Runs BETWEEN routing and endpoint execution
app.UseAuthorization();
app.UseEndpoints(endpoints =>   // Executes the matched endpoint
{
    endpoints.MapControllers();
});

// .NET 6+ style â€” implicit routing
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();  // Routing is added implicitly

// Routing is automatically added before first middleware that needs it
// UseEndpoints() is no longer needed
```

**Key difference:** In .NET 6+, `UseRouting()` is implicitly added by the framework before the first middleware that accesses endpoint metadata. You only need explicit `UseRouting()` if you want middleware to run between routing and endpoint execution.


---



# Section C: Dependency Injection and Service Lifetimes (Q36â€“50)

---

## Q36. What is dependency injection, and why is it important in ASP.NET Core?

**Definition:** Dependency Injection (DI) is a design pattern where a class receives its dependencies from external sources rather than creating them internally. ASP.NET Core has a **built-in DI container** as a first-class citizen.

**Real-World Example:** An `EmployeeService` needs a database repository. Instead of doing `new EmployeeRepository()` inside the service, the framework injects it via the constructor.

**Answer:**

```csharp
// WITHOUT DI â€” tightly coupled, untestable
public class EmployeeService
{
    private readonly EmployeeRepository _repo = new EmployeeRepository(); // Hard-coded
}

// WITH DI â€” loosely coupled, testable
public class EmployeeService : IEmployeeService
{
    private readonly IEmployeeRepository _repo;
    public EmployeeService(IEmployeeRepository repo) => _repo = repo; // Injected
}

// Registration
builder.Services.AddScoped<IEmployeeService, EmployeeService>();
builder.Services.AddScoped<IEmployeeRepository, EmployeeRepository>();
```

**Why it matters:**
- **Testability** â€” Swap real repos with mocks in unit tests
- **Loose coupling** â€” Change implementations without modifying consumers
- **Lifetime management** â€” Container controls creation, scoping, and disposal
- **Separation of concerns** â€” Classes focus on their responsibility

---

## Q37. Explain constructor injection, method injection, and property injection

**Answer:**

**Constructor Injection (preferred â€” I use this 95% of the time):**
```csharp
public class EmployeeService
{
    private readonly IEmployeeRepository _repo;
    private readonly ILogger<EmployeeService> _logger;

    public EmployeeService(IEmployeeRepository repo, ILogger<EmployeeService> logger)
    {
        _repo = repo;
        _logger = logger;
    }
}
```
âœ… Dependencies are clear, immutable, and required at construction.

**Method Injection (used in middleware and filters):**
```csharp
// Middleware â€” InvokeAsync receives scoped services as parameters
public async Task InvokeAsync(HttpContext context, IEmployeeService employeeService)
{
    // employeeService is resolved per-request
}

// Also: [FromServices] in controller actions
public IActionResult Get([FromServices] IEmployeeService service) { }
```

**Property Injection (NOT supported by built-in container):**
```csharp
// Requires third-party containers like Autofac
public class EmployeeService
{
    public ILogger<EmployeeService> Logger { get; set; } // Set by container
}
```
âŒ I avoid this â€” dependencies are hidden and optional, making bugs harder to find.

**My preference:** Constructor injection for required dependencies, method injection via `[FromServices]` only when a dependency is used by a single action.

---

## Q38. Explain AddTransient(), AddScoped(), and AddSingleton() with real project examples

**Answer:**

| Lifetime | Created | Disposed | Real Example |
|----------|---------|----------|-------------|
| **Transient** | Every time requested | When scope ends | `IEmailSender` â€” stateless, lightweight |
| **Scoped** | Once per HTTP request | At request end | `DbContext`, `IEmployeeRepository` |
| **Singleton** | Once for app lifetime | At app shutdown | `IMemoryCache`, `IConfiguration`, `HttpClient` |

```csharp
// Transient â€” new instance every injection
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();
// Use when: stateless, lightweight, no shared state needed

// Scoped â€” one instance per HTTP request
builder.Services.AddScoped<IEmployeeRepository, EmployeeRepository>();
builder.Services.AddDbContext<HrDbContext>(); // DbContext is scoped by default
// Use when: state should be shared within a request but isolated between requests

// Singleton â€” one instance for the entire app
builder.Services.AddSingleton<ICacheService, MemoryCacheService>();
builder.Services.AddSingleton<IConnectionMultiplexer>(
    ConnectionMultiplexer.Connect("redis-server:6379"));
// Use when: expensive to create, thread-safe, shared state is acceptable
```

**Real project registration:**
```csharp
// In our HRMS project
builder.Services.AddScoped<IUnitOfWork, UnitOfWork>();           // Scoped â€” one TX per request
builder.Services.AddScoped<IEmployeeService, EmployeeService>(); // Scoped â€” uses scoped DbContext
builder.Services.AddTransient<IEmailService, EmailService>();     // Transient â€” stateless
builder.Services.AddSingleton<ITokenService, JwtTokenService>(); // Singleton â€” thread-safe
```

---

## Q39. What happens when a singleton service depends on a scoped service?

**Answer:** This is a **captive dependency** problem. The scoped service is "captured" by the singleton and lives for the entire application lifetime instead of being disposed per-request.

**Problems:**
- Scoped `DbContext` stays open forever â†’ connection pool exhaustion
- Stale data across requests
- Thread-safety issues (DbContext is NOT thread-safe)

```csharp
// âŒ BAD â€” Singleton captures Scoped
builder.Services.AddSingleton<ICacheWarmer, CacheWarmer>();
builder.Services.AddScoped<IEmployeeRepository, EmployeeRepository>();

public class CacheWarmer : ICacheWarmer
{
    private readonly IEmployeeRepository _repo; // SCOPED â€” captured!
    public CacheWarmer(IEmployeeRepository repo) => _repo = repo;
}
```

**ASP.NET Core detects this** in Development mode and throws:
> `InvalidOperationException: Cannot consume scoped service 'IEmployeeRepository' from singleton 'ICacheWarmer'.`

Enable validation:
```csharp
builder.Host.UseDefaultServiceProvider(options =>
{
    options.ValidateScopes = true;   // Detect captive dependencies
    options.ValidateOnBuild = true;  // Validate at startup
});
```

---

## Q40. What is a captive dependency, and how do you prevent it?

**Definition:** A captive dependency occurs when a service with a longer lifetime holds a reference to a service with a shorter lifetime, keeping it alive beyond its intended scope.

**Answer â€” Prevention strategies:**

```csharp
// âœ… Solution 1: Use IServiceScopeFactory to create scopes manually
public class CacheWarmer : ICacheWarmer
{
    private readonly IServiceScopeFactory _scopeFactory;

    public CacheWarmer(IServiceScopeFactory scopeFactory) => _scopeFactory = scopeFactory;

    public async Task WarmCacheAsync()
    {
        using var scope = _scopeFactory.CreateScope();
        var repo = scope.ServiceProvider.GetRequiredService<IEmployeeRepository>();
        var employees = await repo.GetAllAsync();
        // cache them...
    } // scope disposed â†’ repo disposed â†’ DbContext disposed
}

// âœ… Solution 2: Make the dependency match the longest lifetime
// If the repo is truly stateless, make it singleton too

// âœ… Solution 3: Inject a factory/Func<T> instead
builder.Services.AddScoped<IEmployeeRepository, EmployeeRepository>();
builder.Services.AddSingleton<Func<IServiceScope>>(sp => 
    () => sp.CreateScope());
```

---

## Q41. Can a singleton service be thread-safe while using shared mutable state?

**Answer:** Yes, but you must use synchronization primitives. A singleton serves ALL concurrent requests.

```csharp
public class RateLimiter : IRateLimiter
{
    private readonly ConcurrentDictionary<string, int> _requestCounts = new();
    private readonly SemaphoreSlim _semaphore = new(1, 1);
    
    public async Task<bool> IsAllowedAsync(string clientId)
    {
        // ConcurrentDictionary is thread-safe for simple operations
        var count = _requestCounts.AddOrUpdate(clientId, 1, (_, c) => c + 1);
        return count <= 100;
    }
    
    // For complex operations, use locks
    public async Task ResetCountersAsync()
    {
        await _semaphore.WaitAsync();
        try
        {
            _requestCounts.Clear();
        }
        finally
        {
            _semaphore.Release();
        }
    }
}
```

**Thread-safety options:**
- `ConcurrentDictionary`, `ConcurrentQueue` â€” thread-safe collections
- `SemaphoreSlim` â€” async-compatible locking
- `Interlocked` â€” atomic operations on integers
- `lock` â€” simple synchronization (avoid for async code)
- Immutable types â€” no mutation needed

---

## Q42. How does the built-in DI container resolve multiple registrations of the same interface?

**Answer:** The **last registration wins** for single-instance resolution. All registrations are available via `IEnumerable<T>`.

```csharp
builder.Services.AddTransient<INotificationSender, EmailSender>();
builder.Services.AddTransient<INotificationSender, SmsSender>();
builder.Services.AddTransient<INotificationSender, PushSender>();

// Single resolution â†’ LAST registered (PushSender)
var sender = provider.GetRequiredService<INotificationSender>(); // PushSender

// Multiple resolution â†’ ALL registered
var allSenders = provider.GetRequiredService<IEnumerable<INotificationSender>>();
// Returns: EmailSender, SmsSender, PushSender (in registration order)
```

**Real-World Example:** We register multiple `INotificationSender` implementations and inject `IEnumerable<INotificationSender>` into a `NotificationService` that sends via all channels.

---

## Q43. Difference between IEnumerable<T> and GetRequiredService<T>()

**Answer:**

```csharp
// IEnumerable<T> â€” gets ALL registrations (injected via constructor)
public class NotificationService
{
    private readonly IEnumerable<INotificationSender> _senders;
    public NotificationService(IEnumerable<INotificationSender> senders) 
        => _senders = senders;
    
    public async Task NotifyAsync(string message)
    {
        foreach (var sender in _senders)
            await sender.SendAsync(message); // Send via email, SMS, push
    }
}

// GetRequiredService<T>() â€” gets LAST registration, throws if not registered
var sender = serviceProvider.GetRequiredService<INotificationSender>();

// GetService<T>() â€” returns null if not registered (no exception)
var sender = serviceProvider.GetService<INotificationSender>();
```

| Approach | Returns | If Not Registered |
|----------|---------|-------------------|
| `IEnumerable<T>` | All registrations | Empty collection |
| `GetRequiredService<T>()` | Last registration | Throws exception |
| `GetService<T>()` | Last registration | Returns `null` |

---

## Q44. Difference between AddHostedService() and registering a normal singleton

**Answer:**

| Aspect | `AddHostedService<T>()` | `AddSingleton<T>()` |
|--------|------------------------|---------------------|
| Interface | Must implement `IHostedService` or extend `BackgroundService` | Any interface |
| Lifecycle | `StartAsync()` called on app start, `StopAsync()` on shutdown | Created on first resolution |
| Purpose | Background work (queue processing, scheduled tasks) | Shared application services |
| Auto-start | Yes â€” runs automatically | No â€” only when injected |

```csharp
// BackgroundService â€” automatically started and stopped
public class PayrollProcessor : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            await ProcessPendingPayrollAsync(stoppingToken);
            await Task.Delay(TimeSpan.FromMinutes(5), stoppingToken);
        }
    }
}

builder.Services.AddHostedService<PayrollProcessor>();

// vs. normal singleton â€” only does work when called
builder.Services.AddSingleton<IPayrollCalculator, PayrollCalculator>();
```

---

## Q45. What is IServiceScopeFactory, and when would you use it?

**Definition:** `IServiceScopeFactory` creates new DI scopes. It's essential when a singleton or background service needs to use scoped services.

**Answer:**

```csharp
public class EmployeeImportWorker : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<EmployeeImportWorker> _logger;

    public EmployeeImportWorker(IServiceScopeFactory scopeFactory, 
        ILogger<EmployeeImportWorker> logger)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            // Create a new scope for each batch
            using (var scope = _scopeFactory.CreateScope())
            {
                var repo = scope.ServiceProvider.GetRequiredService<IEmployeeRepository>();
                var dbContext = scope.ServiceProvider.GetRequiredService<HrDbContext>();
                
                await ProcessBatchAsync(repo, stoppingToken);
                await dbContext.SaveChangesAsync(stoppingToken);
            } // Scope disposed â†’ DbContext disposed â†’ connection returned to pool

            await Task.Delay(10_000, stoppingToken);
        }
    }
}
```

---

## Q46. How do you manage scoped services inside a background worker?

**Answer:** Same as Q45 â€” use `IServiceScopeFactory`. **Never** inject scoped services directly into a `BackgroundService` (singleton).

```csharp
public class QueueProcessor : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly Channel<EmployeeMessage> _channel;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var message in _channel.Reader.ReadAllAsync(stoppingToken))
        {
            using var scope = _scopeFactory.CreateScope();
            try
            {
                var service = scope.ServiceProvider
                    .GetRequiredService<IEmployeeService>();
                await service.ProcessAsync(message);
            }
            catch (Exception ex)
            {
                var logger = scope.ServiceProvider
                    .GetRequiredService<ILogger<QueueProcessor>>();
                logger.LogError(ex, "Failed to process message {Id}", message.Id);
            }
        }
    }
}
```

---

## Q47. Difference between registering a service as singleton and using a static class

**Answer:**

| Aspect | Singleton Service | Static Class |
|--------|------------------|--------------|
| Testability | âœ… Mockable via interface | âŒ Hard to mock |
| DI Support | âœ… Can have injected dependencies | âŒ No constructor injection |
| Interface | âœ… Implements interface | âŒ Cannot implement interfaces |
| Lifetime Control | âœ… Container manages lifecycle | âŒ Lives forever |
| Thread Safety | Developer's responsibility | Developer's responsibility |

```csharp
// âŒ Static class â€” hard to test, hard to swap
public static class PasswordHelper
{
    public static string Hash(string password) => BCrypt.HashPassword(password);
}

// âœ… Singleton service â€” testable, injectable
public interface IPasswordHasher { string Hash(string password); }
public class BCryptPasswordHasher : IPasswordHasher
{
    public string Hash(string password) => BCrypt.HashPassword(password);
}
builder.Services.AddSingleton<IPasswordHasher, BCryptPasswordHasher>();
```

**When static is OK:** Pure utility functions with no dependencies (e.g., `Math.Max()`, string extensions).

---

## Q48. How do you unit-test a service that has multiple dependencies?

**Answer:**

```csharp
public class EmployeeService : IEmployeeService
{
    private readonly IEmployeeRepository _repo;
    private readonly IEmailService _email;
    private readonly ILogger<EmployeeService> _logger;

    public EmployeeService(IEmployeeRepository repo, IEmailService email, 
        ILogger<EmployeeService> logger)
    {
        _repo = repo; _email = email; _logger = logger;
    }

    public async Task<Employee> CreateAsync(CreateEmployeeDto dto)
    {
        var employee = new Employee { Name = dto.Name, Email = dto.Email };
        await _repo.AddAsync(employee);
        await _email.SendWelcomeEmailAsync(employee.Email);
        return employee;
    }
}

// Unit test with Moq
[Fact]
public async Task CreateAsync_ShouldSendWelcomeEmail()
{
    // Arrange
    var mockRepo = new Mock<IEmployeeRepository>();
    var mockEmail = new Mock<IEmailService>();
    var mockLogger = new Mock<ILogger<EmployeeService>>();

    var service = new EmployeeService(mockRepo.Object, mockEmail.Object, mockLogger.Object);
    var dto = new CreateEmployeeDto { Name = "John", Email = "john@test.com" };

    // Act
    var result = await service.CreateAsync(dto);

    // Assert
    mockRepo.Verify(r => r.AddAsync(It.IsAny<Employee>()), Times.Once);
    mockEmail.Verify(e => e.SendWelcomeEmailAsync("john@test.com"), Times.Once);
    Assert.Equal("John", result.Name);
}
```

---

## Q49. How do you detect and fix circular dependencies?

**Definition:** Circular dependency: A â†’ B â†’ A. The container cannot resolve either.

**Answer:**

ASP.NET Core throws at resolution time:
> `InvalidOperationException: A circular dependency was detected for the service of type 'IServiceA'.`

**Detection:** Enable build-time validation:
```csharp
builder.Host.UseDefaultServiceProvider(o => o.ValidateOnBuild = true);
```

**Fixes:**

```csharp
// âŒ Circular: EmployeeService â†’ DepartmentService â†’ EmployeeService
public class EmployeeService(IDepartmentService deptService) { }
public class DepartmentService(IEmployeeService empService) { }

// âœ… Fix 1: Extract shared logic into a third service
public class EmployeeDepartmentService(IEmployeeRepository empRepo, IDepartmentRepository deptRepo) { }

// âœ… Fix 2: Use Lazy<T> to break the cycle
public class DepartmentService
{
    private readonly Lazy<IEmployeeService> _empService;
    public DepartmentService(Lazy<IEmployeeService> empService) => _empService = empService;
}

// âœ… Fix 3: Use events/mediator instead of direct dependency
public class EmployeeService
{
    private readonly IMediator _mediator;
    public async Task TransferAsync(int empId, int deptId) =>
        await _mediator.Publish(new EmployeeTransferred(empId, deptId));
}
```

---

## Q50. What are the trade-offs of using the service locator pattern?

**Definition:** Service Locator resolves dependencies by calling the container directly (`provider.GetService<T>()`) instead of declaring them in constructors.

**Answer:**

```csharp
// âŒ Service Locator (anti-pattern)
public class EmployeeService
{
    private readonly IServiceProvider _provider;
    public EmployeeService(IServiceProvider provider) => _provider = provider;

    public void DoWork()
    {
        var repo = _provider.GetRequiredService<IEmployeeRepository>(); // Hidden dependency!
    }
}

// âœ… Constructor Injection (preferred)
public class EmployeeService
{
    private readonly IEmployeeRepository _repo; // Explicit dependency
    public EmployeeService(IEmployeeRepository repo) => _repo = repo;
}
```

| Aspect | Service Locator | Constructor Injection |
|--------|----------------|---------------------|
| Dependencies visible? | âŒ Hidden inside methods | âœ… Clear in constructor |
| Testability | âŒ Must set up full container | âœ… Pass mocks directly |
| Compile-time safety | âŒ Runtime resolution errors | âœ… Missing deps caught at build |
| Refactoring | âŒ Can't easily find what depends on what | âœ… IDE shows references |

**When Service Locator is acceptable:**
- Factory patterns where the type is determined at runtime
- Background services creating scopes (`IServiceScopeFactory`)
- Plugin systems loading types dynamically


---



# Section D: Controllers, Routing, Filters, and API Behavior (Q51â€“70)

---

## Q51. Difference between MVC controllers, API controllers, and Minimal APIs

**Answer:**

| Feature | MVC Controller | API Controller | Minimal API |
|---------|---------------|----------------|-------------|
| Base Class | `Controller` | `ControllerBase` | None |
| Views | âœ… Returns HTML | âŒ Returns data | âŒ Returns data |
| Attribute | None / `[Controller]` | `[ApiController]` | N/A |
| Model Validation | Manual `ModelState` | Automatic 400 | Manual or endpoint filters |
| Routing | Conventional + Attribute | Attribute | Inline `app.MapGet()` |
| Best For | Web apps with views | REST APIs | Small APIs, microservices |

```csharp
// MVC Controller
public class HomeController : Controller
{
    public IActionResult Index() => View(); // Returns HTML
}

// API Controller
[ApiController]
[Route("api/[controller]")]
public class EmployeesController : ControllerBase
{
    [HttpGet("{id}")]
    public async Task<ActionResult<Employee>> Get(int id) => Ok(employee);
}

// Minimal API
app.MapGet("/api/employees/{id}", async (int id, IEmployeeService svc) =>
    await svc.GetByIdAsync(id) is Employee emp 
        ? Results.Ok(emp) 
        : Results.NotFound());
```

---

## Q52. What does the [ApiController] attribute provide?

**Answer:**

```csharp
[ApiController] // Adds these behaviors:
[Route("api/[controller]")]
public class EmployeesController : ControllerBase { }
```

1. **Automatic model validation** â€” Returns 400 automatically if `ModelState` is invalid
2. **Binding source inference** â€” `[FromBody]` for complex types, `[FromRoute]`/`[FromQuery]` for simple types
3. **Problem Details responses** â€” Returns `ProblemDetails` for 400+ status codes
4. **Attribute routing required** â€” Conventional routing is disabled

Without `[ApiController]`, you'd have to manually check `ModelState.IsValid` in every action.

---

## Q53. What is an attribute in C# and how is it used in ASP.NET Core?

**Definition:** Attributes are metadata annotations applied to classes, methods, parameters, or properties using `[SquareBracket]` syntax. They're read at runtime via reflection.

**Answer:**

```csharp
// Built-in ASP.NET Core attributes
[HttpGet("{id}")]                 // Routing
[Authorize(Roles = "Admin")]      // Security
[Required, StringLength(100)]     // Validation
[FromBody]                        // Model binding
[ProducesResponseType(200)]       // API documentation
[ApiController]                   // API behavior

// Custom attribute
[AttributeUsage(AttributeTargets.Method)]
public class AuditLogAttribute : Attribute
{
    public string Action { get; }
    public AuditLogAttribute(string action) => Action = action;
}

// Usage
[AuditLog("EmployeeCreated")]
[HttpPost]
public async Task<IActionResult> Create(CreateEmployeeDto dto) { }
```

---

## Q54. What are conventional routing and attribute routing?

**Answer:**

```csharp
// Conventional Routing â€” defined in Program.cs (MVC pattern)
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
// URL: /Employees/Details/5 â†’ EmployeesController.Details(5)

// Attribute Routing â€” defined on controller/action (API pattern)
[Route("api/[controller]")]
public class EmployeesController : ControllerBase
{
    [HttpGet("{id:int}")]           // GET /api/employees/5
    public IActionResult Get(int id) { }

    [HttpGet("department/{dept}")] // GET /api/employees/department/HR
    public IActionResult GetByDept(string dept) { }
}
```

**Rule:** Use **attribute routing** for APIs (precise control). Use **conventional routing** for MVC web apps (convention over configuration).

---

## Q55. How do route constraints work?

**Answer:** Route constraints restrict which values a route parameter accepts.

```csharp
[HttpGet("{id:int}")]                  // Only integers
[HttpGet("{name:alpha}")]              // Only letters
[HttpGet("{id:int:min(1)}")]           // Integer >= 1
[HttpGet("{slug:regex(^[a-z-]+$)}")]   // Regex match
[HttpGet("{date:datetime}")]           // Must be a valid date
[HttpGet("{id:guid}")]                 // Must be a GUID
[HttpGet("{page:int:range(1,100)}")]   // Integer between 1-100
[HttpGet("{name:minlength(2):maxlength(50)}")] // Length constraints
```

```csharp
// Custom constraint
public class EvenNumberConstraint : IRouteConstraint
{
    public bool Match(HttpContext? ctx, IRouter? route, string routeKey,
        RouteValueDictionary values, RouteDirection direction)
    {
        return int.TryParse(values[routeKey]?.ToString(), out var num) && num % 2 == 0;
    }
}

// Register
builder.Services.AddRouting(options =>
    options.ConstraintMap.Add("even", typeof(EvenNumberConstraint)));

// Usage: GET /api/employees/{id:even}
```

---

## Q56. What are the five types of MVC filters?

**Answer:**

| Filter Type | Interface | Runs When | Example |
|------------|-----------|-----------|---------|
| **Authorization** | `IAuthorizationFilter` | First, before everything | Check permissions |
| **Resource** | `IResourceFilter` | Before/after model binding | Caching, short-circuit |
| **Action** | `IActionFilter` | Before/after action execution | Logging, validation |
| **Exception** | `IExceptionFilter` | When action throws exception | Error handling |
| **Result** | `IResultFilter` | Before/after result execution | Modify response |

```csharp
// Action Filter example
public class LogActionFilter : IAsyncActionFilter
{
    private readonly ILogger<LogActionFilter> _logger;

    public async Task OnActionExecutionAsync(ActionExecutingContext context, 
        ActionExecutionDelegate next)
    {
        _logger.LogInformation("Executing: {Action}", context.ActionDescriptor.DisplayName);
        var result = await next(); // Execute the action
        _logger.LogInformation("Executed: {Action}, Status: {Status}", 
            context.ActionDescriptor.DisplayName,
            result.Exception == null ? "Success" : "Failed");
    }
}
```

---

## Q57. What is the execution order of MVC filters?

**Answer:**

```
Request â†’
  1. Authorization Filters
  2. Resource Filters (OnResourceExecuting)
    3. Model Binding
    4. Action Filters (OnActionExecuting)
      5. ACTION METHOD EXECUTES
    6. Action Filters (OnActionExecuted)
    7. Exception Filters (if exception thrown)
    8. Result Filters (OnResultExecuting)
      9. RESULT EXECUTES (serialization)
    10. Result Filters (OnResultExecuted)
  11. Resource Filters (OnResourceExecuted)
â† Response
```

**Scope order:** Global â†’ Controller â†’ Action (going in), Action â†’ Controller â†’ Global (going out).

---

## Q58. Difference between authorization filter and authorization middleware

**Answer:**

| Aspect | Authorization Middleware | Authorization Filter |
|--------|------------------------|---------------------|
| Scope | All requests | Only MVC actions |
| Placement | In pipeline (`app.UseAuthorization()`) | On controllers/actions (`[Authorize]`) |
| Access to | `HttpContext` | `ActionContext`, endpoint metadata |
| Runs | Before routing resolves endpoint | After routing, before action |

**Best practice:** Use `[Authorize]` attributes + authorization middleware together. The middleware evaluates the policies defined by the attributes.

---

## Q59. Difference between action filter and middleware

**Answer:**

| Aspect | Middleware | Action Filter |
|--------|-----------|---------------|
| Scope | All HTTP requests | Only MVC/API actions |
| Access to | `HttpContext` only | `ActionContext`, `ModelState`, action arguments |
| Order | Pipeline order | Global â†’ Controller â†’ Action |
| DI | Via `InvokeAsync` params or `IMiddleware` | Constructor injection |

**Use middleware for:** Cross-cutting concerns (logging, timing, headers).
**Use filters for:** MVC-specific concerns (validation, model transformation, action-level auth).

---

## Q60. When would you use an exception filter instead of global exception-handling middleware?

**Answer:**

- **Exception middleware** â€” catches ALL exceptions from the entire pipeline (including middleware errors)
- **Exception filter** â€” catches only exceptions from MVC action execution

```csharp
// Use exception FILTER when you need MVC context (controller name, action, model state)
public class ApiExceptionFilter : IExceptionFilter
{
    public void OnException(ExceptionContext context)
    {
        if (context.Exception is NotFoundException)
        {
            context.Result = new NotFoundObjectResult(new ProblemDetails
            {
                Title = "Not Found",
                Detail = context.Exception.Message
            });
            context.ExceptionHandled = true;
        }
    }
}

// Use exception MIDDLEWARE for everything else (preferred for APIs)
app.UseExceptionHandler("/error");
```

**My preference:** I use global exception middleware for consistent error responses and keep exception filters for controller-specific error transformations.

---

## Q61. What are model binding and model validation?

**Answer:**

**Model Binding** â€” Maps HTTP request data (route, query, body, headers, form) to action method parameters and C# objects.

**Model Validation** â€” Checks that bound values meet defined rules (data annotations, `IValidatableObject`, FluentValidation).

```csharp
// Model with validation attributes
public class CreateEmployeeDto
{
    [Required(ErrorMessage = "Name is required")]
    [StringLength(100, MinimumLength = 2)]
    public string Name { get; set; }

    [Required, EmailAddress]
    public string Email { get; set; }

    [Range(18, 65, ErrorMessage = "Age must be between 18 and 65")]
    public int Age { get; set; }
}

// Controller â€” with [ApiController], validation is automatic
[HttpPost]
public IActionResult Create([FromBody] CreateEmployeeDto dto)
{
    // If validation fails, 400 is returned automatically
    // This code only runs if dto is valid
    return Ok(_service.Create(dto));
}
```

---

## Q62. Difference between [FromBody], [FromRoute], [FromQuery], [FromHeader], [FromForm]

**Answer:**

```csharp
[HttpPut("{id}")]
public IActionResult Update(
    [FromRoute] int id,                    // From URL: /api/employees/5
    [FromQuery] bool notify,               // From query: ?notify=true
    [FromHeader(Name = "X-Tenant")] string tenant, // From header
    [FromBody] UpdateEmployeeDto dto)      // From JSON body
{
    // id = 5, notify = true, tenant = "acme", dto = deserialized JSON
}

[HttpPost("upload")]
public IActionResult Upload(
    [FromForm] IFormFile file,             // From multipart form
    [FromForm] string description)         // From form field
{ }
```

| Source | Attribute | Typical Data |
|--------|-----------|-------------|
| URL path | `[FromRoute]` | Resource IDs |
| Query string | `[FromQuery]` | Filters, pagination |
| Request body | `[FromBody]` | JSON/XML payloads |
| HTTP headers | `[FromHeader]` | Auth tokens, tenant ID |
| Form data | `[FromForm]` | File uploads |

---

## Q63. How does automatic model validation work with [ApiController]?

**Answer:** With `[ApiController]`, if `ModelState` is invalid, the framework **automatically returns 400 Bad Request** with a `ValidationProblemDetails` response before your action code executes.

```json
// Automatic response for invalid model
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Name": ["The Name field is required."],
    "Email": ["The Email field is not a valid e-mail address."]
  }
}
```

This is powered by a built-in action filter called `ModelStateInvalidFilter`.

---

## Q64. How do you customize validation responses?

**Answer:**

```csharp
builder.Services.AddControllers()
    .ConfigureApiBehaviorOptions(options =>
    {
        options.InvalidModelStateResponseFactory = context =>
        {
            var errors = context.ModelState
                .Where(e => e.Value?.Errors.Count > 0)
                .ToDictionary(
                    e => e.Key,
                    e => e.Value!.Errors.Select(err => err.ErrorMessage).ToArray()
                );

            var problemDetails = new ValidationProblemDetails(context.ModelState)
            {
                Status = StatusCodes.Status422UnprocessableEntity,
                Title = "Validation Failed",
                Instance = context.HttpContext.Request.Path
            };

            return new UnprocessableEntityObjectResult(problemDetails);
        };
    });
```

---

## Q65. What are action constraints and endpoint metadata?

**Answer:**

**Action constraints** determine whether an action can handle a specific request:
```csharp
// Consumes constraint â€” only accepts JSON
[HttpPost]
[Consumes("application/json")]
public IActionResult CreateJson([FromBody] EmployeeDto dto) { }

// Consumes constraint â€” only accepts XML
[HttpPost]
[Consumes("application/xml")]
public IActionResult CreateXml([FromBody] EmployeeDto dto) { }
```

**Endpoint metadata** is data attached to endpoints, readable by middleware:
```csharp
app.MapGet("/api/employees", GetEmployees)
    .WithMetadata(new TagsAttribute("Employees"))
    .RequireAuthorization("AdminPolicy");

// Read metadata in middleware
var endpoint = context.GetEndpoint();
var tags = endpoint?.Metadata.GetMetadata<TagsAttribute>();
```

---

## Q66. ActionResult<T>, IActionResult, and IResult

**Answer:**

| Type | Used In | Typed Response? | Example |
|------|---------|-----------------|---------|
| `IActionResult` | Controllers | No | `return Ok()`, `return NotFound()` |
| `ActionResult<T>` | Controllers | Yes (for Swagger) | `return employee` or `return NotFound()` |
| `IResult` | Minimal APIs | No | `Results.Ok(employee)` |

```csharp
// IActionResult â€” flexible but no type info for Swagger
[HttpGet("{id}")]
public async Task<IActionResult> Get(int id)
{
    var emp = await _service.GetByIdAsync(id);
    return emp == null ? NotFound() : Ok(emp);
}

// ActionResult<T> â€” preferred for APIs (Swagger knows the return type)
[HttpGet("{id}")]
[ProducesResponseType(typeof(Employee), 200)]
[ProducesResponseType(404)]
public async Task<ActionResult<Employee>> Get(int id)
{
    var emp = await _service.GetByIdAsync(id);
    return emp == null ? NotFound() : emp; // Implicit conversion
}

// IResult â€” Minimal APIs
app.MapGet("/api/employees/{id}", async (int id, IEmployeeService svc) =>
    await svc.GetByIdAsync(id) is Employee emp
        ? Results.Ok(emp)
        : Results.NotFound());
```

---

## Q67. Can a controller action return different HTTP response types?

**Answer:** Yes. Document them with `[ProducesResponseType]`:

```csharp
[HttpPost]
[ProducesResponseType(typeof(Employee), StatusCodes.Status201Created)]
[ProducesResponseType(typeof(ValidationProblemDetails), StatusCodes.Status400BadRequest)]
[ProducesResponseType(typeof(ProblemDetails), StatusCodes.Status409Conflict)]
public async Task<ActionResult<Employee>> Create(CreateEmployeeDto dto)
{
    if (await _service.ExistsAsync(dto.Email))
        return Conflict(new ProblemDetails { Detail = "Employee already exists" });

    var employee = await _service.CreateAsync(dto);
    return CreatedAtAction(nameof(Get), new { id = employee.Id }, employee);
}
```

---

## Q68. What are Minimal APIs? When choose over controllers?

**Answer:**

```csharp
// Minimal API â€” concise, no controllers
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IEmployeeService, EmployeeService>();
var app = builder.Build();

app.MapGet("/api/employees", async (IEmployeeService svc) => 
    Results.Ok(await svc.GetAllAsync()));

app.MapGet("/api/employees/{id}", async (int id, IEmployeeService svc) => 
    await svc.GetByIdAsync(id) is Employee emp ? Results.Ok(emp) : Results.NotFound());

app.MapPost("/api/employees", async (CreateEmployeeDto dto, IEmployeeService svc) =>
{
    var emp = await svc.CreateAsync(dto);
    return Results.Created($"/api/employees/{emp.Id}", emp);
});

app.Run();
```

**Choose Minimal APIs when:** Small microservices, few endpoints, prototyping, Azure Functions-like simplicity.
**Choose Controllers when:** Large APIs with many endpoints, complex filter pipelines, team familiar with MVC patterns, need for `[ApiController]` features.

---

## Q69. Endpoint filters vs MVC filters

**Answer:**

```csharp
// Endpoint filter (for Minimal APIs)
app.MapPost("/api/employees", CreateEmployee)
    .AddEndpointFilter(async (context, next) =>
    {
        var dto = context.GetArgument<CreateEmployeeDto>(0);
        if (string.IsNullOrEmpty(dto.Name))
            return Results.ValidationProblem(
                new Dictionary<string, string[]> { ["Name"] = ["Name is required"] });
        
        return await next(context);
    });
```

| Feature | MVC Filters | Endpoint Filters |
|---------|------------|-----------------|
| Works with | Controllers | Minimal APIs |
| Types | Auth, Resource, Action, Exception, Result | Single type |
| Registration | `[ServiceFilter]`, global, per-controller | `.AddEndpointFilter()` |
| Access to | `ActionContext`, `ModelState` | `EndpointFilterInvocationContext` |

---

## Q70. Reusable validation and authorization logic across endpoints

**Answer:**

```csharp
// Reusable validation filter
public class ValidationFilter<T> : IEndpointFilter where T : class
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context, EndpointFilterDelegate next)
    {
        var dto = context.Arguments.OfType<T>().FirstOrDefault();
        if (dto == null) return Results.BadRequest("Request body required");

        var validator = context.HttpContext.RequestServices.GetService<IValidator<T>>();
        if (validator != null)
        {
            var result = await validator.ValidateAsync(dto);
            if (!result.IsValid)
                return Results.ValidationProblem(result.ToDictionary());
        }
        return await next(context);
    }
}

// Apply to multiple endpoints
app.MapPost("/api/employees", CreateEmployee).AddEndpointFilter<ValidationFilter<CreateEmployeeDto>>();
app.MapPut("/api/employees/{id}", UpdateEmployee).AddEndpointFilter<ValidationFilter<UpdateEmployeeDto>>();

// Reusable authorization via policies
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("HrManagerOnly", policy =>
        policy.RequireRole("HrManager").RequireClaim("Department"));
});

// Apply policy to a route group
var hrGroup = app.MapGroup("/api/hr").RequireAuthorization("HrManagerOnly");
hrGroup.MapGet("/employees", GetEmployees);
hrGroup.MapPost("/employees", CreateEmployee);
```


---



# Section E: REST API and HTTP Fundamentals (Q71â€“90)

---

## Q71. What is REST, and what makes an API RESTful?

**Definition:** REST (Representational State Transfer) is an architectural style for networked applications. A RESTful API uses HTTP methods on resources identified by URLs.

**Answer â€” REST constraints:**
1. **Client-Server** â€” Separation of concerns
2. **Stateless** â€” Each request contains all information needed; server stores no session
3. **Cacheable** â€” Responses declare whether they're cacheable
4. **Uniform Interface** â€” Resources identified by URIs, manipulated through representations
5. **Layered System** â€” Client doesn't know if it's talking to end server or intermediary
6. **Code on Demand (optional)** â€” Server can send executable code

```
GET    /api/employees          â†’ List employees
GET    /api/employees/42       â†’ Get employee 42
POST   /api/employees          â†’ Create employee
PUT    /api/employees/42       â†’ Replace employee 42
PATCH  /api/employees/42       â†’ Partially update employee 42
DELETE /api/employees/42       â†’ Delete employee 42
```

---

## Q72. Difference between REST and SOAP

| Aspect | REST | SOAP |
|--------|------|------|
| Protocol | HTTP | Any (HTTP, SMTP, TCP) |
| Format | JSON, XML, any | XML only (SOAP envelope) |
| Contract | OpenAPI/Swagger (optional) | WSDL (required) |
| State | Stateless | Can be stateful |
| Performance | Lightweight | Heavy (XML overhead) |
| Caching | HTTP caching built-in | Not built-in |
| Error Handling | HTTP status codes | SOAP Fault elements |

**Real-World:** Our HRMS uses REST for all new APIs. We still maintain a SOAP endpoint for an old ERP integration that requires WSDL-based contracts.

---

## Q73. HTTP methods and how they differ

| Method | Purpose | Request Body | Idempotent | Safe |
|--------|---------|-------------|------------|------|
| `GET` | Read resource | No | Yes | Yes |
| `POST` | Create resource | Yes | No | No |
| `PUT` | Replace entire resource | Yes | Yes | No |
| `PATCH` | Partial update | Yes | No* | No |
| `DELETE` | Remove resource | Optional | Yes | No |

```csharp
[HttpGet("{id}")]     // GET /api/employees/5 â€” Read
public async Task<ActionResult<Employee>> Get(int id) { }

[HttpPost]            // POST /api/employees â€” Create
public async Task<ActionResult<Employee>> Create(CreateEmployeeDto dto) { }

[HttpPut("{id}")]     // PUT /api/employees/5 â€” Full replace
public async Task<IActionResult> Update(int id, UpdateEmployeeDto dto) { }

[HttpPatch("{id}")]   // PATCH /api/employees/5 â€” Partial update
public async Task<IActionResult> Patch(int id, JsonPatchDocument<Employee> patch) { }

[HttpDelete("{id}")]  // DELETE /api/employees/5 â€” Delete
public async Task<IActionResult> Delete(int id) { }
```

---

## Q74. What does idempotency mean?

**Definition:** An operation is **idempotent** if performing it multiple times produces the same result as performing it once.

**Answer:**

| Method | Idempotent? | Why |
|--------|------------|-----|
| `GET` | âœ… Yes | Reading doesn't change state |
| `PUT` | âœ… Yes | Replacing with same data = same result |
| `DELETE` | âœ… Yes | Deleting already-deleted resource = still deleted |
| `POST` | âŒ No | Each POST may create a new resource |
| `PATCH` | âŒ Maybe | Depends on operation (increment vs set) |

**Real-World Example:** If a client sends `PUT /employees/5 { name: "John" }` three times due to network retries, the employee's name is still "John". But `POST /employees` three times could create three duplicate records.

---

## Q75. If POST can update a resource, why use PUT or PATCH?

**Answer:** Semantics and idempotency.

- **PUT** = "Replace the entire resource at this URL" â€” idempotent, safe to retry
- **PATCH** = "Apply partial changes" â€” for updating just salary without resending the whole object
- **POST** = "Create a new resource" â€” not idempotent, retries can create duplicates

```csharp
// PUT â€” client sends the COMPLETE resource
PUT /api/employees/5
{ "name": "John", "email": "john@company.com", "department": "HR", "salary": 75000 }

// PATCH â€” client sends ONLY what changed
PATCH /api/employees/5
{ "salary": 80000 }

// POST â€” creates new (not idempotent without idempotency key)
POST /api/employees
{ "name": "Jane", "email": "jane@company.com" }
```

---

## Q76. Should a GET request have a body?

**Answer:** **No**, in practice.

The HTTP spec (RFC 9110) says a GET body has "no defined semantics." While technically allowed, many tools and libraries drop or ignore GET request bodies:
- Browsers don't send GET bodies
- Many proxies strip them
- Swagger/OpenAPI doesn't support it
- `HttpClient` makes it awkward

**If you need complex query parameters**, use:
```
GET /api/employees?department=HR&minSalary=50000&sort=name
```

For truly complex queries, use `POST` with a body (some teams call this "search endpoint"):
```
POST /api/employees/search
{ "departments": ["HR", "IT"], "salaryRange": { "min": 50000, "max": 100000 } }
```

---

## Q77. Why should GET not be used to create or modify resources?

**Answer:**
1. **GET is safe** â€” clients/proxies/crawlers assume GET doesn't modify state
2. **Caching** â€” GET responses are cached by browsers, CDNs, proxies. A cached "create" would silently skip the operation
3. **URL logging** â€” GET parameters appear in URLs â†’ server logs, browser history, referer headers
4. **CSRF vulnerability** â€” `<img src="/api/delete-employee/5">` would trigger a GET
5. **Idempotency contracts** â€” Retry logic assumes GET is safe to repeat

---

## Q78. Most important HTTP status codes for Web APIs

```csharp
// Success
return Ok(employee);               // 200 OK
return Created(uri, employee);      // 201 Created
return NoContent();                 // 204 No Content (successful DELETE/PUT)

// Client Errors
return BadRequest(problemDetails);  // 400 Bad Request (malformed request)
return Unauthorized();              // 401 Unauthorized (not authenticated)
return Forbid();                    // 403 Forbidden (authenticated but not authorized)
return NotFound();                  // 404 Not Found
return Conflict(problemDetails);    // 409 Conflict (duplicate, concurrency)
return UnprocessableEntity();       // 422 Unprocessable (validation failed)
// 429 Too Many Requests (rate limited)

// Server Errors
return StatusCode(500);             // 500 Internal Server Error
// 502 Bad Gateway (downstream service error)
// 503 Service Unavailable (maintenance/overload)
// 504 Gateway Timeout
```

---

## Q79. What is content negotiation?

**Definition:** Content negotiation is the process where client and server agree on the response format.

**Answer:**

- **`Accept` header** â€” What the client wants to receive: `Accept: application/json`
- **`Content-Type` header** â€” What the client is sending: `Content-Type: application/json`

```csharp
// Configure output formatters
builder.Services.AddControllers()
    .AddXmlSerializerFormatters()  // Support XML
    .AddJsonOptions(options =>
    {
        options.JsonSerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
    });

// Client requests XML
// GET /api/employees
// Accept: application/xml
// â†’ Response is XML

// Client requests JSON (default)
// GET /api/employees
// Accept: application/json
// â†’ Response is JSON
```

---

## Q80. What is serialization and deserialization in ASP.NET Core?

**Answer:**

- **Serialization** â€” Converting C# objects to JSON/XML for the response body
- **Deserialization** â€” Converting incoming JSON/XML to C# objects for model binding

```csharp
// Deserialization (incoming JSON â†’ C# object)
[HttpPost]
public IActionResult Create([FromBody] CreateEmployeeDto dto)
{
    // Framework deserializes: {"name":"John"} â†’ dto.Name = "John"
}

// Serialization (C# object â†’ outgoing JSON)
[HttpGet("{id}")]
public IActionResult Get(int id)
{
    var employee = new Employee { Id = 1, Name = "John" };
    return Ok(employee); // Framework serializes to {"id":1,"name":"John"}
}
```

---

## Q81. System.Text.Json vs Newtonsoft.Json

| Feature | System.Text.Json | Newtonsoft.Json |
|---------|-----------------|----------------|
| Default in | .NET Core 3.0+ | Must install NuGet |
| Performance | âœ… Faster, lower alloc | Slower |
| Features | Growing (covers most cases) | More complete |
| `$ref` support | Limited | Full |
| Custom converters | `JsonConverter<T>` | `JsonConverter` |
| LINQ to JSON | `JsonNode` (.NET 6+) | `JObject`, `JArray` |
| Polymorphism | `[JsonDerivedType]` (.NET 7+) | `TypeNameHandling` |

```csharp
// System.Text.Json (default)
builder.Services.AddControllers()
    .AddJsonOptions(opts =>
    {
        opts.JsonSerializerOptions.PropertyNamingPolicy = JsonNamingPolicy.CamelCase;
        opts.JsonSerializerOptions.Converters.Add(new JsonStringEnumConverter());
        opts.JsonSerializerOptions.DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull;
    });

// Newtonsoft.Json (when you need advanced features)
builder.Services.AddControllers().AddNewtonsoftJson(opts =>
{
    opts.SerializerSettings.ReferenceLoopHandling = ReferenceLoopHandling.Ignore;
    opts.SerializerSettings.NullValueHandling = NullValueHandling.Ignore;
});
```

**My preference:** Use `System.Text.Json` by default. Switch to Newtonsoft only when you need features like `JsonPatchDocument`, complex polymorphism, or `JObject` manipulation.

---

## Q82. JSON vs XML trade-offs

| Aspect | JSON | XML |
|--------|------|-----|
| Size | Smaller | Larger (tags + attributes) |
| Readability | Easy | Verbose |
| Schema | JSON Schema (optional) | XSD (strong schema) |
| Namespaces | No | Yes |
| Comments | Not standard | Supported |
| Use in APIs | Dominant (95%+) | Legacy/enterprise/SOAP |

---

## Q83. HTTP headers important for caching and security

**Caching headers:**
```
Cache-Control: public, max-age=3600    // Cache for 1 hour
ETag: "abc123"                          // Resource version
Last-Modified: Wed, 01 Oct 2025 07:28:00 GMT
Vary: Accept, Authorization             // Cache varies by these headers
```

**Security headers:**
```
Strict-Transport-Security: max-age=31536000; includeSubDomains  // HSTS
X-Content-Type-Options: nosniff         // Prevent MIME sniffing
X-Frame-Options: DENY                   // Prevent clickjacking
Content-Security-Policy: default-src 'self'  // XSS protection
X-XSS-Protection: 0                    // Disable legacy XSS filter
```

---

## Q84. Difference between 401 Unauthorized and 403 Forbidden

| Code | Meaning | Scenario |
|------|---------|----------|
| **401** | Not authenticated â€” "Who are you?" | No token, expired token, invalid token |
| **403** | Authenticated but not authorized â€” "I know you, but you can't do this" | Employee trying to access admin endpoint |

```csharp
// 401 â€” missing or invalid token
[Authorize]
public IActionResult Get() { } // Returns 401 if no valid JWT

// 403 â€” valid token but wrong role
[Authorize(Roles = "Admin")]
public IActionResult Delete() { } // Returns 403 if user is not Admin
```

---

## Q85. Difference between 400, 404, 409, and 422

| Code | When to Use | Example |
|------|------------|---------|
| **400** | Malformed request (can't parse) | Invalid JSON syntax |
| **404** | Resource doesn't exist | `GET /employees/999` â†’ no such employee |
| **409** | Conflict with current state | Duplicate email, concurrency conflict |
| **422** | Valid syntax but invalid data | Email format wrong, age out of range |

```csharp
[HttpPost]
public async Task<IActionResult> Create(CreateEmployeeDto dto)
{
    if (await _repo.EmailExistsAsync(dto.Email))
        return Conflict(new ProblemDetails { Detail = "Email already registered" }); // 409

    // Validation handled by [ApiController] â†’ 400 or 422
    var emp = await _service.CreateAsync(dto);
    return CreatedAtAction(nameof(Get), new { id = emp.Id }, emp); // 201
}
```

---

## Q86. Consistent error responses using ProblemDetails

**Answer:**

```csharp
// Program.cs â€” configure ProblemDetails globally
builder.Services.AddProblemDetails(options =>
{
    options.CustomizeProblemDetails = ctx =>
    {
        ctx.ProblemDetails.Extensions["traceId"] = ctx.HttpContext.TraceIdentifier;
        ctx.ProblemDetails.Extensions["instance"] = ctx.HttpContext.Request.Path.Value;
    };
});

app.UseExceptionHandler();
app.UseStatusCodePages();

// Custom exception handling with ProblemDetails
app.UseExceptionHandler(errorApp =>
{
    errorApp.Run(async context =>
    {
        var exception = context.Features.Get<IExceptionHandlerFeature>()?.Error;
        var problem = exception switch
        {
            NotFoundException e => new ProblemDetails
            {
                Status = 404, Title = "Not Found", Detail = e.Message
            },
            ConflictException e => new ProblemDetails
            {
                Status = 409, Title = "Conflict", Detail = e.Message
            },
            _ => new ProblemDetails
            {
                Status = 500, Title = "Internal Server Error",
                Detail = "An unexpected error occurred"
            }
        };
        
        context.Response.StatusCode = problem.Status!.Value;
        await context.Response.WriteAsJsonAsync(problem);
    });
});
```

Response:
```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5",
  "title": "Not Found",
  "status": 404,
  "detail": "Employee with ID 999 was not found",
  "instance": "/api/employees/999",
  "traceId": "0HMVFE0A284AM:00000001"
}
```

---

## Q87. ETags, If-Match, and conditional requests

**Definition:** ETags are version identifiers for resources, enabling conditional requests to prevent unnecessary data transfer and lost updates.

**Answer:**

```csharp
[HttpGet("{id}")]
public async Task<IActionResult> Get(int id)
{
    var employee = await _repo.GetByIdAsync(id);
    var etag = $"\"{employee.RowVersion.ToBase64()}\"";
    
    Response.Headers.ETag = etag;
    
    // If client sends If-None-Match and ETag matches â†’ 304 Not Modified
    if (Request.Headers.IfNoneMatch == etag)
        return StatusCode(304);
    
    return Ok(employee);
}

[HttpPut("{id}")]
public async Task<IActionResult> Update(int id, UpdateEmployeeDto dto)
{
    // Client must send If-Match with the ETag they received
    var ifMatch = Request.Headers.IfMatch.ToString();
    var employee = await _repo.GetByIdAsync(id);
    var currentEtag = $"\"{employee.RowVersion.ToBase64()}\"";
    
    if (ifMatch != currentEtag)
        return StatusCode(412); // 412 Precondition Failed â€” data has changed
    
    await _repo.UpdateAsync(employee, dto);
    return NoContent();
}
```

---

## Q88. Preventing lost updates when two clients modify the same resource

**Answer:** Use **optimistic concurrency** with ETags or row versions.

```csharp
// EF Core entity with concurrency token
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
    
    [Timestamp] // SQL Server rowversion
    public byte[] RowVersion { get; set; }
}

// Update with concurrency check
public async Task<IActionResult> Update(int id, UpdateEmployeeDto dto)
{
    var employee = await _context.Employees.FindAsync(id);
    employee.Name = dto.Name;
    employee.RowVersion = dto.RowVersion; // Client sends back the version they read
    
    try
    {
        await _context.SaveChangesAsync();
        return NoContent();
    }
    catch (DbUpdateConcurrencyException)
    {
        return Conflict(new ProblemDetails
        {
            Detail = "Record was modified by another user. Please reload and try again."
        });
    }
}
```

---

## Q89. How should an API handle duplicate client requests?

**Answer:** Implement **idempotency keys**:

```csharp
[HttpPost]
public async Task<IActionResult> Create(
    [FromHeader(Name = "Idempotency-Key")] string idempotencyKey,
    CreateEmployeeDto dto)
{
    // Check if this key was already processed
    var existing = await _cache.GetAsync<Employee>($"idempotency:{idempotencyKey}");
    if (existing != null)
        return CreatedAtAction(nameof(Get), new { id = existing.Id }, existing);
    
    var employee = await _service.CreateAsync(dto);
    
    // Store result for this idempotency key (TTL: 24 hours)
    await _cache.SetAsync($"idempotency:{idempotencyKey}", employee, 
        TimeSpan.FromHours(24));
    
    return CreatedAtAction(nameof(Get), new { id = employee.Id }, employee);
}
```

---

## Q90. Designing a backward-compatible API

**Answer:**

1. **Never remove fields** â€” only add new optional fields
2. **API versioning** â€” `/api/v1/employees`, `/api/v2/employees`
3. **Default values** â€” New required fields have defaults for old clients
4. **Deprecation headers** â€” `Sunset: Sat, 01 Jan 2027 00:00:00 GMT`
5. **Additive changes only** â€” New endpoints, new optional query params

```csharp
// V1 response
{ "name": "John Doe", "department": "HR" }

// V2 response â€” added fields, kept old ones
{ "name": "John Doe", "firstName": "John", "lastName": "Doe", "department": "HR", "departmentId": 5 }

// Versioning
[ApiVersion("1.0")]
[Route("api/v{version:apiVersion}/employees")]
public class EmployeesV1Controller : ControllerBase { }

[ApiVersion("2.0")]
[Route("api/v{version:apiVersion}/employees")]
public class EmployeesV2Controller : ControllerBase { }
```


---



# Section F: Authentication, Authorization, and Security (Q91â€“114)

---

## Q91. Difference between authentication and authorization

**Definition:**
- **Authentication** = "Who are you?" â€” Verifying identity
- **Authorization** = "What can you do?" â€” Verifying permissions

**Real-World Example:** When an HR manager logs into our HRMS:
- Authentication: JWT token validates their identity (they are "Sarah, HR Manager")
- Authorization: Policy checks whether Sarah can access salary records (only HR Managers can)

**Answer:**
```csharp
app.UseAuthentication();  // WHO are you? (reads JWT, sets ClaimsPrincipal)
app.UseAuthorization();   // WHAT can you do? (evaluates policies/roles)

// Authentication â€” proves identity
[Authorize]  // Just needs to be authenticated
public IActionResult GetMyProfile() { }

// Authorization â€” proves permission
[Authorize(Roles = "HrManager")]  // Must have HrManager role
public IActionResult GetSalaries() { }
```

---

## Q92. How do you implement JWT bearer authentication in ASP.NET Core?

**Answer:**

```csharp
// Program.cs
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidateAudience = true,
            ValidAudience = builder.Configuration["Jwt:Audience"],
            ValidateLifetime = true,
            ClockSkew = TimeSpan.FromMinutes(5),
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:SecretKey"]!))
        };
    });

// Generate token
public string GenerateToken(Employee employee)
{
    var claims = new[]
    {
        new Claim(ClaimTypes.NameIdentifier, employee.Id.ToString()),
        new Claim(ClaimTypes.Email, employee.Email),
        new Claim(ClaimTypes.Role, employee.Role),
        new Claim("DepartmentId", employee.DepartmentId.ToString())
    };

    var key = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_config["Jwt:SecretKey"]!));
    var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

    var token = new JwtSecurityToken(
        issuer: _config["Jwt:Issuer"],
        audience: _config["Jwt:Audience"],
        claims: claims,
        expires: DateTime.UtcNow.AddMinutes(60),
        signingCredentials: creds);

    return new JwtSecurityTokenHandler().WriteToken(token);
}
```

---

## Q93. What are the three parts of a signed JWT?

**Answer:**

A JWT has three Base64URL-encoded parts separated by dots: `header.payload.signature`

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.   â† Header
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6Ikp.   â† Payload
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQss   â† Signature
```

1. **Header** â€” Algorithm + token type
```json
{ "alg": "HS256", "typ": "JWT" }
```

2. **Payload** â€” Claims (user data)
```json
{
  "sub": "42",
  "email": "john@company.com",
  "role": "HrManager",
  "DepartmentId": "5",
  "exp": 1735689600,
  "iss": "hrms-api",
  "aud": "hrms-client"
}
```

3. **Signature** â€” `HMACSHA256(base64(header) + "." + base64(payload), secret)`

âš ï¸ **Key point:** JWT payload is **Base64 encoded, NOT encrypted**. Anyone can decode it. Never put passwords or sensitive PII in JWT.

---

## Q94. Difference between a signed JWT and an encrypted token

| Feature | Signed JWT (JWS) | Encrypted JWT (JWE) |
|---------|-----------------|---------------------|
| Algorithm | HS256, RS256, etc. | RSA-OAEP, AES-GCM, etc. |
| Payload visible? | âœ… Yes (Base64 decoded) | âŒ No (encrypted) |
| Tamper-proof? | âœ… Yes (signature fails) | âœ… Yes |
| Performance | Fast | Slower |
| Use when | Claims not sensitive | Claims contain PII/secrets |

In 99% of projects, signed JWTs (JWS) are sufficient. We use JWE only when JWTs are stored in cookies and contain sensitive claims like SSN.

---

## Q95. How should an API validate a JWT?

**Answer:** Validate ALL of these:

```csharp
options.TokenValidationParameters = new TokenValidationParameters
{
    // 1. Signature â€” token wasn't tampered with
    ValidateIssuerSigningKey = true,
    IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(secretKey)),

    // 2. Issuer â€” token came from OUR auth server
    ValidateIssuer = true,
    ValidIssuer = "https://auth.mycompany.com",

    // 3. Audience â€” token was meant for THIS API
    ValidateAudience = true,
    ValidAudience = "hrms-api",

    // 4. Expiration â€” token hasn't expired
    ValidateLifetime = true,
    ClockSkew = TimeSpan.FromMinutes(5) // Allow 5-min clock drift between servers
};
```

Missing any of these creates security holes. We had a bug where we disabled `ValidateAudience` â€” tokens from our mobile app (different audience) worked on the admin API.

---

## Q96. Claims-based, role-based, and policy-based authorization

**Answer:**

```csharp
// Role-based â€” simple, coarse-grained
[Authorize(Roles = "Admin,HrManager")]
public IActionResult GetAllEmployees() { }

// Claims-based â€” based on any claim value
[Authorize(Policy = "HasDepartmentClaim")]
public IActionResult GetDeptData() { }

builder.Services.AddAuthorization(options =>
{
    // Claims-based policy
    options.AddPolicy("HasDepartmentClaim", policy =>
        policy.RequireClaim("DepartmentId"));

    // Multiple requirements (AND logic)
    options.AddPolicy("SeniorHrManager", policy =>
    {
        policy.RequireRole("HrManager");
        policy.RequireClaim("YearsOfService", "5", "10", "15", "20");
    });

    // Custom requirement (most flexible)
    options.AddPolicy("DepartmentAccess", policy =>
        policy.Requirements.Add(new DepartmentAccessRequirement()));
});
```

---

## Q97. Custom authorization policies and requirements

**Answer:**

```csharp
// 1. Define the requirement
public class DepartmentAccessRequirement : IAuthorizationRequirement
{
    // Can have properties: public string RequiredDepartment { get; }
}

// 2. Implement the handler
public class DepartmentAccessHandler : AuthorizationHandler<DepartmentAccessRequirement>
{
    private readonly IHttpContextAccessor _httpContextAccessor;
    private readonly IEmployeeRepository _repo;

    public DepartmentAccessHandler(IHttpContextAccessor accessor, IEmployeeRepository repo)
    {
        _httpContextAccessor = accessor;
        _repo = repo;
    }

    protected override async Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        DepartmentAccessRequirement requirement)
    {
        var userDeptId = context.User.FindFirst("DepartmentId")?.Value;
        var httpContext = _httpContextAccessor.HttpContext;
        var requestedEmployeeId = httpContext?.GetRouteValue("id")?.ToString();

        if (userDeptId == null || requestedEmployeeId == null)
        {
            context.Fail();
            return;
        }

        var employee = await _repo.GetByIdAsync(int.Parse(requestedEmployeeId));
        if (employee?.DepartmentId.ToString() == userDeptId)
            context.Succeed(requirement);
        else
            context.Fail();
    }
}

// 3. Register
builder.Services.AddScoped<IAuthorizationHandler, DepartmentAccessHandler>();
builder.Services.AddAuthorization(options =>
    options.AddPolicy("DepartmentAccess", p => p.Requirements.Add(new DepartmentAccessRequirement())));

// 4. Use
[Authorize(Policy = "DepartmentAccess")]
[HttpGet("{id}")]
public IActionResult Get(int id) { }
```

---

## Q98. Difference between OAuth 2.0 and OpenID Connect

| Aspect | OAuth 2.0 | OpenID Connect (OIDC) |
|--------|-----------|----------------------|
| Purpose | Authorization (access to resources) | Authentication (who is the user) |
| Token | Access Token | Access Token + **ID Token** (JWT) |
| User info | No standard | `/userinfo` endpoint + ID Token claims |
| Protocol | Framework | Layer on top of OAuth 2.0 |

**Real-World:** We use Azure AD (OIDC provider). When a user logs in:
- OAuth 2.0 gives an `access_token` to call our API
- OIDC gives an `id_token` with user identity (name, email, department)

---

## Q99. When to use an identity provider vs custom JWT authentication?

**Use an Identity Provider (Azure AD, Auth0, Keycloak) when:**
- Multiple applications share the same users (SSO)
- You need social login (Google, Microsoft, GitHub)
- Regulatory compliance (MFA, audit logs built-in)
- You don't want to manage password hashing, reset flows, MFA

**Use custom JWT when:**
- Simple API with its own user store
- No SSO requirement
- Full control over claims structure
- Third-party IdP adds complexity or cost

**My recommendation:** Unless it's a simple standalone API, use an IdP. We spent 3 months building custom auth (JWT + refresh tokens + reset flows) that Keycloak would have given us in 2 days.

---

## Q100. How does refresh-token rotation work?

**Answer:**

```csharp
// Flow:
// 1. Login â†’ issue access token (15 min) + refresh token (7 days)
// 2. Access token expires â†’ client sends refresh token
// 3. Server validates refresh token â†’ issues NEW access token + NEW refresh token
// 4. OLD refresh token is invalidated (rotation)
// 5. If old refresh token is used again â†’ token theft detected â†’ revoke all

public class TokenService
{
    public async Task<TokenResponse> RefreshAsync(string refreshToken)
    {
        var storedToken = await _db.RefreshTokens
            .FirstOrDefaultAsync(t => t.Token == refreshToken);

        if (storedToken == null)
            throw new SecurityException("Invalid refresh token");

        if (storedToken.IsRevoked)
        {
            // Token reuse detected â€” revoke entire family
            await RevokeTokenFamilyAsync(storedToken.FamilyId);
            throw new SecurityException("Refresh token reuse detected");
        }

        if (storedToken.ExpiresAt < DateTime.UtcNow)
            throw new SecurityException("Refresh token expired");

        // Rotate: invalidate old, issue new
        storedToken.IsRevoked = true;
        storedToken.ReplacedByToken = Guid.NewGuid().ToString();

        var newRefreshToken = new RefreshToken
        {
            Token = storedToken.ReplacedByToken,
            UserId = storedToken.UserId,
            FamilyId = storedToken.FamilyId,
            ExpiresAt = DateTime.UtcNow.AddDays(7)
        };

        _db.RefreshTokens.Add(newRefreshToken);
        await _db.SaveChangesAsync();

        return new TokenResponse
        {
            AccessToken = GenerateAccessToken(storedToken.UserId),
            RefreshToken = newRefreshToken.Token
        };
    }
}
```

---

## Q101. How do you implement logout when JWTs are stateless?

**Answer:** JWTs are stateless â€” the server can't "cancel" them once issued. Options:

1. **Token blacklist** â€” Store revoked JWTs in Redis until expiry
```csharp
public async Task LogoutAsync(string token)
{
    var jti = GetJtiFromToken(token); // JWT ID claim
    var expiry = GetExpiryFromToken(token);
    var ttl = expiry - DateTime.UtcNow;
    
    // Store revoked token ID until it expires naturally
    await _redis.StringSetAsync($"revoked:{jti}", "1", ttl);
}

// In JWT validation middleware
public async Task<bool> IsTokenRevokedAsync(string jti)
    => await _redis.KeyExistsAsync($"revoked:{jti}");
```

2. **Short access token lifetime** (15 min) + refresh token rotation â€” Logout invalidates the refresh token; access token expires naturally.

3. **Token versioning** â€” Store a `tokenVersion` per user. On logout, increment version. JWT contains version at issue time; validate against current version.

---

## Q102. How do you revoke tokens or respond to a compromised signing key?

**Answer:**

**Token revocation:**
- Blacklist token JTI in Redis (see Q101)
- Increment user's `SecurityStamp` â€” requires re-authentication

**Compromised signing key:**
```csharp
// 1. Rotate key IMMEDIATELY â€” all existing tokens become invalid
// 2. Issue new key in Azure Key Vault / AWS KMS
// 3. If using RS256 (asymmetric), rotate key pair
// 4. Notify users to re-authenticate
// 5. Audit logs to see what the key was used for

// Support multiple keys during rotation
options.TokenValidationParameters = new TokenValidationParameters
{
    IssuerSigningKeys = new[]
    {
        new SymmetricSecurityKey(Encoding.UTF8.GetBytes(newKey)),
        new SymmetricSecurityKey(Encoding.UTF8.GetBytes(oldKey)) // Still valid for grace period
    }
};
```

---

## Q103. Where should API secrets, connection strings, and signing keys be stored?

**Answer:**

| Environment | Storage |
|-------------|---------|
| Development | User Secrets (`dotnet user-secrets set`) |
| CI/CD | Pipeline secrets (GitHub Actions, Azure DevOps) |
| Staging/Prod | Azure Key Vault, AWS Secrets Manager, HashiCorp Vault |
| Containers | Kubernetes Secrets (encrypted at rest) |

```csharp
// Development: User Secrets
// dotnet user-secrets set "Jwt:SecretKey" "my-dev-secret"

// Production: Azure Key Vault
builder.Configuration.AddAzureKeyVault(
    new Uri("https://myvault.vault.azure.net/"),
    new DefaultAzureCredential());

// Never in: appsettings.json, source code, environment variables in plain text
```

---

## Q104. Encryption at rest vs encryption in transit

| Aspect | At Rest | In Transit |
|--------|---------|------------|
| What | Stored data (database, files, backups) | Data moving between client and server |
| How | AES-256 database encryption, disk encryption | TLS/HTTPS (TLS 1.2 or 1.3) |
| Who manages | Database/cloud provider + app layer | Certificate (Let's Encrypt, Azure cert) |
| Example | SQL Server TDE, Azure Disk Encryption | HTTPS, certificate pinning |

---

## Q105. Symmetric encryption, asymmetric encryption, hashing, and digital signatures

| Concept | Keys | Reversible | Use Case |
|---------|------|-----------|---------|
| Symmetric (AES) | Same key for encrypt/decrypt | âœ… Yes | Database encryption, file encryption |
| Asymmetric (RSA) | Public key encrypts, private key decrypts | âœ… Yes | HTTPS, JWT RS256 |
| Hashing (SHA-256) | No key | âŒ No | Data integrity, file checksums |
| Password Hashing (bcrypt) | Salt + work factor | âŒ No | Storing passwords |
| Digital Signature | Private key signs, public key verifies | N/A | JWT signatures, code signing |

---

## Q106. Why hash passwords instead of encrypting them?

**Answer:**

If you **encrypt** passwords and the encryption key is stolen, ALL passwords are exposed at once.

If you **hash** with bcrypt/Argon2:
- Hashing is one-way â€” can't reverse
- Each password has a unique salt â€” prevents rainbow table attacks
- Work factor is tunable â€” makes brute force slow

```csharp
// âŒ NEVER store encrypted passwords
var encrypted = AES.Encrypt(password, key); // Key stolen â†’ all passwords exposed

// âœ… ALWAYS hash with bcrypt or Argon2
var hash = BCrypt.Net.BCrypt.HashPassword(password, workFactor: 12);
// Verify: BCrypt.Net.BCrypt.Verify(plainPassword, storedHash)

// ASP.NET Core Identity uses PBKDF2 by default
// Consider upgrading to BCrypt or Argon2 via IPasswordHasher<T>
```

---

## Q107. What are CORS and preflight requests?

**Definition:** CORS (Cross-Origin Resource Sharing) is a browser security mechanism that restricts cross-origin HTTP requests. A preflight is an `OPTIONS` request the browser sends first to check if the actual request is allowed.

**Answer:**

```csharp
// Configure CORS in ASP.NET Core
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowFrontend", policy =>
    {
        policy.WithOrigins("https://hrms.mycompany.com")
              .WithMethods("GET", "POST", "PUT", "DELETE", "PATCH")
              .WithHeaders("Content-Type", "Authorization", "X-Correlation-ID")
              .AllowCredentials();
    });
});

app.UseCors("AllowFrontend"); // Must be before UseAuthentication
```

**Preflight flow:**
```
Browser â†’ OPTIONS /api/employees (preflight)
        â† 204 + Access-Control-Allow-Origin: https://hrms.mycompany.com
Browser â†’ POST /api/employees (actual request)
        â† 201 Created
```

---

## Q108. Why API works in Postman but fails in browser due to CORS?

**Answer:** Postman is NOT a browser â€” it doesn't enforce CORS. Browsers enforce CORS; Postman doesn't.

**Common causes:**
1. `Access-Control-Allow-Origin` header missing from response
2. Origin not in the allowed list
3. `AllowCredentials()` without explicit origin (can't use `*` with credentials)
4. CORS middleware placed after `UseAuthentication` â€” 401 is returned before CORS headers are added
5. Missing preflight response headers

**Debug checklist:**
```csharp
// Check browser DevTools â†’ Network tab â†’ OPTIONS request
// Look for: Access-Control-Allow-Origin in response headers

// Common fix: Make sure CORS is BEFORE auth middleware
app.UseCors("AllowFrontend");  // â† FIRST
app.UseAuthentication();
app.UseAuthorization();
```

---

## Q109. SQL injection, broken access control, mass assignment, over-posting

**SQL Injection:**
```csharp
// âŒ Vulnerable
var sql = $"SELECT * FROM Employees WHERE Name = '{name}'";

// âœ… Safe â€” parameterized queries
var employees = await _context.Employees
    .Where(e => e.Name == name).ToListAsync(); // EF Core uses parameters

// âœ… Dapper â€” always use parameters
var emp = await connection.QueryAsync<Employee>(
    "SELECT * FROM Employees WHERE Name = @Name", new { Name = name });
```

**Broken Access Control:**
```csharp
// âŒ No ownership check
[HttpGet("{id}")]
public async Task<IActionResult> Get(int id) => Ok(await _repo.GetByIdAsync(id));

// âœ… Check ownership
[HttpGet("{id}")]
public async Task<IActionResult> Get(int id)
{
    var userDeptId = int.Parse(User.FindFirst("DepartmentId")!.Value);
    var employee = await _repo.GetByIdAsync(id);
    if (employee?.DepartmentId != userDeptId) return Forbid();
    return Ok(employee);
}
```

**Mass Assignment / Over-posting:**
```csharp
// âŒ Binds everything including IsAdmin, Salary
[HttpPost] public IActionResult Create([FromBody] Employee employee) { }

// âœ… Use DTOs â€” only bind what you allow
public class CreateEmployeeDto
{
    public string Name { get; set; }
    public string Email { get; set; }
    // No IsAdmin, no Salary â€” can't be set by client
}
```

---

## Q110. Validate uploaded files and prevent malicious uploads

```csharp
[HttpPost("upload")]
public async Task<IActionResult> Upload(IFormFile file)
{
    // 1. Size limit
    if (file.Length > 10 * 1024 * 1024) // 10MB
        return BadRequest("File too large");

    // 2. Extension whitelist
    var allowedExtensions = new[] { ".xlsx", ".csv", ".pdf" };
    var ext = Path.GetExtension(file.FileName).ToLowerInvariant();
    if (!allowedExtensions.Contains(ext))
        return BadRequest("File type not allowed");

    // 3. MIME type validation
    var allowedMimes = new[] { "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", "text/csv" };
    if (!allowedMimes.Contains(file.ContentType))
        return BadRequest("Invalid content type");

    // 4. Magic bytes validation (don't trust extension alone)
    using var stream = file.OpenReadStream();
    var header = new byte[4];
    await stream.ReadAsync(header, 0, 4);
    if (!IsValidExcelHeader(header)) return BadRequest("Invalid file content");

    // 5. Save with generated filename â€” NEVER use user-provided filename
    var safeFilename = $"{Guid.NewGuid()}{ext}";
    var savePath = Path.Combine(_env.ContentRootPath, "uploads", safeFilename);
    // 6. Save outside wwwroot so it's not web-accessible
    await using var fs = File.Create(savePath);
    stream.Position = 0;
    await stream.CopyToAsync(fs);

    return Ok(new { filename = safeFilename });
}
```

---

## Q111. Implement rate limiting and return 429

**Answer (.NET 7+ built-in rate limiting):**

```csharp
builder.Services.AddRateLimiter(options =>
{
    // Fixed window â€” 100 requests per minute per IP
    options.AddFixedWindowLimiter("fixed", opt =>
    {
        opt.Window = TimeSpan.FromMinutes(1);
        opt.PermitLimit = 100;
        opt.QueueLimit = 0;
    });

    // Per-user sliding window
    options.AddSlidingWindowLimiter("per-user", opt =>
    {
        opt.Window = TimeSpan.FromMinutes(1);
        opt.SegmentsPerWindow = 4;
        opt.PermitLimit = 60;
    });

    options.OnRejected = async (context, token) =>
    {
        context.HttpContext.Response.StatusCode = 429;
        await context.HttpContext.Response.WriteAsJsonAsync(new ProblemDetails
        {
            Status = 429,
            Title = "Too Many Requests",
            Detail = "Rate limit exceeded. Try again later."
        }, token);
    };
});

app.UseRateLimiter();

// Apply to endpoint
app.MapGet("/api/employees", GetEmployees).RequireRateLimiting("fixed");
```

---

## Q112. Prevent sensitive data from leaking through logs, error responses, and URLs

**Answer:**

```csharp
// 1. Never log sensitive data
logger.LogInformation("User {Email} logged in", email); // âŒ PII in logs
logger.LogInformation("User {UserId} logged in", userId); // âœ… Use IDs only

// 2. Sanitize exception responses in production
if (app.Environment.IsDevelopment())
    app.UseDeveloperExceptionPage(); // Detailed errors OK in dev
else
    app.UseExceptionHandler("/error"); // Generic message in prod

// 3. Never put sensitive data in URLs (appears in logs, browser history)
// âŒ GET /api/employees?ssn=123-45-6789
// âœ… POST /api/employees/search { "ssn": "123-45-6789" }

// 4. Redact in structured logging
Log.Logger = new LoggerConfiguration()
    .Destructure.ByTransforming<CreateEmployeeDto>(dto => new
    {
        dto.Name,
        Email = "***REDACTED***", // Redact in Serilog
        dto.DepartmentId
    })
    .CreateLogger();
```

---

## Q113. HTTPS redirection, HSTS, secure cookies, and anti-forgery

```csharp
// HTTPS Redirection â€” redirects HTTP to HTTPS
app.UseHttpsRedirection();

// HSTS â€” browser always uses HTTPS for this domain
app.UseHsts(); // Sends: Strict-Transport-Security: max-age=31536000

// Secure cookies
builder.Services.ConfigureApplicationCookie(options =>
{
    options.Cookie.HttpOnly = true;   // Not accessible from JS
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always; // HTTPS only
    options.Cookie.SameSite = SameSiteMode.Strict;           // CSRF protection
});

// Anti-forgery (for cookie-based MVC apps, not needed for pure JWT APIs)
builder.Services.AddAntiforgery(options =>
{
    options.HeaderName = "X-XSRF-TOKEN";
});
```

---

## Q114. Protecting a multi-tenant API

**Answer:**

```csharp
// 1. Tenant isolation via claims
public class TenantMiddleware
{
    public async Task InvokeAsync(HttpContext context)
    {
        var tenantId = context.User.FindFirst("TenantId")?.Value;
        if (string.IsNullOrEmpty(tenantId))
        {
            context.Response.StatusCode = 401;
            return;
        }
        context.Items["TenantId"] = tenantId;
        await _next(context);
    }
}

// 2. Query filter in EF Core â€” automatically filters all queries by tenant
public class HrDbContext : DbContext
{
    private readonly string _tenantId;

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Employee>()
            .HasQueryFilter(e => e.TenantId == _tenantId); // Global filter
    }
}

// 3. Cache keys include tenant ID
var cacheKey = $"employees:{tenantId}:{employeeId}";

// 4. Separate database per tenant (strongest isolation)
// ConnectionString: Server=db;Database=Tenant_{tenantId};
```


---



# Section G: Caching and State Management (Q115â€“130)

---

## Q115. What is caching, and why is it useful in a Web API?

**Definition:** Caching stores the result of expensive operations (DB queries, API calls, computations) in fast storage so future requests get results instantly without repeating the work.

**Real-World Example:** In our HRMS, the "Get all departments" endpoint was called 50,000 times/day. The department list changes once a month. Without caching: 50,000 DB queries/day. With caching: 1 DB query/day + 49,999 cache hits.

**Answer â€” Why caching matters:**
- **Reduce DB load** â€” Fewer queries under peak traffic
- **Lower latency** â€” Memory access (nanoseconds) vs DB query (milliseconds)
- **Better scalability** â€” Same DB can serve 10x more API traffic
- **Cost reduction** â€” Fewer DB connections, lower cloud database costs

---

## Q116. In-memory vs distributed vs response vs output caching

| Type | Storage | Scope | When to Use |
|------|---------|-------|-------------|
| **In-Memory** (`IMemoryCache`) | App process memory | Single instance | Single-server apps, local cache |
| **Distributed** (`IDistributedCache`) | Redis/SQL Server | All instances share | Multi-instance, microservices |
| **Response Caching** | Client + proxy headers | HTTP-level | Public read-only endpoints |
| **Output Caching** | Server-side | Server stores response | Server-controlled caching (.NET 7+) |

```csharp
// In-Memory
builder.Services.AddMemoryCache();

// Distributed (Redis)
builder.Services.AddStackExchangeRedisCache(options =>
    options.Configuration = "redis-server:6379");

// Response Caching
builder.Services.AddResponseCaching();
app.UseResponseCaching();

// Output Caching (.NET 7+)
builder.Services.AddOutputCache();
app.UseOutputCache();
```

---

## Q117. How do you implement IMemoryCache?

```csharp
public class EmployeeService
{
    private readonly IMemoryCache _cache;
    private readonly IEmployeeRepository _repo;

    public async Task<Employee?> GetByIdAsync(int id)
    {
        var cacheKey = $"employee:{id}";

        // Try cache first
        if (_cache.TryGetValue(cacheKey, out Employee? cached))
            return cached;

        // Cache miss â€” fetch from DB
        var employee = await _repo.GetByIdAsync(id);

        if (employee != null)
        {
            _cache.Set(cacheKey, employee, new MemoryCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30),
                SlidingExpiration = TimeSpan.FromMinutes(10),
                Size = 1  // Required when setting cache size limit
            });
        }

        return employee;
    }

    public async Task UpdateAsync(int id, UpdateEmployeeDto dto)
    {
        await _repo.UpdateAsync(id, dto);
        _cache.Remove($"employee:{id}"); // Invalidate on update
    }
}

// Configure size limit to prevent unbounded growth
builder.Services.AddMemoryCache(options =>
{
    options.SizeLimit = 1024; // Max 1024 items
});
```

---

## Q118. Distributed caching with IDistributedCache and Redis

```csharp
// Registration
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    options.InstanceName = "hrms:"; // Key prefix
});

public class EmployeeService
{
    private readonly IDistributedCache _cache;

    public async Task<Employee?> GetByIdAsync(int id, CancellationToken ct = default)
    {
        var cacheKey = $"employee:{id}";

        // Get from Redis
        var cached = await _cache.GetStringAsync(cacheKey, ct);
        if (cached != null)
            return JsonSerializer.Deserialize<Employee>(cached);

        // Cache miss
        var employee = await _repo.GetByIdAsync(id, ct);
        if (employee != null)
        {
            var json = JsonSerializer.Serialize(employee);
            await _cache.SetStringAsync(cacheKey, json, new DistributedCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30),
                SlidingExpiration = TimeSpan.FromMinutes(10)
            }, ct);
        }

        return employee;
    }
}
```

---

## Q119. Difference between response caching and output caching

| Feature | Response Caching | Output Caching (.NET 7+) |
|---------|-----------------|--------------------------|
| Control | Via HTTP headers (`Cache-Control`) | Server-side policy |
| Storage | Client + CDN/proxy | Server memory / Redis |
| Cache bypassing | Client can bypass | Server always controls |
| Authenticated requests | âŒ Not cached (Authorization header) | âœ… Can cache with custom keys |
| Tag-based invalidation | âŒ No | âœ… Yes |

```csharp
// Response Caching â€” depends on HTTP headers
[ResponseCache(Duration = 300, VaryByQueryKeys = new[] { "department" })]
[HttpGet]
public IActionResult GetDepartments() { }

// Output Caching â€” server controls everything
app.MapGet("/api/departments", GetDepartments)
    .CacheOutput(policy => policy.Expire(TimeSpan.FromMinutes(5))
                                  .SetVaryByQuery("department")
                                  .Tag("departments")); // For invalidation

// Invalidate by tag
await outputCacheStore.EvictByTagAsync("departments", default);
```

---

## Q120. Absolute expiration, sliding expiration, and expiration tokens

```csharp
_cache.Set(key, value, new MemoryCacheEntryOptions
{
    // Absolute: expires at a fixed time regardless of access
    AbsoluteExpirationRelativeToNow = TimeSpan.FromHours(1),
    // OR: AbsoluteExpiration = DateTimeOffset.UtcNow.AddHours(1),

    // Sliding: expires after X time of inactivity (extends on each access)
    SlidingExpiration = TimeSpan.FromMinutes(20),
    // If accessed every 15 minutes, stays alive indefinitely
    // Sliding + Absolute = expires at Absolute OR after Sliding of inactivity

    // Expiration Token: expire when external signal fires
    ExpirationTokens = { new CancellationChangeToken(departmentChangedCts.Token) }
});

// Trigger expiration when department changes
_cache.Remove("departments"); // Or: departmentChangedCts.Cancel();
```

**Rule of thumb:** Always use both `AbsoluteExpiration` + `SlidingExpiration`. Sliding alone can cause entries to live forever if frequently accessed.

---

## Q121. Cache invalidation â€” why is it difficult?

**Phil Karlton:** *"There are only two hard things in computer science: cache invalidation and naming things."*

**Answer â€” Why it's hard:**
1. **Multiple cache layers** â€” L1 (in-memory), L2 (Redis), CDN, browser â€” all can have stale copies
2. **Race conditions** â€” Update DB and invalidate cache are two separate operations; they can fail independently
3. **Distributed systems** â€” 5 API instances, each with their own cache, may have different versions of data
4. **Cascading dependencies** â€” Updating an employee invalidates employee cache, department employee-count cache, manager's team cache...
5. **Event ordering** â€” Cache invalidated before DB write commits â†’ cache miss returns old data from DB

---

## Q122. Avoid stale data after a database update

**Answer:**

```csharp
// Pattern 1: Invalidate on write (cache-aside)
public async Task UpdateEmployeeAsync(int id, UpdateEmployeeDto dto)
{
    await _repo.UpdateAsync(id, dto);     // 1. Update DB
    await _cache.RemoveAsync($"employee:{id}"); // 2. Remove cache
}

// Pattern 2: Write-through â€” update cache AND DB together
public async Task UpdateEmployeeAsync(int id, UpdateEmployeeDto dto)
{
    var employee = await _repo.UpdateAsync(id, dto);
    await _cache.SetAsync($"employee:{id}", Serialize(employee), DefaultOptions);
}

// Pattern 3: Short TTL â€” accept small staleness
_cache.Set(key, value, TimeSpan.FromSeconds(30)); // Stale for max 30 seconds

// Pattern 4: Cache tags (Output Cache) â€” invalidate related entries
await _outputCacheStore.EvictByTagAsync("department:5", ct); // Remove all dept 5 cache
```

---

## Q123. Cache stampede â€” what it is and how to prevent it

**Definition:** When a popular cache entry expires, hundreds of requests simultaneously hit the DB before the cache is rebuilt, overwhelming it.

**Answer â€” Prevention:**

```csharp
// Solution 1: SemaphoreSlim â€” only one request populates cache
private readonly SemaphoreSlim _lock = new(1, 1);

public async Task<Employee?> GetByIdAsync(int id)
{
    var cacheKey = $"employee:{id}";
    if (_cache.TryGetValue(cacheKey, out Employee? emp)) return emp;

    await _lock.WaitAsync();
    try
    {
        // Double-check after acquiring lock
        if (_cache.TryGetValue(cacheKey, out emp)) return emp;

        emp = await _repo.GetByIdAsync(id);
        _cache.Set(cacheKey, emp, TimeSpan.FromMinutes(30));
        return emp;
    }
    finally { _lock.Release(); }
}

// Solution 2: Probabilistic early expiration â€” randomly refresh before expiry
// (Facebook's approach: refresh with probability proportional to time-to-expire)

// Solution 3: Background refresh â€” async refresh before expiry
// Solution 4: Stale-while-revalidate â€” serve stale data while refreshing in background
```

---

## Q124. Cache-aside vs write-through caching

| Pattern | How It Works | Pros | Cons |
|---------|-------------|------|------|
| **Cache-Aside** | App checks cache; on miss, loads DB and populates cache | Simple, cache only what's needed | Stale window, stampede risk |
| **Write-Through** | Every write goes to cache AND DB | Always fresh | Cache may hold rarely-read data |
| **Write-Behind** | Write to cache immediately, async write to DB | Ultra-fast writes | Risk of data loss if cache fails |
| **Read-Through** | Cache fetches from DB on miss (cache is the data source) | Transparent to app | Complex to implement |

**Real-World:** We use cache-aside for reads and invalidate on writes. Write-through for high-traffic employee lookup after onboarding.

---

## Q125. What should and should not be cached in an authenticated API?

**âœ… Safe to cache:**
- Reference data (departments, job titles, countries) â€” public, rarely changes
- Employee profiles â€” scoped to tenant + user or department
- Aggregated stats â€” with proper per-tenant keys

**âŒ Do NOT cache:**
- Personal salary/PII per user without proper key isolation
- Authorization decisions (stale policies can bypass security)
- One-time tokens, OTPs
- Responses that include data from user's active session

```csharp
// Safe: Include user-specific scope in cache key
var cacheKey = $"employee:{userId}:{employeeId}"; // User-scoped key
// Or: $"employee:dept:{userDeptId}:{employeeId}"
```

---

## Q126. Cache keys, tenant IDs, and user permissions in data isolation

**Answer:**

```csharp
// âŒ Dangerous â€” no isolation
_cache.Set("employees", employees);  // All users see same data!

// âœ… Include tenant and permissions in key
string GetCacheKey(HttpContext ctx, int employeeId)
{
    var tenantId = ctx.User.FindFirst("TenantId")?.Value;
    var deptId = ctx.User.FindFirst("DepartmentId")?.Value;
    var role = ctx.User.FindFirst(ClaimTypes.Role)?.Value;

    // Admin sees all, dept-scoped sees only their dept
    return role == "Admin"
        ? $"employee:t{tenantId}:{employeeId}"
        : $"employee:t{tenantId}:d{deptId}:{employeeId}";
}
```

---

## Q127. Cache consistency across multiple API instances

**Answer:**

- **Don't use IMemoryCache** across multiple instances â€” each instance has its own cache
- **Use IDistributedCache (Redis)** â€” shared store for all instances
- **Cache invalidation via Redis pub/sub** â€” one instance publishes an invalidation event; others listen and clear local caches

```csharp
// Redis pub/sub for cross-instance invalidation
public class CacheInvalidationService
{
    private readonly ISubscriber _subscriber;
    private readonly IMemoryCache _localCache;

    public CacheInvalidationService(IConnectionMultiplexer redis, IMemoryCache localCache)
    {
        _subscriber = redis.GetSubscriber();
        _localCache = localCache;

        _subscriber.Subscribe("cache:invalidate", (channel, key) =>
        {
            _localCache.Remove(key.ToString()); // Remove from this instance's local cache
        });
    }

    public async Task InvalidateAsync(string key)
    {
        await _subscriber.PublishAsync("cache:invalidate", key); // All instances clear
    }
}
```

---

## Q128. Session management and why stateless APIs are preferred

**Answer:**

**Server-side sessions** store state on the server (in-memory or Redis) and give the client a session ID cookie.

**Problems with server-side sessions:**
- Sticky sessions needed for in-memory (defeats load balancing)
- Redis sessions add network hop per request
- Session store becomes a bottleneck and single point of failure
- Harder to scale horizontally

**Why stateless (JWT) is preferred for APIs:**
- No server storage â€” scales horizontally without coordination
- Works across multiple instances without sticky sessions
- Self-contained â€” verifiable without DB lookup
- Better for microservices

---

## Q129. Server-side session vs JWT-based authentication

| Aspect | Server-Side Session | JWT |
|--------|---------------------|-----|
| Storage | Server (memory/Redis) | Client (token) |
| State | Stateful | Stateless |
| Revocation | Instant (delete session) | Difficult (blacklist or short TTL) |
| Scalability | Requires shared session store | Scales horizontally easily |
| Size | Session ID only (small cookie) | Token grows with claims |
| Logout | Delete server-side session | Blacklist or wait for expiry |

---

## Q130. Caching in Web API vs MVC vs React frontend

**Answer:**

| Layer | Caching Strategy |
|-------|-----------------|
| **API (server)** | IMemoryCache/Redis for DB results, Output Cache for responses |
| **MVC (server)** | Response caching, Output cache, `[ResponseCache]` attribute |
| **React (client)** | Browser cache (HTTP headers), React Query / SWR in-memory cache |

```csharp
// API â€” cache DB results
var employee = await _cache.GetOrCreateAsync($"emp:{id}", entry =>
{
    entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30);
    return _repo.GetByIdAsync(id);
});

// API â€” cache response with Output Cache
app.MapGet("/api/departments", GetDepartments)
    .CacheOutput(p => p.Expire(TimeSpan.FromHours(1)).Tag("departments"));
```

```typescript
// React â€” React Query handles client-side caching
const { data: employee } = useQuery({
    queryKey: ['employee', id],
    queryFn: () => fetch(`/api/employees/${id}`).then(r => r.json()),
    staleTime: 5 * 60 * 1000, // Fresh for 5 minutes
});
```


---



# Section H: API Performance and Scalability (Q131â€“150)

---

## Q131. How would you investigate a slow ASP.NET Core API?

**Answer â€” Systematic approach:**

```
1. Check metrics: Response time, error rate, CPU, memory, active connections
2. Reproduce: Is it all endpoints or specific ones? All times or peak only?
3. Profile: Application Insights / OpenTelemetry traces â€” which span is slow?
4. Check DB: Slow query log, missing indexes, N+1 queries
5. Check downstream: Are external API calls slow?
6. Check thread pool: Is thread pool exhausted? (dotnet-counters watch)
7. Check memory: Is GC pressure high? Memory leak?
```

**Tools:**
```bash
# Watch thread pool, requests, GC in real-time
dotnet-counters monitor -n MyApi --counters System.Runtime,Microsoft.AspNetCore.Hosting

# Capture performance trace
dotnet-trace collect -n MyApi --profile cpu-sampling

# Memory dump analysis
dotnet-dump collect -p <pid>
```

**Real-World Example:** Our API slowed from 200ms to 5s. Traces showed 95% of time in DB queries. `dotnet ef dbcontext list` showed N+1 queries â€” an EF Core navigation property loaded employee departments one-by-one instead of with `Include()`.

---

## Q132. Latency, throughput, concurrency, and requests per second

| Metric | Definition | Measures |
|--------|-----------|---------|
| **Latency** | Time to process one request | User experience (P50, P95, P99) |
| **Throughput** | Requests processed per unit time | System capacity |
| **Concurrency** | Simultaneous requests in flight | Resource usage |
| **RPS** | Requests per second (max sustainable) | Scalability limit |

**Relationship:**
- `RPS = Concurrency / Average Latency` (Little's Law)
- 100 concurrent requests Ã— 100ms avg = 1,000 RPS
- To improve RPS: reduce latency OR handle more concurrency

---

## Q133. Why should I/O-bound operations use async/await?

**Answer:**

```csharp
// âŒ Synchronous â€” thread is BLOCKED waiting for DB
public Employee GetEmployee(int id)
{
    return _db.Employees.Find(id); // Thread sits idle during I/O
}

// âœ… Asynchronous â€” thread is RELEASED back to thread pool during I/O
public async Task<Employee?> GetEmployeeAsync(int id)
{
    return await _db.Employees.FindAsync(id); // Thread free to serve other requests
}
```

**Why it matters for scalability:**
- Thread pool has ~1 thread per CPU core available
- Sync I/O: 1 request ties up 1 thread for entire 200ms DB query duration
- Async I/O: Thread released during DB wait â†’ can serve 50+ other requests
- At 1,000 RPS: sync needs 200 threads, async needs ~5 threads

---

## Q134. Task.WhenAll() vs sequential await calls

```csharp
// Sequential â€” total time = t1 + t2 + t3 = 3 seconds
var employee = await _employeeService.GetAsync(id);     // 1 sec
var department = await _deptService.GetAsync(deptId);   // 1 sec
var manager = await _managerService.GetAsync(managerId); // 1 sec
// Total: 3 seconds

// Parallel with WhenAll â€” total time = max(t1, t2, t3) = 1 second
var (employee, department, manager) = await (
    _employeeService.GetAsync(id),
    _deptService.GetAsync(deptId),
    _managerService.GetAsync(managerId)
).WhenAll(); // Custom extension, or:

var tasks = new[]
{
    _employeeService.GetAsync(id),
    _deptService.GetAsync(deptId),
    _managerService.GetAsync(managerId)
};
var results = await Task.WhenAll(tasks);
// Total: 1 second (all run concurrently)
```

**When NOT to use WhenAll:**
- Dependent operations (B needs result of A)
- DB transactions (concurrent queries on same DbContext = exception)
- When partial failure should cancel all

---

## Q135. Why avoid .Result and .Wait() in async code?

**Answer:** `.Result` and `.Wait()` block the calling thread synchronously while waiting for the async task. This can cause **deadlocks** in ASP.NET and causes thread pool starvation.

```csharp
// âŒ Sync-over-async â€” can deadlock in ASP.NET contexts
public Employee GetEmployee(int id)
{
    return GetEmployeeAsync(id).Result; // BLOCKS thread!
}

// âŒ Worse â€” deadlock in old ASP.NET with SynchronizationContext
// Task awaits, tries to resume on original context thread
// But that thread is blocked by .Result â†’ deadlock

// âœ… Correct â€” async all the way
public async Task<Employee?> GetEmployeeAsync(int id)
{
    return await _repo.GetByIdAsync(id);
}
```

**Key rule:** Async is viral â€” once you go async at the bottom, you must go async all the way up.

---

## Q136. Thread-pool starvation and sync-over-async

**Answer:**

Thread-pool starvation = all thread-pool threads are blocked (via `.Result`/`.Wait()`), and new requests can't be served because no threads are available.

```
Thread pool (8 threads available):
Request 1 â†’ thread 1 â†’ .Result â†’ blocks waiting for async
Request 2 â†’ thread 2 â†’ .Result â†’ blocks waiting for async
...
Request 8 â†’ thread 8 â†’ .Result â†’ blocks waiting for async
Request 9 â†’ NO THREAD AVAILABLE â†’ queued â†’ eventually times out

The async completions need thread-pool threads to resume...
but all threads are blocked waiting for those same completions â†’ DEADLOCK
```

**Detection:**
```bash
dotnet-counters monitor System.Runtime
# Watch: threadpool-queue-length, threadpool-thread-count
# If thread count is at max and queue is growing = starvation
```

**Fix:** Remove all `.Result`, `.Wait()`, `.GetAwaiter().GetResult()` from request paths.

---

## Q137. Connection pooling and database performance

**Definition:** Connection pooling maintains a pool of open DB connections. Instead of opening/closing connections per request (expensive), requests borrow and return connections from the pool.

```csharp
// SQL Server default pool: 100 connections
// Connection string pool settings:
"Server=db;Database=hrms;Min Pool Size=5;Max Pool Size=200;Connection Timeout=30"

// EF Core â€” uses connection pooling automatically
builder.Services.AddDbContextPool<HrDbContext>(options =>
    options.UseSqlServer(connectionString),
    poolSize: 128); // DbContext pooling (different from connection pooling)

// Best practices:
// 1. Open connections as late as possible
// 2. Close/dispose as soon as possible (using statements)
// 3. Don't hold connections during I/O operations outside the DB
// 4. Monitor pool exhaustion: "Timeout expired. The timeout period elapsed prior to obtaining a connection from the pool."
```

---

## Q138. HttpClient configuration and IHttpClientFactory

**Answer:**

```csharp
// âŒ Incorrect â€” socket exhaustion
public class EmployeeService
{
    public async Task CallExternalApiAsync()
    {
        using var client = new HttpClient(); // New socket each time!
        // Even after disposal, socket is in TIME_WAIT for ~4 minutes
        // Under load: thousands of sockets, eventual port exhaustion
    }
}

// âŒ Singleton HttpClient â€” doesn't respect DNS changes
private static readonly HttpClient _client = new(); // DNS refresh never happens

// âœ… IHttpClientFactory â€” manages socket lifecycle, DNS refresh
builder.Services.AddHttpClient<IExternalApiClient, ExternalApiClient>(client =>
{
    client.BaseAddress = new Uri("https://api.external.com");
    client.Timeout = TimeSpan.FromSeconds(30);
    client.DefaultRequestHeaders.Add("Accept", "application/json");
})
.AddTransientHttpErrorPolicy(p => p.WaitAndRetryAsync(3, _ => TimeSpan.FromSeconds(2)))
.AddCircuitBreakerPolicy(...);

// Typed client
public class ExternalApiClient
{
    private readonly HttpClient _client;
    public ExternalApiClient(HttpClient client) => _client = client;

    public async Task<Employee?> GetEmployeeAsync(int id, CancellationToken ct)
        => await _client.GetFromJsonAsync<Employee>($"/employees/{id}", ct);
}
```

---

## Q139. DNS refresh issues and socket exhaustion in outbound HTTP

**Answer:**

**Socket exhaustion:** Creating `new HttpClient()` per request creates a new TCP socket. Even after `Dispose()`, the socket stays in `TIME_WAIT` state for 2-4 minutes. Under load, you run out of available ports.

**DNS refresh:** A single long-lived `HttpClient` caches the DNS IP forever. If the upstream service changes IP (failover, scaling), the client keeps connecting to the old IP.

**IHttpClientFactory solves both:**
- Maintains a pool of `HttpMessageHandler` instances (sockets)
- Handlers are recycled every 2 minutes (configurable) â†’ fresh DNS lookups
- Handlers are reused across short-lived `HttpClient` instances â†’ no socket exhaustion

```csharp
builder.Services.AddHttpClient("external")
    .SetHandlerLifetime(TimeSpan.FromMinutes(5)); // DNS refresh every 5 min
```

---

## Q140. Pagination, sorting, filtering, and projection efficiently

```csharp
[HttpGet]
public async Task<ActionResult<PagedResult<EmployeeDto>>> GetEmployees(
    [FromQuery] string? search,
    [FromQuery] string? department,
    [FromQuery] string sortBy = "name",
    [FromQuery] string sortDir = "asc",
    [FromQuery] int page = 1,
    [FromQuery] int pageSize = 20)
{
    // Validate
    pageSize = Math.Clamp(pageSize, 1, 100);

    var query = _context.Employees.AsNoTracking(); // Read-only

    // Filter (WHERE clause)
    if (!string.IsNullOrEmpty(search))
        query = query.Where(e => e.Name.Contains(search) || e.Email.Contains(search));
    if (!string.IsNullOrEmpty(department))
        query = query.Where(e => e.Department.Name == department);

    // Sort (ORDER BY)
    query = (sortBy.ToLower(), sortDir.ToLower()) switch
    {
        ("name", "asc") => query.OrderBy(e => e.Name),
        ("name", "desc") => query.OrderByDescending(e => e.Name),
        ("salary", "asc") => query.OrderBy(e => e.Salary),
        _ => query.OrderBy(e => e.Name)
    };

    // Total count (before pagination)
    var totalCount = await query.CountAsync();

    // Projection + Pagination (SELECT + LIMIT + OFFSET)
    var items = await query
        .Skip((page - 1) * pageSize)
        .Take(pageSize)
        .Select(e => new EmployeeDto // Project only needed columns
        {
            Id = e.Id,
            Name = e.Name,
            Department = e.Department.Name
        })
        .ToListAsync();

    return Ok(new PagedResult<EmployeeDto>(items, totalCount, page, pageSize));
}
```

---

## Q141. Offset pagination vs cursor/keyset pagination

| Feature | Offset (`SKIP/TAKE`) | Cursor (Keyset) |
|---------|---------------------|-----------------|
| Pattern | `?page=5&pageSize=20` | `?cursor=lastId` |
| Performance | âŒ Slow on large pages (SKIP 10000 scans 10000 rows) | âœ… Fast (uses index) |
| Stable pages | âŒ Items shift if new data added | âœ… Stable cursor |
| Jump to page | âœ… Yes | âŒ No |
| Use when | Small datasets, UI page numbers | Large datasets, infinite scroll |

```csharp
// Cursor/keyset pagination
[HttpGet]
public async Task<IActionResult> GetEmployees([FromQuery] int? afterId, [FromQuery] int pageSize = 20)
{
    var query = _context.Employees.AsNoTracking().OrderBy(e => e.Id);

    if (afterId.HasValue)
        query = query.Where(e => e.Id > afterId); // Uses PK index â€” fast!

    var items = await query.Take(pageSize + 1).ToListAsync();
    var hasMore = items.Count > pageSize;

    return Ok(new
    {
        Items = items.Take(pageSize),
        NextCursor = hasMore ? items[pageSize - 1].Id : (int?)null
    });
}
```

---

## Q142. How do large JSON responses affect memory and latency?

**Answer:** Loading 100,000 rows into memory before serializing:
- Allocates huge objects â†’ Gen2 GC pressure â†’ GC pauses â†’ latency spikes
- All data must be ready before first byte is sent â†’ higher time-to-first-byte
- Buffer in both server memory and client memory

**Solutions:**
1. Pagination (limit result set)
2. Projection (select only needed columns)
3. Streaming (`IAsyncEnumerable<T>` in .NET 6+)

---

## Q143. When to use streaming instead of buffering

```csharp
// âŒ Buffer entire result â€” 100,000 employees in memory
[HttpGet("export")]
public async Task<IActionResult> Export()
{
    var employees = await _context.Employees.ToListAsync(); // All in memory!
    return Ok(employees);
}

// âœ… Stream â€” one row at a time
[HttpGet("export")]
public async IAsyncEnumerable<EmployeeDto> Export(
    [EnumeratorCancellation] CancellationToken ct)
{
    await foreach (var employee in _context.Employees
        .AsNoTracking()
        .Select(e => new EmployeeDto { Id = e.Id, Name = e.Name })
        .AsAsyncEnumerable()
        .WithCancellation(ct))
    {
        yield return employee; // Sent to client as each row is fetched
    }
}
// ASP.NET Core serializes each item as it arrives â†’ low memory, low TTFB
```

---

## Q144. Compression and HTTP caching improving performance

```csharp
// Compression â€” smaller response = faster transfer
builder.Services.AddResponseCompression(options =>
{
    options.EnableForHttps = true;
    options.Providers.Add<BrotliCompressionProvider>(); // Best compression
    options.Providers.Add<GzipCompressionProvider>();
    options.MimeTypes = ResponseCompressionDefaults.MimeTypes
        .Concat(new[] { "application/json" });
});
app.UseResponseCompression();

// HTTP Caching â€” client doesn't re-download unchanged responses
[HttpGet("{id}")]
[ResponseCache(Duration = 300)] // Cache-Control: max-age=300
public IActionResult Get(int id) { }

// ETags â€” client sends If-None-Match â†’ 304 Not Modified (no body)
```

---

## Q145. Structured logging, metrics, traces, and profiling

```csharp
// Structured logging â€” queryable fields, not free text
// âŒ Unstructured
logger.LogInformation($"Employee {employee.Id} updated"); // String â€” hard to query

// âœ… Structured
logger.LogInformation("Employee {EmployeeId} updated by {UserId}",
    employee.Id, userId); // Named fields â€” queryable in Seq/ELK

// OpenTelemetry â€” traces span across services
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddEntityFrameworkCoreInstrumentation()
        .AddOtlpExporter()) // To Jaeger, Zipkin, Grafana Tempo
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()
        .AddRuntimeInstrumentation()
        .AddPrometheusExporter()); // Prometheus scrape endpoint
```

---

## Q146. Distinguish application latency from DB, network, downstream

**Answer â€” Use distributed tracing:**

```
[API Request Span: 4200ms total]
â”œâ”€â”€ [Auth validation: 5ms]
â”œâ”€â”€ [DB Query: 3800ms] â† BOTTLENECK
â”‚   â””â”€â”€ SELECT * FROM Employees WHERE... (missing index)
â”œâ”€â”€ [HTTP call to PayrollService: 300ms]
â””â”€â”€ [Serialization: 50ms]
```

**Tools:**
- **Application Insights** â€” built-in dependency tracking
- **OpenTelemetry** â†’ Jaeger/Grafana â€” full distributed tracing
- **SQL Server Extended Events** â€” slow query log
- **EF Core logging** â€” log all SQL with parameters

```csharp
// Log EF Core SQL
options.LogTo(Console.WriteLine, LogLevel.Information)
       .EnableSensitiveDataLogging() // Dev only!
       .EnableDetailedErrors();
```

---

## Q147. Horizontal vs vertical scaling

| Scaling | How | Good For | Limits |
|---------|-----|---------|--------|
| **Vertical** | Bigger server (more CPU/RAM) | Quick fix, stateful apps | Hardware ceiling, downtime |
| **Horizontal** | More servers behind load balancer | Stateless APIs, microservices | Requires stateless design |

**ASP.NET Core is designed for horizontal scaling.** No shared in-process state = trivially add more instances.

**Requirements for horizontal scaling:**
- Stateless request handling (no in-memory sessions)
- Distributed cache (Redis, not IMemoryCache)
- Distributed locking if needed
- Sticky sessions only if absolutely necessary

---

## Q148. Load balancing and stateless APIs

**Answer:**

Load balancers distribute requests across multiple API instances:
```
Client â†’ [Load Balancer] â†’ [API Instance 1]
                        â†’ [API Instance 2]
                        â†’ [API Instance 3]
```

**Algorithms:** Round-robin, least connections, IP hash (sticky sessions)

**Stateless APIs work perfectly** with any load balancing â€” any instance can handle any request because no state is stored in the instance.

**Data plane considerations:**
- Distributed cache (Redis) â€” all instances share
- Distributed session â€” if needed
- Distributed locking (Redis SETNX, RedLock) â€” for coordinated operations

---

## Q149. Rate limiting, concurrency limiting, and request timeouts

```csharp
builder.Services.AddRateLimiter(options =>
{
    // Rate limit: 100 req/min per IP
    options.AddFixedWindowLimiter("rate", o =>
    {
        o.Window = TimeSpan.FromMinutes(1);
        o.PermitLimit = 100;
    });

    // Concurrency limit: max 10 simultaneous expensive requests
    options.AddConcurrencyLimiter("concurrency", o =>
    {
        o.PermitLimit = 10;
        o.QueueLimit = 5;
    });
});

// Request timeout (ASP.NET Core 8)
builder.Services.AddRequestTimeouts(options =>
{
    options.DefaultPolicy = new RequestTimeoutPolicy
    {
        Timeout = TimeSpan.FromSeconds(30)
    };
    options.AddPolicy("LongRunning", TimeSpan.FromMinutes(5));
});

app.UseRateLimiter();
app.UseRequestTimeouts();
```

---

## Q150. Protect API from resource exhaustion caused by expensive requests

**Answer â€” Defence in depth:**

```csharp
// 1. Request timeout
app.UseRequestTimeouts(); // Kill requests that run too long

// 2. Concurrency limiter for expensive endpoints
app.MapPost("/api/reports/generate", GenerateReport)
    .RequireRateLimiting("concurrency"); // Max 5 concurrent

// 3. Input size limits
builder.WebHost.ConfigureKestrel(options =>
{
    options.Limits.MaxRequestBodySize = 10 * 1024 * 1024; // 10MB
    options.Limits.MaxConcurrentConnections = 5000;
});

// 4. Circuit breaker for downstream calls
policy.CircuitBreakerAsync(5, TimeSpan.FromSeconds(30));

// 5. Cancellation tokens â€” don't process if client disconnected
public async Task<IActionResult> GetLargeReport(CancellationToken ct)
{
    var data = await _service.GetReportAsync(ct); // Cancels if client disconnects
    return Ok(data);
}

// 6. Result set limits â€” never return unbounded data
query = query.Take(Math.Min(requestedSize, MaxAllowedSize));
```


---



# Section I: API Architecture and Maintainability (Q151â€“172)

---

## Q151. Monolith vs modular monolith vs microservices

| Architecture | Description | When to Use |
|-------------|-------------|-------------|
| **Monolith** | Single deployable unit, all modules in one process | Small teams, early-stage products |
| **Modular Monolith** | Single deployment, modules with clear boundaries (no DB table sharing) | Growing teams, clear domains, want microservices later |
| **Microservices** | Independent services, own DB, own deployment pipeline | Large teams, need independent scaling, proven domain boundaries |

**Real-World Advice:** 95% of teams should start with a well-structured monolith. Microservices solve organizational scale problems first, technical problems second. We started with a monolith for our HRMS, extracted Payroll as a separate service only when the team grew to 8 developers and deployment coupling became painful.

---

## Q152. Clean Architecture and its layers

**Answer:**

```
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚  Presentation (API Controllers, DTOs)â”‚  â† Outermost
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚  Application (Use Cases, Commands)  â”‚
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚  Domain (Entities, Business Rules)  â”‚
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚  Infrastructure (DB, Email, Redis)  â”‚  â† Innermost details
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

**Dependency rule:** Outer layers depend on inner layers. Inner layers have ZERO dependency on outer layers.

```csharp
// Domain â€” no dependencies
public class Employee
{
    public int Id { get; private set; }
    public string Name { get; private set; }
    public void PromoteTo(string newTitle) { /* business rule */ }
}

// Application â€” depends on Domain, uses interfaces
public class CreateEmployeeHandler
{
    private readonly IEmployeeRepository _repo; // Interface â€” not EF Core!
    public async Task<int> Handle(CreateEmployeeCommand cmd) { }
}

// Infrastructure â€” implements interfaces
public class EfEmployeeRepository : IEmployeeRepository
{
    private readonly HrDbContext _context; // EF Core here
}

// Presentation â€” depends on Application
public class EmployeesController : ControllerBase
{
    private readonly IMediator _mediator; // Application layer
}
```

---

## Q153. Repository pattern â€” when does it add value?

**Answer:**

**Repository adds value when:**
- You need to swap data stores (SQL â†’ NoSQL, mock in tests)
- Domain logic must be isolated from EF Core concerns
- Complex query logic needs centralization
- Cross-cutting (soft delete, audit fields) applied consistently

**Direct EF Core is fine when:**
- Simple CRUD with little business logic
- No need to swap persistence technology
- Small team, short timeline

```csharp
// Repository interface â€” decouples application from EF Core
public interface IEmployeeRepository
{
    Task<Employee?> GetByIdAsync(int id, CancellationToken ct = default);
    Task<List<Employee>> GetByDepartmentAsync(int deptId, CancellationToken ct = default);
    Task AddAsync(Employee employee, CancellationToken ct = default);
    Task SaveChangesAsync(CancellationToken ct = default);
}

// EF Core implementation
public class EfEmployeeRepository : IEmployeeRepository
{
    private readonly HrDbContext _context;
    public EfEmployeeRepository(HrDbContext context) => _context = context;
    
    public Task<Employee?> GetByIdAsync(int id, CancellationToken ct)
        => _context.Employees.FirstOrDefaultAsync(e => e.Id == id, ct);
}
```

---

## Q154. Unit of Work pattern

**Definition:** Unit of Work tracks all changes made during a business transaction and commits them together as one atomic operation.

**Answer:**

```csharp
// EF Core DbContext IS a Unit of Work â€” it tracks changes and SaveChangesAsync commits all at once

// Explicit UoW pattern when managing multiple repositories
public interface IUnitOfWork : IDisposable
{
    IEmployeeRepository Employees { get; }
    IDepartmentRepository Departments { get; }
    Task<int> SaveChangesAsync(CancellationToken ct = default);
}

public class UnitOfWork : IUnitOfWork
{
    private readonly HrDbContext _context;
    
    public IEmployeeRepository Employees { get; }
    public IDepartmentRepository Departments { get; }
    
    public UnitOfWork(HrDbContext context, IEmployeeRepository employees, 
        IDepartmentRepository departments)
    {
        _context = context;
        Employees = employees;
        Departments = departments;
    }
    
    public Task<int> SaveChangesAsync(CancellationToken ct)
        => _context.SaveChangesAsync(ct); // Commits ALL tracked changes

    public void Dispose() => _context.Dispose();
}

// Usage
public async Task TransferEmployeeAsync(int empId, int newDeptId)
{
    var employee = await _uow.Employees.GetByIdAsync(empId);
    var department = await _uow.Departments.GetByIdAsync(newDeptId);
    
    employee.TransferTo(department);
    department.IncreaseHeadcount();
    
    await _uow.SaveChangesAsync(); // ONE atomic commit for both changes
}
```

---

## Q155. CQRS and MediatR

**Definition:** CQRS (Command Query Responsibility Segregation) separates read operations (queries) from write operations (commands).

**Answer:**

```csharp
// Without CQRS: one service does everything
public class EmployeeService
{
    public Task<Employee> GetByIdAsync(int id) { } // Query
    public Task<int> CreateAsync(CreateDto dto) { } // Command
    public Task UpdateAsync(int id, UpdateDto dto) { } // Command
}

// With CQRS + MediatR
// Query
public record GetEmployeeQuery(int Id) : IRequest<EmployeeDto>;

public class GetEmployeeHandler : IRequestHandler<GetEmployeeQuery, EmployeeDto>
{
    public async Task<EmployeeDto> Handle(GetEmployeeQuery request, CancellationToken ct)
    {
        return await _readDb.Employees
            .AsNoTracking()
            .Where(e => e.Id == request.Id)
            .Select(e => new EmployeeDto { Id = e.Id, Name = e.Name })
            .FirstOrDefaultAsync(ct)
            ?? throw new NotFoundException(request.Id);
    }
}

// Command
public record CreateEmployeeCommand(string Name, string Email) : IRequest<int>;

public class CreateEmployeeHandler : IRequestHandler<CreateEmployeeCommand, int>
{
    public async Task<int> Handle(CreateEmployeeCommand cmd, CancellationToken ct)
    {
        var employee = new Employee(cmd.Name, cmd.Email);
        _context.Employees.Add(employee);
        await _context.SaveChangesAsync(ct);
        return employee.Id;
    }
}

// Controller â€” thin, just dispatches
[HttpGet("{id}")]
public async Task<IActionResult> Get(int id)
    => Ok(await _mediator.Send(new GetEmployeeQuery(id)));

[HttpPost]
public async Task<IActionResult> Create(CreateEmployeeCommand cmd)
{
    var id = await _mediator.Send(cmd);
    return CreatedAtAction(nameof(Get), new { id }, null);
}

// Register
builder.Services.AddMediatR(cfg =>
    cfg.RegisterServicesFromAssembly(typeof(Program).Assembly));
```

---

## Q156. Disadvantages of too many abstractions

**Answer:**

**Over-engineering warning signs:**
- Simple CRUD app with 50 interfaces, handlers, mappers for 10 tables
- `GetEmployeeByIdQueryHandler` â†’ `GetEmployeeByIdQuery` â†’ `EmployeeRepository` â†’ `IEmployeeRepository` â†’ `EmployeeReadModel` â†’ `EmployeeDto` (6 layers for `SELECT * WHERE Id = @id`)
- Every code change touches 5+ files
- New developers can't understand the flow without a guide

**Real cost:** We added CQRS + MediatR to a simple HR module. A `PUT /employee` update went from 1 controller action to: command â†’ handler â†’ validator â†’ repository â†’ mapper â†’ domain entity â†’ 8 files. The complexity outweighed the benefit for CRUD. I removed MediatR from 3 simple modules and reduced file count by 60%.

**Rule of thumb:** Add abstractions only when you have **concrete, current** reasons â€” not speculative ones.

---

## Q157. DTO vs domain entity vs database model

| Type | Lives in | Purpose | Example |
|------|----------|---------|---------|
| **DTO** | Application/Presentation | Transfer data between layers, control what clients see | `EmployeeDto { Id, Name }` |
| **Domain Entity** | Domain layer | Contains business rules, invariants | `Employee.Promote()` validates business rules |
| **Database Model** | Infrastructure | Maps to DB table (may have navigation props, shadow props) | EF Core entity with `[ForeignKey]` |

```csharp
// Domain entity â€” behaviour, business rules
public class Employee
{
    public int Id { get; private set; }
    public string Name { get; private set; }
    public decimal Salary { get; private set; }
    
    public void GiveRaise(decimal percentage)
    {
        if (percentage < 0 || percentage > 50)
            throw new BusinessRuleException("Raise must be 0-50%");
        Salary *= (1 + percentage / 100);
    }
}

// DTO â€” only what the API exposes
public class EmployeeDto
{
    public int Id { get; set; }
    public string Name { get; set; }
    // No Salary â€” not exposed publicly
}

// Mapping
var dto = new EmployeeDto { Id = employee.Id, Name = employee.Name };
```

---

## Q158. Prevent business logic from leaking into controllers

**Answer:**

```csharp
// âŒ Fat controller â€” business logic in wrong place
[HttpPost("{id}/promote")]
public async Task<IActionResult> Promote(int id, PromoteDto dto)
{
    var employee = await _repo.GetByIdAsync(id);
    if (employee.YearsOfService < 2) return BadRequest("Need 2+ years");
    if (employee.PerformanceScore < 3.5m) return BadRequest("Score too low");
    employee.Title = dto.NewTitle;
    employee.Salary *= 1.15m;
    employee.PromotedAt = DateTime.UtcNow;
    await _repo.SaveAsync();
    await _email.SendPromotionEmailAsync(employee);
    return Ok();
}

// âœ… Thin controller â€” delegates to service/handler
[HttpPost("{id}/promote")]
public async Task<IActionResult> Promote(int id, PromoteDto dto)
{
    await _mediator.Send(new PromoteEmployeeCommand(id, dto.NewTitle));
    return Ok();
}

// Business logic in the right place (domain + handler)
public class PromoteEmployeeHandler : IRequestHandler<PromoteEmployeeCommand>
{
    public async Task Handle(PromoteEmployeeCommand cmd, CancellationToken ct)
    {
        var employee = await _repo.GetByIdAsync(cmd.EmployeeId, ct);
        employee.Promote(cmd.NewTitle); // Domain method validates rules
        await _repo.SaveChangesAsync(ct);
        await _events.PublishAsync(new EmployeePromoted(employee.Id), ct);
    }
}
```

---

## Q159. Organize validation, mapping, business rules, and persistence

**Answer:**

```
Controller â†’ validates HTTP contract (input format)
         â†’ sends Command/Query to Application layer

Application â†’ FluentValidation: business-level validation (email unique, dept exists)
           â†’ Domain entity: enforces invariants (business rules)
           â†’ Repository: persists

Infrastructure â†’ EF Core: actual SQL
             â†’ AutoMapper / manual mapping: entity â†” DTO
```

```csharp
// Validation in pipeline behavior (MediatR)
public class ValidationBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;
    
    public async Task<TResponse> Handle(TRequest request, RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        var failures = _validators
            .SelectMany(v => v.Validate(request).Errors)
            .Where(f => f != null)
            .ToList();
        
        if (failures.Any()) throw new ValidationException(failures);
        return await next();
    }
}
```

---

## Q160. Synchronous HTTP vs asynchronous messaging between services

| Aspect | Synchronous HTTP | Async Messaging (Queue/Bus) |
|--------|-----------------|----------------------------|
| Coupling | Tight â€” caller waits | Loose â€” fire and forget |
| Availability | If target down, caller fails | Target can be down; message waits |
| Latency | Immediate response | Eventual processing |
| Use Case | Needs response immediately | Can process later (email, reports) |

**Real-World:** Employee creation (sync HTTP â€” needs immediate confirmation) vs sending welcome email (async message â€” can process when email service is available).

---

## Q161. API Gateway responsibilities

**An API gateway handles:**
- **Routing** â€” route `/api/employees` to Employee Service
- **Authentication** â€” validate JWT before forwarding
- **Rate limiting** â€” protect backend services
- **SSL termination** â€” HTTPS offloaded at gateway
- **Load balancing** â€” distribute to service instances
- **Request aggregation** â€” combine responses from multiple services

**NOT in API gateway:** Business logic, data transformation (keep it thin)

---

## Q162. Service discovery and configuration management

**Service Discovery:** Services register themselves and discover each other by name (not hardcoded IP).
- **Client-side:** Eureka, Consul â€” client queries registry, picks instance
- **Server-side:** Kubernetes DNS â€” `http://employee-service/api/employees`

**Configuration Management:** Centralized, environment-specific config.
- Azure App Configuration / AWS Parameter Store â€” centralized, versioned config
- Consul KV â€” config + service discovery together

---

## Q163. Distributed transactions across microservices

**Answer:** Avoid distributed transactions. They require 2-phase commit, which is:
- Complex to implement
- Single point of failure (coordinator crash)
- Performance bottleneck (all participants must lock)

**Better alternatives:**
1. **Saga pattern** (choreography or orchestration)
2. **Eventual consistency** with compensating transactions
3. **Outbox pattern** for reliable event publishing

---

## Q164. Saga pattern

**Definition:** A saga is a sequence of local transactions. Each step publishes an event. If a step fails, compensating transactions undo previous steps.

```csharp
// Employee Onboarding Saga:
// 1. Create employee record â†’ publish EmployeeCreated
// 2. Create Active Directory account â†’ publish ADAccountCreated
// 3. Send equipment request â†’ publish EquipmentRequested
// 4. Send welcome email â†’ publish WelcomeEmailSent

// If step 3 fails:
// Compensating tx: Delete AD account, Delete employee record

// Orchestration approach (Saga orchestrator controls the flow)
public class OnboardingSaga : ISaga
{
    public async Task Handle(StartOnboarding cmd)
    {
        var empId = await _employeeService.CreateAsync(cmd.Employee);
        var adAccount = await _adService.CreateAccountAsync(empId);
        // If this throws, run compensation:
        // await _adService.DeleteAccountAsync(adAccount.Id);
        // await _employeeService.DeleteAsync(empId);
    }
}
```

---

## Q165. Outbox and Inbox patterns

**Outbox:** Write event to the same DB transaction as the business record, then a separate process publishes events from the outbox table.
- Guarantees: "if DB write succeeded, event will eventually be published"

**Inbox:** Consumer writes incoming messages to an inbox table before processing, deduplicated by message ID.
- Guarantees: "message processed exactly once, even with redelivery"

```sql
-- Outbox table
CREATE TABLE OutboxMessages (
    Id UNIQUEIDENTIFIER PRIMARY KEY,
    EventType NVARCHAR(200),
    Payload NVARCHAR(MAX),
    CreatedAt DATETIME2,
    ProcessedAt DATETIME2 NULL
);

-- Business transaction + outbox in one DB transaction
BEGIN TRANSACTION
    INSERT INTO Employees (Name, Email) VALUES (@Name, @Email)
    INSERT INTO OutboxMessages (Id, EventType, Payload) 
        VALUES (NEWID(), 'EmployeeCreated', @Payload)
COMMIT
```

---

## Q166. Eventual consistency

**Definition:** In distributed systems, after a write, replicas/services may briefly be out of sync but will eventually reach the same state.

**Real-World Example:** Employee created in HR service â†’ event published â†’ Payroll service creates payroll record. For ~500ms, HR shows the employee but Payroll doesn't. Eventually consistent.

**Design for it:**
- UI shows "processing..." spinner after creation
- Idempotent consumers (same event processed twice = same result)
- Dead-letter queues for failed events

---

## Q167. Health checks, readiness, and liveness

```csharp
builder.Services.AddHealthChecks()
    .AddSqlServer(connectionString, name: "database")
    .AddRedis(redisConnectionString, name: "redis")
    .AddCheck("self", () => HealthCheckResult.Healthy());

app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    // Liveness: Is the app running? (just return 200)
    Predicate = check => check.Name == "self"
});

app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    // Readiness: Can the app serve traffic? (check dependencies)
    Predicate = _ => true,
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});
```

**Kubernetes uses both:**
- **Liveness** failure â†’ container restarted
- **Readiness** failure â†’ removed from load balancer (but not restarted)

---

## Q168. Graceful shutdown and cancellation-token propagation

```csharp
// Propagate CancellationToken through all layers
[HttpGet("{id}")]
public async Task<IActionResult> Get(int id, CancellationToken ct) // Framework injects this
    => Ok(await _service.GetEmployeeAsync(id, ct)); // Pass to service

public async Task<Employee?> GetEmployeeAsync(int id, CancellationToken ct)
    => await _repo.GetByIdAsync(id, ct); // Pass to repo

public async Task<Employee?> GetByIdAsync(int id, CancellationToken ct)
    => await _context.Employees.FirstOrDefaultAsync(e => e.Id == id, ct); // Pass to EF Core

// When client disconnects or app shuts down:
// ct is cancelled â†’ EF Core query is cancelled â†’ no wasted DB resources
```

---

## Q169. API versioning

```csharp
// Install: Asp.Versioning.Mvc
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true; // Returns api-supported-versions header
    options.ApiVersionReader = ApiVersionReader.Combine(
        new UrlSegmentApiVersionReader(),            // /api/v1/employees
        new HeaderApiVersionReader("X-Api-Version"), // X-Api-Version: 1.0
        new QueryStringApiVersionReader("api-version") // ?api-version=1.0
    );
});

// V1 controller
[ApiVersion("1.0")]
[Route("api/v{version:apiVersion}/employees")]
public class EmployeesV1Controller : ControllerBase
{
    [HttpGet]
    public IActionResult Get() => Ok("V1 response format");
}

// V2 controller
[ApiVersion("2.0")]
[Route("api/v{version:apiVersion}/employees")]
public class EmployeesV2Controller : ControllerBase
{
    [HttpGet]
    public IActionResult Get() => Ok("V2 response format with extra fields");
}
```

---

## Q170. OpenAPI/Swagger documentation

```csharp
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen(options =>
{
    options.SwaggerDoc("v1", new OpenApiInfo
    {
        Title = "HRMS API",
        Version = "v1",
        Description = "Human Resource Management System API"
    });
    
    // Add JWT auth UI
    options.AddSecurityDefinition("Bearer", new OpenApiSecurityScheme
    {
        Type = SecuritySchemeType.Http,
        Scheme = "bearer",
        BearerFormat = "JWT"
    });
    options.AddSecurityRequirement(new OpenApiSecurityRequirement { /* ... */ });
    
    // Include XML comments from /// summaries
    var xmlFile = $"{Assembly.GetExecutingAssembly().GetName().Name}.xml";
    options.IncludeXmlComments(Path.Combine(AppContext.BaseDirectory, xmlFile));
});

app.UseSwagger();
app.UseSwaggerUI(c => c.SwaggerEndpoint("/swagger/v1/swagger.json", "HRMS API v1"));
```

---

## Q171. Feature flags for safe releases

```csharp
// Install: Microsoft.FeatureManagement
builder.Services.AddFeatureManagement();

// appsettings.json
{
  "FeatureManagement": {
    "NewPayrollCalculation": false,
    "BulkImportV2": true
  }
}

// In code
public class PayrollService
{
    private readonly IFeatureManager _features;
    
    public async Task<decimal> CalculateSalaryAsync(int empId)
    {
        if (await _features.IsEnabledAsync("NewPayrollCalculation"))
            return await NewCalculation(empId);
        return await OldCalculation(empId);
    }
}

// In controller with filter
[FeatureGate("BulkImportV2")]
[HttpPost("import/v2")]
public IActionResult ImportV2(IFormFile file) { }
// Returns 404 if feature is disabled
```

---

## Q172. Making an ASP.NET Core API testable and maintainable long-term

**Answer â€” Key practices I've applied over 7 years:**

1. **Testability:** Code to interfaces, DI everywhere, no static calls
2. **Unit tests:** Test services/handlers in isolation with mocks
3. **Integration tests:** `WebApplicationFactory` with test DB
4. **Architecture tests:** Use ArchUnit or NetArchTest to enforce layer dependencies
5. **Consistent patterns:** CQRS, repository, DTO mapping â€” same in every module
6. **Logging discipline:** Structured logs with correlation IDs
7. **Health checks + monitoring:** Automated alerts before users notice
8. **API versioning from day 1** â€” never break existing clients
9. **Changelogs + ADRs** â€” document why decisions were made
10. **Regular dependency updates** â€” stay within 1 major version of .NET

```csharp
// Integration test example
public class EmployeesApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public EmployeesApiTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.WithWebHostBuilder(builder =>
        {
            builder.ConfigureTestServices(services =>
            {
                // Replace real DB with test DB
                services.RemoveAll<HrDbContext>();
                services.AddDbContext<HrDbContext>(o => o.UseInMemoryDatabase("TestDb"));
            });
        }).CreateClient();
    }

    [Fact]
    public async Task GetEmployee_ReturnsEmployee_WhenExists()
    {
        var response = await _client.GetAsync("/api/employees/1");
        response.EnsureSuccessStatusCode();
        var employee = await response.Content.ReadFromJsonAsync<EmployeeDto>();
        Assert.NotNull(employee);
    }
}
```


---



# Scenario-Based Questions Part 1 (Q173â€“200)

---

## Q173. Middleware logs request but never logs response

**Diagnosis:**
```csharp
// âŒ BUG â€” response logging is BEFORE await next()
app.Use(async (context, next) =>
{
    _logger.LogInformation("Request: {Path}", context.Request.Path);
    _logger.LogInformation("Response: {Status}", context.Response.StatusCode); // â† runs BEFORE response!
    await next(context);
});

// âœ… FIX â€” response logging AFTER await next()
app.Use(async (context, next) =>
{
    _logger.LogInformation("Request: {Path}", context.Request.Path);
    
    await next(context); // â† pipeline executes here
    
    _logger.LogInformation("Response: {Status}", context.Response.StatusCode); // After response
});
```

**Debug steps:**
1. Add log statements before AND after `await next(context)` to see both sides
2. Check if an earlier middleware short-circuits and never calls `next()`
3. If response headers are already sent by the time you try to log status code, use `context.Response.OnStarting()` or `OnCompleted()`

---

## Q174. Global exception handler doesn't catch exceptions

**Root Cause:** Exception middleware is registered AFTER the middleware that throws.

```csharp
// âŒ Wrong order â€” exception handler is downstream, can't catch upstream errors
app.UseAuthentication();          // Throws here if token service has a bug
app.UseExceptionHandler("/error");// This never sees the auth exception!
app.UseAuthorization();
app.MapControllers();

// âœ… Correct â€” exception handler is FIRST
app.UseExceptionHandler("/error"); // â† catches everything below
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

**Other reasons it might not catch:**
- Exception happens in `Program.cs` during startup (not during a request)
- Exception is thrown on a background thread, not on the request thread
- The exception filter (not middleware) catches it first and swallows it

---

## Q175. Singleton service injecting scoped repository behaves unpredictably

**Root Cause:** Captive dependency. The scoped `IEmployeeRepository` (which holds a scoped `DbContext`) is captured by the singleton at startup. All requests share the same `DbContext` instance â†’ NOT thread-safe â†’ concurrent requests corrupt each other's data.

**Investigation:**
```bash
# Enable scope validation (detects this at startup in Development)
builder.Host.UseDefaultServiceProvider(o =>
{
    o.ValidateScopes = true;
    o.ValidateOnBuild = true;
});
# â†’ Throws: Cannot consume scoped service from singleton
```

**Fix:**
```csharp
// âŒ Wrong
public class CacheWarmer(IEmployeeRepository repo) { } // Singleton captures scoped

// âœ… Fix: Use IServiceScopeFactory
public class CacheWarmer(IServiceScopeFactory scopeFactory)
{
    public async Task WarmAsync()
    {
        using var scope = scopeFactory.CreateScope();
        var repo = scope.ServiceProvider.GetRequiredService<IEmployeeRepository>();
        var employees = await repo.GetAllAsync();
        // cache them
    }
}
```

---

## Q176. API returns different results depending on middleware order

**Why:** Middleware is a pipeline â€” each piece transforms the request/response in order. Earlier middleware affects what later middleware sees.

**Example scenario:** Auth middleware not running before a caching middleware â†’ cached response for unauthenticated user is served to authenticated user.

```csharp
// âŒ Cache runs before auth â€” caches unauthenticated response, serves to all
app.UseOutputCache();
app.UseAuthentication();

// âœ… Auth first â€” cache includes auth state in key, serves correct data
app.UseAuthentication();
app.UseAuthorization();
app.UseOutputCache(); // Output cache runs after auth validates user
```

**Correct fixed order:**
```csharp
app.UseExceptionHandler();
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseCors();
app.UseAuthentication();    // 1. Who are you?
app.UseAuthorization();     // 2. What can you do?
app.UseOutputCache();       // 3. Cache (knows the user)
app.UseRateLimiter();
app.MapControllers();
```

---

## Q177. Implement correlation ID propagated to downstream services

**Implementation:**

```csharp
// 1. Middleware â€” generate/extract correlation ID and add to scope
public class CorrelationIdMiddleware(RequestDelegate next)
{
    private const string Header = "X-Correlation-ID";

    public async Task InvokeAsync(HttpContext context, ILogger<CorrelationIdMiddleware> logger)
    {
        var correlationId = context.Request.Headers[Header].FirstOrDefault()
            ?? Guid.NewGuid().ToString("N");

        context.Items[Header] = correlationId;
        context.Response.OnStarting(() =>
        {
            context.Response.Headers.TryAdd(Header, correlationId);
            return Task.CompletedTask;
        });

        using (logger.BeginScope(new Dictionary<string, object>
            { ["CorrelationId"] = correlationId }))
        {
            await next(context);
        }
    }
}

// 2. DelegatingHandler â€” forward correlation ID to downstream HTTP calls
public class CorrelationIdHandler(IHttpContextAccessor accessor) : DelegatingHandler
{
    protected override Task<HttpResponseMessage> SendAsync(
        HttpRequestMessage request, CancellationToken ct)
    {
        var id = accessor.HttpContext?.Items["X-Correlation-ID"]?.ToString();
        if (id != null) request.Headers.TryAddWithoutValidation("X-Correlation-ID", id);
        return base.SendAsync(request, ct);
    }
}

// 3. Register
builder.Services.AddHttpContextAccessor();
builder.Services.AddTransient<CorrelationIdHandler>();
builder.Services.AddHttpClient<IPayrollClient, PayrollClient>()
    .AddHttpMessageHandler<CorrelationIdHandler>();
app.UseMiddleware<CorrelationIdMiddleware>();
```

---

## Q178. Logging middleware accidentally logs sensitive headers and PII

**Fix:**

```csharp
public class SafeRequestLoggingMiddleware(RequestDelegate next)
{
    private static readonly HashSet<string> RedactedHeaders = new(StringComparer.OrdinalIgnoreCase)
    {
        "Authorization", "Cookie", "X-Api-Key", "X-Auth-Token", "Set-Cookie"
    };

    private static readonly string[] SensitiveBodyFields =
        { "password", "ssn", "creditCard", "token", "secret", "pin" };

    public async Task InvokeAsync(HttpContext ctx, ILogger<SafeRequestLoggingMiddleware> logger)
    {
        var safeHeaders = ctx.Request.Headers
            .Where(h => !RedactedHeaders.Contains(h.Key))
            .ToDictionary(h => h.Key, h => h.Value.ToString());

        logger.LogInformation("Request {Method} {Path} {@Headers}",
            ctx.Request.Method, ctx.Request.Path, safeHeaders);

        await next(ctx);
    }

    private string RedactBody(string body)
    {
        foreach (var field in SensitiveBodyFields)
            body = Regex.Replace(body, $@"""{field}""\s*:\s*""[^""]*""",
                $@"""{field}"":""***""", RegexOptions.IgnoreCase);
        return body;
    }
}

// Also: Use Serilog destructuring policies to auto-redact
Log.Logger = new LoggerConfiguration()
    .Destructure.ByTransforming<LoginRequest>(r => new { r.Username, Password = "***" })
    .CreateLogger();
```

---

## Q179. Background service using scoped repository â€” correct DI scope per batch

```csharp
public class EmployeeImportWorker(IServiceScopeFactory scopeFactory, 
    ILogger<EmployeeImportWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var batch in _queue.ReadAllAsync(stoppingToken))
        {
            // NEW scope per batch â€” fresh DbContext per batch
            await using var scope = scopeFactory.CreateAsyncScope();
            
            var repo = scope.ServiceProvider.GetRequiredService<IEmployeeRepository>();
            var validator = scope.ServiceProvider.GetRequiredService<IEmployeeValidator>();
            
            try
            {
                var valid = await validator.ValidateAsync(batch);
                await repo.BulkInsertAsync(valid, stoppingToken);
                logger.LogInformation("Processed batch of {Count} employees", valid.Count);
            }
            catch (Exception ex)
            {
                logger.LogError(ex, "Failed to process batch");
                // Scope disposed here â†’ DbContext transaction rolled back
            }
            // Scope auto-disposes â†’ DbContext returned to pool
        }
    }
}
```

---

## Q180. Design exception-handling approach for consistent error format

```csharp
// 1. Custom exceptions
public class NotFoundException(string message) : Exception(message);
public class ConflictException(string message) : Exception(message);
public class ValidationException(IEnumerable<ValidationFailure> failures) : Exception("Validation failed")
{
    public IDictionary<string, string[]> Errors => failures.GroupBy(f => f.PropertyName)
        .ToDictionary(g => g.Key, g => g.Select(f => f.ErrorMessage).ToArray());
}

// 2. Global handler â€” maps exceptions to ProblemDetails
app.UseExceptionHandler(errorApp =>
{
    errorApp.Run(async context =>
    {
        var exception = context.Features.Get<IExceptionHandlerFeature>()?.Error;
        var logger = context.RequestServices.GetRequiredService<ILogger<Program>>();
        
        var (status, title, detail, errors) = exception switch
        {
            NotFoundException e => (404, "Not Found", e.Message, null),
            ConflictException e => (409, "Conflict", e.Message, null),
            ValidationException e => (422, "Validation Failed", "See errors field", e.Errors),
            UnauthorizedAccessException => (403, "Forbidden", "Access denied", null),
            _ => (500, "Internal Server Error", "An unexpected error occurred", null)
        };

        logger.LogError(exception, "Unhandled exception for {Path}", context.Request.Path);

        var problem = new ProblemDetails
        {
            Status = status,
            Title = title,
            Detail = detail,
            Instance = context.Request.Path
        };
        if (errors != null) problem.Extensions["errors"] = errors;
        problem.Extensions["traceId"] = context.TraceIdentifier;

        context.Response.StatusCode = status;
        context.Response.ContentType = "application/problem+json";
        await context.Response.WriteAsJsonAsync(problem);
    });
});
```

---

## Q181. API went from 200ms to 5 seconds after a release

**Systematic investigation:**

```
Step 1: Check recent deployments â€” what changed? (Git diff, deploy log)
Step 2: Metrics dashboard â€” when did it slow down? (correlate with deploy time)
Step 3: Are all endpoints slow or just specific ones?
Step 4: Distributed traces â€” which span is taking 4.8 seconds?
   â†’ Is it application code? DB? External service?
Step 5: DB slow query log â€” any new slow queries?
   â†’ Check for missing indexes, N+1 queries, parameter sniffing
Step 6: Check EF Core logs â€” was a query changed to load more data?
Step 7: Memory/GC â€” is garbage collection pausing threads?
Step 8: Thread pool â€” is it exhausted? (dotnet-counters)
```

**Real example fix:**
```csharp
// Release added this â€” loads ALL navigation properties unnecessarily
var employee = await _context.Employees
    .Include(e => e.Department)
    .Include(e => e.Manager)
    .Include(e => e.DirectReports)  // â† loaded 500 employees per request!
    .Include(e => e.SalaryHistory)  // â† loaded 10 years of history
    .FirstOrDefaultAsync(e => e.Id == id);

// Fix: Only include what the endpoint needs
var employee = await _context.Employees
    .AsNoTracking()
    .Select(e => new EmployeeDto { Id = e.Id, Name = e.Name, Dept = e.Department.Name })
    .FirstOrDefaultAsync(e => e.Id == id);
```

---

## Q182. One endpoint slow only during peak hours

**Root cause candidates:**
1. **Resource contention** â€” DB connection pool exhausted during peak
2. **Lock contention** â€” concurrent updates locking rows
3. **External service throttling** â€” downstream API rate-limits during peak
4. **Cache stampede** â€” cache expires exactly at peak, all requests hit DB
5. **Thread pool starvation** â€” sync-over-async accumulates during load

**Investigation:**
```bash
# Check thread pool metrics during peak
dotnet-counters monitor --counters System.Runtime[threadpool-queue-length,threadpool-thread-count]

# SQL Server: check blocking/waiting queries during peak
SELECT * FROM sys.dm_exec_requests WHERE wait_type IS NOT NULL
SELECT * FROM sys.dm_os_waiting_tasks

# Application Insights: compare P99 latency at peak vs off-peak
```

---

## Q183. DB CPU low but API latency high

**Root cause candidates** (the bottleneck is NOT the DB):
1. **Network latency** â€” high RTT between API and DB servers
2. **Too many round trips** â€” N+1 queries (many small fast queries)
3. **Connection pool wait** â€” waiting to acquire a DB connection
4. **Application-side processing** â€” heavy computation/mapping after DB returns data
5. **Downstream HTTP calls** â€” latency in third-party API calls
6. **Thread pool starvation** â€” requests queuing, not executing
7. **Memory pressure** â€” GC pauses causing latency spikes

**Tools:**
- OpenTelemetry traces â€” see exactly where time is spent
- `dotnet-counters` â€” GC frequency and duration
- Network trace â€” DB connection establishment time

---

## Q184. API times out with 1,000 concurrent users but works with 20

**Diagnosis steps:**
```
1. Thread pool exhaustion? â†’ dotnet-counters (threadpool-queue-length climbing)
2. DB connection pool exhausted? â†’ "timeout expired obtaining connection" in logs
3. Sync-over-async? â†’ deadlock under load, thread pool starvation
4. Lock contention? â†’ SQL Server blocking queries
5. Memory pressure? â†’ high GC pauses under load
```

**Fixes:**
```csharp
// Fix thread pool starvation â€” remove .Result/.Wait()
// Before:
var employee = _service.GetAsync(id).Result; // Blocks thread under load

// After:
var employee = await _service.GetAsync(id); // Releases thread during await

// Fix DB connection pool â€” increase pool size
"Max Pool Size=500;" // Increase from default 100

// Fix: Reduce concurrent DB connections via rate limiting
builder.Services.AddRateLimiter(o => o.AddConcurrencyLimiter("db", opt =>
{
    opt.PermitLimit = 200; // Max concurrent DB requests
    opt.QueueLimit = 100;
}));
```

---

## Q185. Controller calls three independent downstream APIs sequentially

```csharp
// âŒ Sequential â€” 3 seconds total (1s + 1s + 1s)
var employee = await _employeeApi.GetAsync(id);     // 1s
var salary = await _salaryApi.GetAsync(id);         // 1s
var benefits = await _benefitsApi.GetAsync(id);     // 1s
// Total: 3 seconds

// âœ… Parallel â€” 1 second total (max of all)
var (employee, salary, benefits) = await (
    _employeeApi.GetAsync(id),
    _salaryApi.GetAsync(id),
    _benefitsApi.GetAsync(id)
).WhenAll(); // ~1s

// New risks with parallel:
// 1. Partial failure â€” if one fails, what do you return?
var results = await Task.WhenAll(
    SafeCallAsync(() => _employeeApi.GetAsync(id)),
    SafeCallAsync(() => _salaryApi.GetAsync(id)),
    SafeCallAsync(() => _benefitsApi.GetAsync(id))
);

// 2. Thundering herd â€” 1000 requests each making 3 parallel calls = 3000 calls to downstream

// Handle partial failure:
async Task<T?> SafeCallAsync<T>(Func<Task<T>> call)
{
    try { return await call(); }
    catch (Exception ex)
    {
        _logger.LogWarning(ex, "Downstream call failed, returning null");
        return default;
    }
}
```

---

## Q186. Application uses .Result in service methods causing queue under high load

**Root cause:** Thread pool starvation via sync-over-async.

```
Under high load:
1. Request 1 â†’ .Result â†’ blocks thread 1 waiting for DB
2. Request 2 â†’ .Result â†’ blocks thread 2
...
N. All threads blocked â†’ new requests queue
N+1. Async completions need threads to resume â†’ deadlock

Thread pool injects new threads at 1 per 500ms (injection delay)
Under sustained load: requests timeout faster than threads can be injected
```

**Fix:**
```csharp
// Find all .Result and .Wait() usages
// Run: grep -r "\.Result\b\|\.Wait()" --include="*.cs"

// Replace with async all the way up:
// âŒ public Employee Get(int id) => GetAsync(id).Result;
// âœ… public async Task<Employee?> GetAsync(int id) => await _repo.GetByIdAsync(id);

// If a method CANNOT be made async (e.g., interface you don't own):
// Use ConfigureAwait(false) to avoid SynchronizationContext deadlock
var result = GetEmployeeAsync(id).ConfigureAwait(false).GetAwaiter().GetResult();
// (Still bad, but avoids SynchronizationContext deadlock)
```

---

## Q187. API consumes excessive memory returning 100,000 employee records

**Fix â€” stream instead of buffer:**

```csharp
// âŒ Loads all 100,000 into memory at once
[HttpGet("export")]
public async Task<IActionResult> Export()
{
    var all = await _context.Employees.ToListAsync(); // 100K records in RAM
    return Ok(all);
}

// âœ… Option 1: IAsyncEnumerable â€” streamed JSON
[HttpGet("export")]
public async IAsyncEnumerable<EmployeeDto> Export(
    [EnumeratorCancellation] CancellationToken ct)
{
    await foreach (var emp in _context.Employees
        .AsNoTracking()
        .Select(e => new EmployeeDto { Id = e.Id, Name = e.Name })
        .AsAsyncEnumerable()
        .WithCancellation(ct))
    {
        yield return emp; // One row at a time
    }
}

// âœ… Option 2: Stream CSV file for download
[HttpGet("export/csv")]
public async Task ExportCsv(CancellationToken ct)
{
    Response.ContentType = "text/csv";
    Response.Headers.ContentDisposition = "attachment; filename=employees.csv";

    await using var writer = new StreamWriter(Response.Body);
    await writer.WriteLineAsync("Id,Name,Email,Department");

    await foreach (var emp in _context.Employees.AsNoTracking()
        .Select(e => new { e.Id, e.Name, e.Email, e.Department.Name })
        .AsAsyncEnumerable().WithCancellation(ct))
    {
        await writer.WriteLineAsync($"{emp.Id},{emp.Name},{emp.Email},{emp.Name}");
    }
}
```

---

## Q188. Intermittent HttpRequestException when calling another service

**Investigation checklist:**
```
1. DNS resolution â€” does the hostname resolve consistently?
   â†’ nslookup employee-service from API server
   â†’ Is it using IHttpClientFactory? (handler lifetime + DNS refresh)

2. Connection pooling / socket state
   â†’ Are sockets in TIME_WAIT? (netstat -an | grep TIME_WAIT)
   â†’ Is handler lifetime too long? (no DNS refresh)

3. Timeouts â€” is the downstream service slow at specific times?
   â†’ Correlate HttpRequestException timing with downstream service metrics

4. Downstream availability â€” health check the service directly
   â†’ curl http://employee-service/health/ready

5. Certificate expiry â€” for HTTPS calls
   â†’ Check TLS cert expiry date on downstream service
```

**Fix:**
```csharp
builder.Services.AddHttpClient<IEmployeeClient, EmployeeClient>()
    .SetHandlerLifetime(TimeSpan.FromMinutes(5)) // DNS refresh every 5 min
    .AddPolicyHandler(HttpPolicyExtensions
        .HandleTransientHttpError()
        .WaitAndRetryAsync(3, attempt => TimeSpan.FromSeconds(Math.Pow(2, attempt))))
    .AddPolicyHandler(HttpPolicyExtensions
        .HandleTransientHttpError()
        .CircuitBreakerAsync(5, TimeSpan.FromSeconds(30)));
```

---

## Q189. Database connection pool exhausted but DB server is healthy

**Root causes:**
1. **Connections not disposed** â€” `DbContext` not disposed, connection stays open
2. **Long-running transactions** â€” keeping connections occupied
3. **Too many concurrent requests** â€” exceed pool size (default 100)
4. **Sync-over-async** â€” blocked threads holding connections
5. **Missing `using`** â€” `SqlConnection` or `DbContext` not wrapped in `using`

**Fix:**
```csharp
// 1. Ensure DbContext is registered as Scoped (NOT Singleton)
builder.Services.AddDbContext<HrDbContext>(options =>
    options.UseSqlServer(connectionString)); // Scoped by default

// 2. Check for long transactions
// Find: BEGIN TRANSACTION not followed by COMMIT or ROLLBACK

// 3. Increase pool size (temporary fix â€” fix root cause!)
"Max Pool Size=300;"

// 4. Monitor:
SELECT COUNT(*) FROM sys.dm_exec_connections -- Active connections
SELECT * FROM sys.dm_exec_sessions WHERE is_user_process = 1 -- User sessions
```

---

## Q190. Response time increases gradually over several hours

**This is a classic leak scenario. Diagnosis:**

```bash
# Memory leak â€” heap grows, GC can't collect
dotnet-counters monitor System.Runtime[gc-heap-size,gen-2-gc-count]
# Heap size grows monotonically â†’ memory leak

# Connection leak â€” connections not returned to pool
# Watch: Active DB connections increases, never drops

# Thread pool starvation â€” queue grows over time
dotnet-counters monitor System.Runtime[threadpool-queue-length,threadpool-thread-count]
# Queue grows â†’ all threads blocked (sync-over-async accumulated)

# Cache growth â€” unbounded IMemoryCache
dotnet-counters monitor System.Runtime[gc-heap-size]
# Heap grows due to cache entries never evicted
```

**Fix for each:**
```csharp
// Memory leak: find GC roots that prevent collection
// Use dotnet-dump + dotnet-sos: !gcroot <object-address>

// Cache growth: set SizeLimit and Size on entries
builder.Services.AddMemoryCache(o => o.SizeLimit = 1000);
_cache.Set(key, value, new MemoryCacheEntryOptions { Size = 1 });

// Connection leak: use 'using' or DI-managed DbContext (Scoped)
// Thread starvation: remove all .Result/.Wait()
```

---

## Q191. API performs well on one server but poorly across multiple instances

**Suspects:**
1. **IMemoryCache** â€” each instance has its own cache, cache misses on some instances
2. **Session state** â€” sessions not shared (need sticky sessions or Redis)
3. **Background jobs running on all instances** â€” duplicate processing, DB contention
4. **Load balancer configuration** â€” some instances getting more traffic (uneven health)
5. **Instance-specific resources** â€” temp files, local state that doesn't transfer

**Fixes:**
```csharp
// 1. Replace IMemoryCache with IDistributedCache (Redis)
builder.Services.AddStackExchangeRedisCache(o => o.Configuration = redisConn);

// 2. Use distributed locking for background jobs
// Only one instance processes the queue at a time
using var lease = await _distributedLock.TryAcquireAsync("import-job");
if (lease != null) await ProcessImportAsync(ct);

// 3. Distributed Data Protection (for cookie/token encryption consistency)
builder.Services.AddDataProtection()
    .PersistKeysToAzureBlobStorage(/* ... */)
    .ProtectKeysWithAzureKeyVault(/* ... */);
```

---

## Q192. Processing 500,000 records but API gateway times out

**Design: Background job pattern**

```csharp
// âŒ Long-running HTTP request
[HttpPost("import")]
public async Task<IActionResult> Import(IFormFile file)
{
    await ProcessAllRecordsAsync(file); // Takes 10+ minutes â†’ gateway timeout
    return Ok();
}

// âœ… Async job pattern
[HttpPost("import")]
public async Task<IActionResult> StartImport(IFormFile file)
{
    // 1. Save file to blob storage
    var blobPath = await _blobService.UploadAsync(file);
    
    // 2. Create job record
    var jobId = Guid.NewGuid();
    await _db.ImportJobs.AddAsync(new ImportJob
    {
        Id = jobId,
        BlobPath = blobPath,
        Status = "Queued",
        CreatedAt = DateTime.UtcNow
    });
    await _db.SaveChangesAsync();
    
    // 3. Queue the job
    await _queue.SendMessageAsync(new ImportJobMessage { JobId = jobId });
    
    // 4. Return immediately with job ID (< 2 seconds)
    return Accepted(new
    {
        JobId = jobId,
        StatusUrl = $"/api/import-jobs/{jobId}"
    });
}

// 5. Client polls status
[HttpGet("import-jobs/{id}")]
public async Task<IActionResult> GetStatus(Guid id)
{
    var job = await _db.ImportJobs.FindAsync(id);
    return Ok(new { job.Status, job.Progress, job.ErrorCount, job.CompletedAt });
}

// 6. Background worker processes in chunks
public class ImportWorker : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        await foreach (var message in _queue.ReadAsync(ct))
        {
            using var scope = _scopeFactory.CreateScope();
            var processor = scope.ServiceProvider.GetRequiredService<IImportProcessor>();
            await processor.ProcessInBatchesAsync(message.JobId, batchSize: 1000, ct);
        }
    }
}
```

---

## Q193. 10,000 requests/min for the same employee â€” reduce DB load

```csharp
// Implement IMemoryCache with short TTL for hot data
public async Task<Employee?> GetByIdAsync(int id, CancellationToken ct = default)
{
    var key = $"emp:{id}";
    return await _cache.GetOrCreateAsync(key, async entry =>
    {
        entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromSeconds(30); // Short TTL
        entry.SlidingExpiration = TimeSpan.FromSeconds(10);
        return await _repo.GetByIdAsync(id, ct);
    });
}

// For multi-instance: use Redis (IDistributedCache)
// Add Output Cache at API layer:
app.MapGet("/api/employees/{id}", GetEmployee)
    .CacheOutput(p => p.Expire(TimeSpan.FromSeconds(30)).SetVaryByRouteValue("id"));
```

**Result:** 10,000 requests/min â†’ 2 DB queries/min (one per 30s per employee). 9,998 served from cache.

---

## Q194. Employee department changes but API returns old department for 15 minutes

**Root Cause:** Cache TTL of 15 minutes, no invalidation on update.

**Fix: Invalidate on write**

```csharp
public async Task UpdateDepartmentAsync(int employeeId, int newDeptId)
{
    // 1. Update DB
    var employee = await _repo.GetByIdAsync(employeeId);
    employee.DepartmentId = newDeptId;
    await _repo.SaveChangesAsync();
    
    // 2. IMMEDIATELY invalidate all relevant caches
    await _cache.RemoveAsync($"emp:{employeeId}");
    await _cache.RemoveAsync($"dept-employees:{employee.OldDepartmentId}");
    await _cache.RemoveAsync($"dept-employees:{newDeptId}");
    
    // 3. For multi-instance: publish invalidation event via Redis pub/sub
    await _publisher.PublishAsync("cache:invalidate", $"emp:{employeeId}");
}
```

---

## Q195. Five instances each with IMemoryCache â€” inconsistent data

**Root Cause:** Each instance has its own in-process cache. Request 1 hits instance A (fresh data), Request 2 hits instance B (stale data).

**Fix:**
```csharp
// Remove IMemoryCache â†’ use IDistributedCache (Redis)
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = "redis-server:6379";
    options.InstanceName = "hrms:";
});

// All 5 instances now share the same Redis cache â†’ consistent data
// Invalidate once â†’ all instances get fresh data on next request
```

---

## Q196. Cache stampede â€” thousands of requests hit DB when cache expires

```csharp
// Prevention: SemaphoreSlim lock per cache key
private readonly ConcurrentDictionary<string, SemaphoreSlim> _locks = new();

public async Task<Employee?> GetByIdAsync(int id)
{
    var key = $"emp:{id}";
    
    // Fast path: cache hit
    if (_cache.TryGetValue(key, out Employee? emp)) return emp;
    
    // Slow path: one request populates, others wait
    var semaphore = _locks.GetOrAdd(key, _ => new SemaphoreSlim(1, 1));
    await semaphore.WaitAsync();
    try
    {
        // Double-check inside lock
        if (_cache.TryGetValue(key, out emp)) return emp;
        
        emp = await _repo.GetByIdAsync(id);
        _cache.Set(key, emp, TimeSpan.FromMinutes(30));
        return emp;
    }
    finally
    {
        semaphore.Release();
        _locks.TryRemove(key, out _);
    }
}

// Alternative: Polly Cache with retry on stampede
// Alternative: Add jitter to TTL so not all entries expire simultaneously
var ttl = TimeSpan.FromMinutes(30) + TimeSpan.FromSeconds(Random.Shared.Next(0, 300));
```

---

## Q197. Prevent cached data from one tenant/department leaking to another

```csharp
// ALWAYS include tenant/department/user scope in cache key
public async Task<Employee?> GetByIdAsync(int employeeId, HttpContext context)
{
    var tenantId = context.User.FindFirst("TenantId")?.Value;
    var deptId = context.User.FindFirst("DepartmentId")?.Value;
    var role = context.User.FindFirst(ClaimTypes.Role)?.Value;

    // Admins see all, dept users see only their dept
    var cacheKey = role == "Admin"
        ? $"emp:t{tenantId}:{employeeId}"
        : $"emp:t{tenantId}:d{deptId}:{employeeId}";

    return await _cache.GetOrCreateAsync(cacheKey, entry =>
    {
        entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30);
        return _repo.GetByIdAsync(employeeId);
    });
}
```

---

## Q198. Cache hit ratio is 95% but DB load is still high

**Investigation:**
1. **5% miss on a very high-volume endpoint is still significant.** 95% of 1M req/day = 50,000 DB hits/day
2. **Background jobs bypass cache** â€” scheduled tasks querying DB directly
3. **Cache on wrong layer** â€” caching the service result but not the slow DB query result
4. **Non-cacheable queries** â€” dynamic filters/sorts bypass cache
5. **Other services hitting same DB** â€” different applications on the same DB

**Fix:**
- Check DB query source â€” are hits coming from API or other processes?
- Add caching for the remaining uncacheable queries (or short TTL)
- Increase cache coverage or TTL for the 5% miss pattern

---

## Q199. Redis unavailable â€” fail or fall back to DB?

**Answer:** Fall back to DB with circuit breaker, but carefully.

```csharp
public async Task<Employee?> GetByIdAsync(int id, CancellationToken ct)
{
    try
    {
        var cached = await _redisCache.GetStringAsync($"emp:{id}", ct);
        if (cached != null) return JsonSerializer.Deserialize<Employee>(cached);
    }
    catch (Exception ex) when (ex is RedisConnectionException or OperationCanceledException)
    {
        // Redis down â€” log and fall through to DB
        _logger.LogWarning("Redis unavailable, falling back to database for employee {Id}", id);
        // Optionally: open circuit after N failures
    }

    // Fall through: query DB directly
    return await _repo.GetByIdAsync(id, ct);
}
```

**Trade-offs:**
- âœ… API remains available even when Redis is down
- âŒ DB load spikes to 100% â€” risk of DB becoming a bottleneck
- **Safeguard:** Use circuit breaker on Redis calls â€” after N failures, skip Redis entirely for X seconds rather than timing out on every request

---

## Q200. Cache a dashboard that changes every few seconds

**Strategy: Stale-while-revalidate**

```csharp
public class DashboardService
{
    private DashboardData? _cached;
    private DateTime _lastRefresh = DateTime.MinValue;
    private bool _isRefreshing = false;
    private readonly TimeSpan _freshFor = TimeSpan.FromSeconds(5);
    private readonly SemaphoreSlim _lock = new(1, 1);

    public async Task<DashboardData> GetDashboardAsync(CancellationToken ct)
    {
        var now = DateTime.UtcNow;

        // Serve stale data immediately if we have it
        if (_cached != null && now - _lastRefresh < TimeSpan.FromSeconds(30))
        {
            // Trigger background refresh if data is stale (but not expired)
            if (now - _lastRefresh > _freshFor && !_isRefreshing)
                _ = RefreshInBackgroundAsync(ct); // Fire and forget

            return _cached; // Return immediately (may be slightly stale)
        }

        // No data yet â€” must wait for first load
        return await RefreshAsync(ct);
    }

    private async Task<DashboardData> RefreshAsync(CancellationToken ct)
    {
        await _lock.WaitAsync(ct);
        try
        {
            _isRefreshing = true;
            _cached = await _repo.GetDashboardDataAsync(ct);
            _lastRefresh = DateTime.UtcNow;
            return _cached;
        }
        finally { _isRefreshing = false; _lock.Release(); }
    }

    private async Task RefreshInBackgroundAsync(CancellationToken ct)
    {
        try { await RefreshAsync(ct); }
        catch (Exception ex) { _logger.LogError(ex, "Background dashboard refresh failed"); }
    }
}
```


---



# Scenario-Based Questions Part 2 (Q201â€“240)

---

## Q201. Valid JWT but user accesses another department's data by changing the ID

**Root Cause:** Broken Object-Level Authorization (BOLA/IDOR). The API trusts the URL parameter without checking ownership.

**Fix:**
```csharp
// âŒ Vulnerable â€” no ownership check
[HttpGet("{id}")]
public async Task<IActionResult> Get(int id)
    => Ok(await _repo.GetByIdAsync(id)); // Any authenticated user can access any employee!

// âœ… Fixed â€” resource-level authorization
[HttpGet("{id}")]
[Authorize]
public async Task<IActionResult> Get(int id)
{
    var userDeptId = int.Parse(User.FindFirst("DepartmentId")!.Value);
    var userRole = User.FindFirst(ClaimTypes.Role)!.Value;
    
    var employee = await _repo.GetByIdAsync(id);
    if (employee == null) return NotFound();
    
    // Admins can see all; others only their department
    if (userRole != "Admin" && employee.DepartmentId != userDeptId)
        return Forbid();
    
    return Ok(_mapper.Map<EmployeeDto>(employee));
}

// Better: Use authorization policy + handler
[Authorize(Policy = "CanAccessEmployee")]
[HttpGet("{id}")]
public async Task<IActionResult> Get(int id) => Ok(await _service.GetAsync(id));

// Authorization handler checks department ownership:
protected override async Task HandleRequirementAsync(
    AuthorizationHandlerContext context, CanAccessEmployeeRequirement requirement)
{
    var userDeptId = context.User.FindFirst("DepartmentId")?.Value;
    var routeId = _httpContextAccessor.HttpContext?.GetRouteValue("id")?.ToString();
    var employee = await _repo.GetByIdAsync(int.Parse(routeId!));
    
    if (employee?.DepartmentId.ToString() == userDeptId || context.User.IsInRole("Admin"))
        context.Succeed(requirement);
}
```

---

## Q202. User logs out but JWT remains valid

**Strategy 1: Token blacklist (Redis)**
```csharp
[HttpPost("logout")]
[Authorize]
public async Task<IActionResult> Logout()
{
    var jti = User.FindFirst(JwtRegisteredClaimNames.Jti)!.Value;
    var exp = DateTimeOffset.FromUnixTimeSeconds(
        long.Parse(User.FindFirst(JwtRegisteredClaimNames.Exp)!.Value));
    var ttl = exp - DateTimeOffset.UtcNow;
    
    // Blacklist this specific token until it expires naturally
    await _redis.StringSetAsync($"blacklist:{jti}", "1", ttl);
    return NoContent();
}

// JWT validation middleware â€” check blacklist
context.Events.OnTokenValidated = async ctx =>
{
    var jti = ctx.Principal?.FindFirst(JwtRegisteredClaimNames.Jti)?.Value;
    if (jti != null && await redis.KeyExistsAsync($"blacklist:{jti}"))
    {
        ctx.Fail("Token has been revoked");
    }
};
```

**Strategy 2: Short-lived access tokens + refresh token invalidation**
- Access token: 15-minute lifetime (expires quickly after logout)
- Logout: revoke refresh token in DB (prevents renewal)
- User may use the 15-minute window â€” acceptable trade-off for most apps

---

## Q203. JWT validation works locally but fails in production

**Checklist:**
```csharp
// 1. Issuer mismatch
// Local: "Jwt:Issuer" = "https://localhost:5001"
// Production: "Jwt:Issuer" = "https://api.mycompany.com"
// Fix: Set ASPNETCORE_JWT__ISSUER env var in production

// 2. Signing key mismatch
// Local uses dev key in user secrets
// Production: key in Azure Key Vault / env var â€” is it the right one?

// 3. Clock skew â€” servers have different clocks
options.TokenValidationParameters.ClockSkew = TimeSpan.FromMinutes(5);

// 4. Audience mismatch â€” token issued for different audience
// Check token claims: decode at jwt.io â†’ inspect 'aud' claim

// 5. Algorithm mismatch (RS256 in prod, HS256 locally)
// Check: IssuerSigningKey type matches algorithm in token header

// Debug: decode token on jwt.io, compare claims vs validation parameters
_logger.LogError("Token validation failed. Issuer: {Issuer}, Expected: {Expected}",
    jwtToken.Issuer, options.TokenValidationParameters.ValidIssuer);
```

---

## Q204. API works in Postman but fails from Angular with CORS error

**Root causes and fixes:**
```csharp
// 1. Missing CORS configuration
builder.Services.AddCors(options =>
{
    options.AddPolicy("Angular", policy =>
    {
        policy.WithOrigins("https://hr.mycompany.com")  // Exact origin (no trailing slash!)
              .WithMethods("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS")
              .WithHeaders("Content-Type", "Authorization", "X-Correlation-ID")
              .AllowCredentials(); // Required for cookies/auth headers
    });
});

// 2. CORS middleware must be BEFORE UseAuthentication
app.UseCors("Angular");        // â† First
app.UseAuthentication();       // â† After
app.UseAuthorization();

// 3. WithOrigins("*") + AllowCredentials() is not allowed
// Fix: Specify exact origin when using AllowCredentials

// 4. Check preflight OPTIONS response
// Postman doesn't send preflight, browser does
// Ensure OPTIONS requests return 204 with correct headers

// Debug: Browser DevTools â†’ Network â†’ Failed request â†’ check response headers
// Look for: Access-Control-Allow-Origin, Access-Control-Allow-Headers
```

---

## Q205. Employee role + department-scoped salary access

```csharp
// Policy-based + resource-based authorization
public class DepartmentSalaryRequirement : IAuthorizationRequirement { }

public class DepartmentSalaryHandler : AuthorizationHandler<DepartmentSalaryRequirement>
{
    private readonly IHttpContextAccessor _accessor;
    private readonly IEmployeeRepository _repo;

    protected override async Task HandleRequirementAsync(
        AuthorizationHandlerContext context, DepartmentSalaryRequirement requirement)
    {
        // Must have Employee role
        if (!context.User.IsInRole("Employee"))
        {
            context.Fail();
            return;
        }

        var userDeptId = context.User.FindFirst("DepartmentId")?.Value;
        var routeId = _accessor.HttpContext?.GetRouteValue("id")?.ToString();
        
        if (routeId == null || userDeptId == null)
        {
            context.Fail();
            return;
        }

        var employee = await _repo.GetByIdAsync(int.Parse(routeId));
        
        // Can access salary only for employees in their own department
        if (employee?.DepartmentId.ToString() == userDeptId)
            context.Succeed(requirement);
        else
            context.Fail();
    }
}

// Registration
builder.Services.AddAuthorization(options =>
    options.AddPolicy("DeptSalaryAccess", p =>
        p.Requirements.Add(new DepartmentSalaryRequirement())));

// Controller
[Authorize(Policy = "DeptSalaryAccess")]
[HttpGet("{id}/salary")]
public IActionResult GetSalary(int id) { }
```

---

## Q206. Migrate API credentials from appsettings.json to safer storage

```csharp
// Step 1: Development â†’ User Secrets
dotnet user-secrets init
dotnet user-secrets set "ExternalApi:Key" "dev-key-here"

// Step 2: Production â†’ Azure Key Vault
builder.Configuration.AddAzureKeyVault(
    new Uri(builder.Configuration["KeyVault:Uri"]!),
    new DefaultAzureCredential()); // Uses Managed Identity in Azure

// Step 3: CI/CD â†’ Pipeline secrets (GitHub Actions)
// In workflow YAML:
// env:
//   ConnectionStrings__Default: ${{ secrets.DB_CONNECTION_STRING }}

// Step 4: Kubernetes â†’ K8s Secrets (encrypted at rest)
// kubectl create secret generic hrms-secrets --from-literal=api-key=xyz

// Step 5: Remove from appsettings.json and add to .gitignore
// Scan git history for leaked secrets:
// git log --all --full-history --grep="apikey"

// Use placeholder in appsettings.json
{
  "ExternalApi": {
    "Key": "" // Populated from environment variable at runtime
  }
}
```

---

## Q207. File upload endpoint accepting Excel â€” security hardening

```csharp
[HttpPost("upload")]
[Authorize]
[RequestSizeLimit(10 * 1024 * 1024)] // 10MB limit at framework level
public async Task<IActionResult> Upload(IFormFile file, CancellationToken ct)
{
    // 1. File size
    if (file.Length == 0) return BadRequest("Empty file");
    if (file.Length > 10 * 1024 * 1024) return BadRequest("File exceeds 10MB limit");

    // 2. Extension whitelist
    var allowedExtensions = new[] { ".xlsx", ".xls" };
    var extension = Path.GetExtension(file.FileName).ToLowerInvariant();
    if (!allowedExtensions.Contains(extension))
        return BadRequest($"Only Excel files are allowed");

    // 3. MIME type
    var allowedMimes = new[] { 
        "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
        "application/vnd.ms-excel" 
    };
    if (!allowedMimes.Contains(file.ContentType))
        return BadRequest("Invalid content type");

    // 4. Magic bytes (file signature)
    await using var stream = file.OpenReadStream();
    var magic = new byte[4];
    await stream.ReadAsync(magic, 0, 4, ct);
    var isValidExcel = (magic[0] == 0x50 && magic[1] == 0x4B); // PK header (XLSX = ZIP)
    if (!isValidExcel) return BadRequest("File content does not match expected format");

    // 5. Safe filename â€” NEVER use user-provided filename
    var safeFilename = $"{Guid.NewGuid()}{extension}";
    var uploadPath = Path.Combine(_env.ContentRootPath, "uploads", safeFilename);
    // 6. Store OUTSIDE wwwroot
    stream.Position = 0;
    await using var fs = File.Create(uploadPath);
    await stream.CopyToAsync(fs, ct);

    // 7. Virus scan (if available)
    // await _antiVirus.ScanAsync(uploadPath, ct);

    return Accepted(new { filename = safeFilename });
}
```

---

## Q208. Prevent duplicate payment/registration from client retries

```csharp
// Idempotency key pattern
[HttpPost("employees")]
public async Task<IActionResult> Create(
    [FromHeader(Name = "Idempotency-Key")] string? idempotencyKey,
    CreateEmployeeDto dto)
{
    if (string.IsNullOrEmpty(idempotencyKey))
        return BadRequest("Idempotency-Key header is required");

    // Check if this request was already processed
    var resultKey = $"idem:{idempotencyKey}";
    var cached = await _cache.GetStringAsync(resultKey);
    if (cached != null)
    {
        // Return exact same response as original
        var cachedResult = JsonSerializer.Deserialize<Employee>(cached);
        return CreatedAtAction(nameof(Get), new { id = cachedResult!.Id }, cachedResult);
    }

    // Process the request
    var employee = await _service.CreateAsync(dto);

    // Store result for 24 hours â€” same key returns same result
    await _cache.SetStringAsync(resultKey, JsonSerializer.Serialize(employee),
        new DistributedCacheEntryOptions
        {
            AbsoluteExpirationRelativeToNow = TimeSpan.FromHours(24)
        });

    return CreatedAtAction(nameof(Get), new { id = employee.Id }, employee);
}
```

---

## Q209. Refresh token has been stolen â€” limit damage

**Immediate response:**
```csharp
// Detection: refresh token reuse (rotation violation)
// If stolen token is used â†’ system detects reuse â†’ revoke ENTIRE family

// 1. Revoke all refresh tokens for the user
await _db.RefreshTokens
    .Where(t => t.UserId == compromisedUserId)
    .ExecuteUpdateAsync(t => t.SetProperty(x => x.IsRevoked, true));

// 2. Increment SecurityStamp â€” invalidates all existing JWTs
await _userManager.UpdateSecurityStampAsync(user);

// 3. Force re-authentication on all devices
// 4. Notify user via email about suspicious activity
// 5. Audit log: which endpoints were accessed with the stolen token?
// 6. If possible: identify IP of stolen token usage vs legitimate usage

// Prevention:
// - Store only hashed refresh token in DB (if token DB is breached, tokens are worthless)
var hashedToken = SHA256.HashData(Encoding.UTF8.GetBytes(rawToken));
```

---

## Q210. Per-user/IP/tenant rate limiting instead of global

```csharp
builder.Services.AddRateLimiter(options =>
{
    // Per-user rate limit
    options.AddPolicy("per-user", context =>
    {
        var userId = context.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        return userId != null
            ? RateLimitPartition.GetFixedWindowLimiter(userId, _ => new()
            {
                Window = TimeSpan.FromMinutes(1),
                PermitLimit = 100 // 100 req/min per user
            })
            : RateLimitPartition.GetNoLimiter("anonymous");
    });

    // Per-IP rate limit (for unauthenticated endpoints)
    options.AddPolicy("per-ip", context =>
    {
        var ip = context.Connection.RemoteIpAddress?.ToString() ?? "unknown";
        return RateLimitPartition.GetSlidingWindowLimiter(ip, _ => new()
        {
            Window = TimeSpan.FromMinutes(1),
            SegmentsPerWindow = 6,
            PermitLimit = 30 // 30 req/min per IP
        });
    });

    // Per-tenant
    options.AddPolicy("per-tenant", context =>
    {
        var tenantId = context.User.FindFirst("TenantId")?.Value ?? "unknown";
        return RateLimitPartition.GetFixedWindowLimiter(tenantId, _ => new()
        {
            Window = TimeSpan.FromMinutes(1),
            PermitLimit = 1000 // Higher limit for tenant
        });
    });

    options.OnRejected = async (ctx, ct) =>
    {
        ctx.HttpContext.Response.StatusCode = 429;
        if (ctx.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retry))
            ctx.HttpContext.Response.Headers.RetryAfter = retry.TotalSeconds.ToString();
        await ctx.HttpContext.Response.WriteAsJsonAsync(
            new { error = "Rate limit exceeded" }, ct);
    };
});

[HttpPost("login")]
[EnableRateLimiting("per-ip")] // Login: IP-based to prevent brute force
public IActionResult Login(LoginDto dto) { }

[HttpGet("employees")]
[EnableRateLimiting("per-user")] // API: user-based
public IActionResult GetEmployees() { }
```

---

## Q211. Client sends POST /employees twice â€” design idempotency

```csharp
// Client sends: POST /api/employees
// Headers: Idempotency-Key: client-generated-uuid-per-request-intent

public async Task<Employee> CreateEmployeeIdempotentAsync(
    string idempotencyKey, CreateEmployeeDto dto, CancellationToken ct)
{
    // 1. Check if already processed (in Redis or DB)
    var existingResult = await _db.IdempotencyRecords
        .FirstOrDefaultAsync(r => r.Key == idempotencyKey, ct);

    if (existingResult != null)
    {
        // Return previously created employee
        return await _db.Employees.FindAsync(existingResult.EntityId, ct)
            ?? throw new InvalidOperationException("Inconsistent idempotency state");
    }

    // 2. Process
    var employee = new Employee { Name = dto.Name, Email = dto.Email };
    
    // 3. Save employee + idempotency record in ONE transaction
    await using var transaction = await _db.Database.BeginTransactionAsync(ct);
    try
    {
        _db.Employees.Add(employee);
        _db.IdempotencyRecords.Add(new IdempotencyRecord
        {
            Key = idempotencyKey,
            EntityId = employee.Id,
            CreatedAt = DateTime.UtcNow,
            ExpiresAt = DateTime.UtcNow.AddHours(24)
        });
        await _db.SaveChangesAsync(ct);
        await transaction.CommitAsync(ct);
    }
    catch
    {
        await transaction.RollbackAsync(ct);
        throw;
    }

    return employee;
}
```

---

## Q212. Two HR admins update same employee simultaneously

**Solution: Optimistic concurrency with ETag / RowVersion**

```csharp
// Entity with concurrency token
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; }
    [Timestamp] // SQL Server ROWVERSION â€” auto-increments on every update
    public byte[] RowVersion { get; set; }
}

// Update with concurrency check
[HttpPut("{id}")]
public async Task<IActionResult> Update(int id, UpdateEmployeeDto dto)
{
    var employee = await _context.Employees.FindAsync(id);
    if (employee == null) return NotFound();
    
    // Client sends back the RowVersion they received
    if (!dto.RowVersion.SequenceEqual(employee.RowVersion))
        return Conflict(new ProblemDetails
        {
            Status = 409,
            Detail = "Record modified by another user. Please reload and retry."
        });
    
    employee.Name = dto.Name;
    employee.Email = dto.Email;
    // EF Core sets RowVersion via original value tracking
    
    try
    {
        await _context.SaveChangesAsync();
        return NoContent();
    }
    catch (DbUpdateConcurrencyException)
    {
        return Conflict(new ProblemDetails { Detail = "Concurrent update conflict" });
    }
}
```

---

## Q213. Support mobile clients on v1 while web moves to v2

```csharp
// Strategy: URL-based versioning (most explicit)
// V1 endpoints remain unchanged for mobile
// V2 adds breaking changes for web

// Deprecation headers on V1
[ApiVersion("1.0", Deprecated = true)]
[Route("api/v{version:apiVersion}/employees")]
public class EmployeesV1Controller : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        Response.Headers.Append("Sunset", "Sat, 01 Jan 2027 00:00:00 GMT");
        Response.Headers.Append("Deprecation", "true");
        Response.Headers.Append("Link", "</api/v2/employees>; rel=\"successor-version\"");
        
        // Return V1 format
        return Ok(employees.Select(e => new { e.Id, e.Name }));
    }
}

[ApiVersion("2.0")]
[Route("api/v{version:apiVersion}/employees")]
public class EmployeesV2Controller : ControllerBase
{
    [HttpGet]
    public IActionResult Get()
    {
        // Return V2 format (breaking change â€” restructured response)
        return Ok(employees.Select(e => new { e.Id, e.FullName, e.Department }));
    }
}

// Timeline:
// Week 1: Deploy V2, send Sunset header on V1
// Month 3: Email mobile team with migration guide  
// Month 6: Remove V1 (or redirect with 301)
```

---

## Q214. Endpoint returns 50,000 records â€” efficient filtering, sorting, paging

```csharp
[HttpGet]
public async Task<ActionResult<PagedResult<EmployeeDto>>> GetEmployees(
    [FromQuery] EmployeeQueryParams query, CancellationToken ct)
{
    // Validate
    if (query.PageSize > 100) query.PageSize = 100;
    if (query.Page < 1) query.Page = 1;

    // Build query â€” all filtering done in SQL, not in memory
    IQueryable<Employee> q = _context.Employees.AsNoTracking();

    if (!string.IsNullOrEmpty(query.Search))
        q = q.Where(e => EF.Functions.Like(e.Name, $"%{query.Search}%"));

    if (query.DepartmentId.HasValue)
        q = q.Where(e => e.DepartmentId == query.DepartmentId);

    if (query.MinSalary.HasValue)
        q = q.Where(e => e.Salary >= query.MinSalary);

    // Sort
    q = query.SortBy switch
    {
        "salary" => query.Desc ? q.OrderByDescending(e => e.Salary) : q.OrderBy(e => e.Salary),
        "name"   => query.Desc ? q.OrderByDescending(e => e.Name) : q.OrderBy(e => e.Name),
        _        => q.OrderBy(e => e.Id)
    };

    // Count only filtered total
    var total = await q.CountAsync(ct);

    // Project + Paginate in ONE query
    var items = await q
        .Skip((query.Page - 1) * query.PageSize)
        .Take(query.PageSize)
        .Select(e => new EmployeeDto    // Projection â€” only needed columns fetched from DB
        {
            Id = e.Id,
            Name = e.Name,
            Department = e.Department.Name  // JOIN happens in SQL
        })
        .ToListAsync(ct);

    return Ok(new PagedResult<EmployeeDto>
    {
        Items = items,
        Total = total,
        Page = query.Page,
        PageSize = query.PageSize,
        TotalPages = (int)Math.Ceiling((double)total / query.PageSize)
    });
}
```

---

## Q215. Export takes several minutes â€” background job or keep connection open?

**Answer:** Always move to a background job. Never keep HTTP connections open for minutes.

```csharp
// âŒ Keep connection open â€” gateway timeout, no progress visibility
[HttpGet("export")]
public async Task<FileResult> Export() { /* 5 minute operation */ }

// âœ… Background job pattern
// Step 1: Accept request, return job ID immediately
[HttpPost("exports")]
public async Task<IActionResult> StartExport(ExportRequest request)
{
    var jobId = Guid.NewGuid();
    await _db.ExportJobs.AddAsync(new ExportJob { Id = jobId, Status = "Queued" });
    await _db.SaveChangesAsync();
    await _queue.EnqueueAsync(new ExportJobMessage { JobId = jobId, Request = request });

    return Accepted(new { JobId = jobId, StatusUrl = $"/api/exports/{jobId}" });
}

// Step 2: Background worker processes asynchronously
public class ExportWorker : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        await foreach (var message in _queue.ReadAsync(ct))
        {
            using var scope = _scopeFactory.CreateScope();
            var processor = scope.ServiceProvider.GetRequiredService<IExportProcessor>();
            await processor.ProcessAsync(message.JobId, ct);
        }
    }
}

// Step 3: Client polls for status and downloads when ready
[HttpGet("exports/{id}")]
public async Task<IActionResult> GetStatus(Guid id)
{
    var job = await _db.ExportJobs.FindAsync(id);
    if (job?.Status == "Completed")
        return Ok(new { Status = "Completed", DownloadUrl = $"/api/exports/{id}/download" });
    return Ok(new { Status = job?.Status, Progress = job?.Progress });
}
```

---

## Q216. Downstream service returns 429 or 503 intermittently

```csharp
// Polly resilience policies
builder.Services.AddHttpClient<IPayrollClient, PayrollClient>()
    .AddResilienceHandler("payroll-pipeline", pipeline =>
    {
        // Retry: 429 and 503 are retriable; 400 and 404 are not
        pipeline.AddRetry(new HttpRetryStrategyOptions
        {
            MaxRetryAttempts = 3,
            BackoffType = DelayBackoffType.Exponential,
            UseJitter = true,
            Delay = TimeSpan.FromSeconds(2),
            ShouldHandle = args => args.Outcome switch
            {
                { Exception: HttpRequestException } => PredicateResult.True(),
                { Result.StatusCode: HttpStatusCode.TooManyRequests } => PredicateResult.True(),
                { Result.StatusCode: HttpStatusCode.ServiceUnavailable } => PredicateResult.True(),
                _ => PredicateResult.False()
            }
        });

        // Circuit breaker: open after 5 failures in 30 seconds
        pipeline.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
        {
            FailureRatio = 0.5,
            SamplingDuration = TimeSpan.FromSeconds(30),
            MinimumThroughput = 5,
            BreakDuration = TimeSpan.FromSeconds(30)
        });
    });

// If 429: respect Retry-After header
if (response.StatusCode == HttpStatusCode.TooManyRequests)
{
    var retryAfter = response.Headers.RetryAfter?.Delta ?? TimeSpan.FromSeconds(5);
    _logger.LogWarning("Rate limited by payroll service. Retry after {Seconds}s", retryAfter.TotalSeconds);
    return DegradedResponse(); // Return cached or partial data
}
```

---

## Q217. API returns employee info from two services, one unavailable

```csharp
// Pattern: graceful partial failure
public async Task<EmployeeDashboardDto> GetDashboardAsync(int empId, CancellationToken ct)
{
    var employeeTask = SafeCallAsync(() => _employeeService.GetAsync(empId, ct), "Employee");
    var payrollTask = SafeCallAsync(() => _payrollService.GetAsync(empId, ct), "Payroll");

    await Task.WhenAll(employeeTask, payrollTask);

    var employee = await employeeTask;
    var payroll = await payrollTask; // May be null if payroll service was down

    if (employee == null)
        throw new ServiceUnavailableException("Core employee data unavailable");

    return new EmployeeDashboardDto
    {
        Employee = employee,
        Payroll = payroll, // Null if service down
        PayrollAvailable = payroll != null,
        PayrollMessage = payroll == null ? "Payroll data temporarily unavailable" : null
    };
}

private async Task<T?> SafeCallAsync<T>(Func<Task<T>> call, string serviceName)
{
    try { return await call(); }
    catch (Exception ex)
    {
        _logger.LogWarning(ex, "{Service} service unavailable for dashboard", serviceName);
        return default;
    }
}
```

---

## Q218. API creates employee but fails to publish event â€” ensuring consistency

**Solution: Outbox pattern**

```csharp
public async Task<Employee> CreateEmployeeAsync(CreateEmployeeDto dto, CancellationToken ct)
{
    var employee = new Employee { Name = dto.Name, Email = dto.Email };
    var outboxMessage = new OutboxMessage
    {
        Id = Guid.NewGuid(),
        EventType = "EmployeeCreated",
        Payload = JsonSerializer.Serialize(new EmployeeCreatedEvent(employee.Id, employee.Email)),
        CreatedAt = DateTime.UtcNow
    };

    // SAME TRANSACTION â€” both succeed or both fail
    await using var transaction = await _context.Database.BeginTransactionAsync(ct);
    _context.Employees.Add(employee);
    _context.OutboxMessages.Add(outboxMessage);
    await _context.SaveChangesAsync(ct);
    await transaction.CommitAsync(ct);

    // Event publishing is handled by a SEPARATE background process
    // that reads unpublished outbox messages and publishes them
    return employee;
}

// Background outbox publisher
public class OutboxPublisher : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            using var scope = _scopeFactory.CreateScope();
            var db = scope.ServiceProvider.GetRequiredService<HrDbContext>();
            var bus = scope.ServiceProvider.GetRequiredService<IMessageBus>();

            var pending = await db.OutboxMessages
                .Where(m => m.ProcessedAt == null)
                .OrderBy(m => m.CreatedAt)
                .Take(50)
                .ToListAsync(ct);

            foreach (var message in pending)
            {
                await bus.PublishAsync(message.EventType, message.Payload, ct);
                message.ProcessedAt = DateTime.UtcNow;
            }
            await db.SaveChangesAsync(ct);
            await Task.Delay(5000, ct);
        }
    }
}
```

---

## Q219. API returns 200 even when business operation fails

**Fix:** Map business failures to correct HTTP status codes.

```csharp
// âŒ Wrong â€” hides business failure in a 200 response
[HttpPost]
public async Task<IActionResult> Create(CreateEmployeeDto dto)
{
    var result = await _service.CreateAsync(dto);
    return Ok(new { Success = result.IsSuccess, Error = result.Error }); // 200 even on failure!
}

// âœ… Correct â€” HTTP status reflects operation outcome
[HttpPost]
public async Task<IActionResult> Create(CreateEmployeeDto dto)
{
    try
    {
        var employee = await _service.CreateAsync(dto);
        return CreatedAtAction(nameof(Get), new { id = employee.Id }, employee); // 201
    }
    catch (ValidationException ex)
    {
        return UnprocessableEntity(new ValidationProblemDetails(ex.Errors)); // 422
    }
    catch (ConflictException ex)
    {
        return Conflict(new ProblemDetails { Detail = ex.Message }); // 409
    }
    catch (NotFoundException ex)
    {
        return NotFound(new ProblemDetails { Detail = ex.Message }); // 404
    }
    // 500 handled by global exception middleware
}
```

---

## Q220. Client sends malformed JSON or unsupported content type

```csharp
// With [ApiController] â€” framework handles this automatically
// Malformed JSON â†’ 400 Bad Request with details
// Unsupported Content-Type â†’ 415 Unsupported Media Type

// Customize the error response
builder.Services.AddControllers()
    .ConfigureApiBehaviorOptions(options =>
    {
        options.InvalidModelStateResponseFactory = context =>
        {
            var errors = context.ModelState
                .Where(e => e.Value?.Errors.Count > 0)
                .ToDictionary(
                    e => e.Key,
                    e => e.Value!.Errors.Select(err => err.ErrorMessage).ToArray()
                );

            return new UnprocessableEntityObjectResult(new ValidationProblemDetails
            {
                Errors = errors,
                Title = "Validation failed",
                Detail = "One or more fields have invalid values. See 'errors' for details.",
                Status = 422
            });
        };
    });

// For JSON parse errors â€” global handler
app.UseExceptionHandler(errorApp =>
{
    errorApp.Run(async context =>
    {
        var ex = context.Features.Get<IExceptionHandlerFeature>()?.Error;
        if (ex is JsonException)
        {
            context.Response.StatusCode = 400;
            await context.Response.WriteAsJsonAsync(new ProblemDetails
            {
                Status = 400,
                Title = "Invalid JSON",
                Detail = "Request body contains invalid JSON. Check syntax and data types."
            });
        }
    });
});
```

---

## Q221. Upload Excel file with 200,000 employee records â€” complete design

```
DESIGN:
1. Upload â†’ Save to blob storage (Azure Blob / S3)
2. Return job ID immediately (202 Accepted)
3. Background worker:
   a. Download file from blob
   b. Parse Excel row by row (not all in memory â€” use ClosedXML or EPPlus streaming)
   c. Validate batch of 1,000 rows
   d. Bulk insert valid rows (SqlBulkCopy â€” fastest)
   e. Collect invalid rows with row numbers and error details
   f. Update job status/progress in DB
4. Client polls /api/jobs/{id} for status
5. When complete: provide download URL for error report
```

```csharp
// Streaming Excel parsing (low memory)
public async IAsyncEnumerable<EmployeeRow> ParseExcelAsync(Stream fileStream)
{
    using var workbook = new XLWorkbook(fileStream);
    var sheet = workbook.Worksheet(1);

    foreach (var row in sheet.RowsUsed().Skip(1)) // Skip header
    {
        yield return new EmployeeRow
        {
            RowNumber = row.RowNumber(),
            Name = row.Cell(1).GetString(),
            Email = row.Cell(2).GetString(),
            Department = row.Cell(3).GetString()
        };
    }
}

// Batch insert
public async Task ProcessBatchAsync(IEnumerable<EmployeeRow> rows, CancellationToken ct)
{
    var (valid, invalid) = await ValidateAndSeparateAsync(rows, ct);
    
    if (valid.Any())
        await BulkInsertAsync(valid, ct); // SqlBulkCopy
    
    if (invalid.Any())
        await SaveErrorsAsync(invalid, ct); // Store for error report
}
```

---

## Q222. Import 500,000 rows within strict time limit â€” which technique?

**Benchmark (approximate for 500K rows):**
| Technique | Time | Notes |
|-----------|------|-------|
| EF Core `Add()` individually | ~10 min | Terrible â€” 500K round trips |
| EF Core `AddRange()` | ~5 min | Better but EF overhead |
| Dapper bulk | ~2 min | Better control |
| `SqlBulkCopy` | **~15-30 sec** | Minimal round trips, direct SQL |
| Table-Valued Parameter | ~2 min | Good for <50K |
| Stored Procedure | Varies | If existing SP |

**My choice: `SqlBulkCopy` + DataTable**

```csharp
public async Task BulkInsertAsync(IEnumerable<Employee> employees, CancellationToken ct)
{
    var table = new DataTable();
    table.Columns.Add("Name", typeof(string));
    table.Columns.Add("Email", typeof(string));
    table.Columns.Add("DepartmentId", typeof(int));
    table.Columns.Add("CreatedAt", typeof(DateTime));

    foreach (var emp in employees)
    {
        table.Rows.Add(emp.Name, emp.Email, emp.DepartmentId, DateTime.UtcNow);
    }

    await using var conn = new SqlConnection(_connectionString);
    await conn.OpenAsync(ct);

    using var bulkCopy = new SqlBulkCopy(conn)
    {
        DestinationTableName = "Employees",
        BatchSize = 5000,          // Send 5000 rows per batch
        BulkCopyTimeout = 300      // 5-minute timeout
    };

    bulkCopy.ColumnMappings.Add("Name", "Name");
    bulkCopy.ColumnMappings.Add("Email", "Email");
    bulkCopy.ColumnMappings.Add("DepartmentId", "DepartmentId");
    bulkCopy.ColumnMappings.Add("CreatedAt", "CreatedAt");

    await bulkCopy.WriteToServerAsync(table, ct);
}
```

---

## Q223. Bulk import fails halfway â€” transaction strategy

**Options:**

```csharp
// Option 1: One large transaction â€” all or nothing
// âŒ Risks: lock escalation, timeout, large rollback log

// Option 2: Batch transactions (RECOMMENDED)
public async Task ImportInBatchesAsync(IEnumerable<EmployeeRow> rows, Guid jobId)
{
    var batches = rows.Chunk(1000); // Process 1000 rows at a time

    foreach (var batch in batches)
    {
        await using var tx = await _db.Database.BeginTransactionAsync();
        try
        {
            var valid = await ValidateAsync(batch);
            await BulkInsertAsync(valid);
            
            // Update checkpoint
            await UpdateJobProgressAsync(jobId, batch.Last().RowNumber);
            
            await _db.SaveChangesAsync();
            await tx.CommitAsync(); // Commit this batch only
        }
        catch (Exception ex)
        {
            await tx.RollbackAsync(); // Only this batch rolls back
            await LogBatchErrorAsync(jobId, batch, ex);
            // Continue with next batch or abort depending on policy
        }
    }
}

// Option 3: Resumable â€” store last processed row in DB checkpoint
var checkpoint = await GetLastCheckpointAsync(jobId);
var remainingRows = rows.Where(r => r.RowNumber > checkpoint.LastProcessedRow);
```

---

## Q224. Duplicate employee IDs in file and DB â€” validate efficiently

```csharp
public async Task<(List<EmployeeRow> Valid, List<EmployeeError> Errors)> ValidateAsync(
    List<EmployeeRow> rows)
{
    var valid = new List<EmployeeRow>();
    var errors = new List<EmployeeError>();

    // 1. In-file duplicates (O(n) â€” check within the batch)
    var emailsInFile = new HashSet<string>(StringComparer.OrdinalIgnoreCase);
    var duplicatesInFile = new HashSet<string>(StringComparer.OrdinalIgnoreCase);

    foreach (var row in rows)
    {
        if (!emailsInFile.Add(row.Email))
            duplicatesInFile.Add(row.Email);
    }

    // 2. DB duplicates â€” ONE query, not one per row
    var emailsToCheck = rows.Select(r => r.Email).Distinct().ToList();
    var existingEmails = await _context.Employees
        .Where(e => emailsToCheck.Contains(e.Email))
        .Select(e => e.Email.ToLower())
        .ToHashSetAsync(); // Single DB round trip

    // 3. Separate valid vs invalid
    foreach (var row in rows)
    {
        if (duplicatesInFile.Contains(row.Email))
            errors.Add(new EmployeeError(row.RowNumber, "Duplicate email in file"));
        else if (existingEmails.Contains(row.Email.ToLower()))
            errors.Add(new EmployeeError(row.RowNumber, "Employee already exists in database"));
        else if (string.IsNullOrEmpty(row.Name))
            errors.Add(new EmployeeError(row.RowNumber, "Name is required"));
        else
            valid.Add(row);
    }

    return (valid, errors);
}
```

---

## Q225. Bulk insert works in dev but times out in production

**Investigation checklist:**
```
1. Data volume: Dev has 1,000 rows; Prod has 500,000 rows â†’ scale issue
2. Indexes: Are there indexes that need updating during insert?
   â†’ Disable non-clustered indexes before import, rebuild after
3. Constraints: FK checks, unique constraints slow bulk insert
   â†’ Check WITH (TABLOCK) hint for SqlBulkCopy
4. Network: Dev is local; Prod goes over network â†’ latency
5. Transaction log: Is transaction log full? â†’ auto-growth pauses
6. Locking: Are other processes locking the table during import?
   â†’ Run import during off-peak hours
7. Statistics: Old statistics causing bad query plans

-- Before increasing timeout, investigate root cause:
SET STATISTICS TIME ON
-- Run the problematic batch and check CPU vs elapsed time
-- If elapsed >> CPU â†’ waiting (locking, I/O, network)
-- If elapsed â‰ˆ CPU â†’ compute bound (large batches, constraints)
```

---

## Q226. Excel has invalid rows among valid ones â€” row-level error reporting

```csharp
public class ImportResult
{
    public int TotalRows { get; set; }
    public int SuccessCount { get; set; }
    public int ErrorCount { get; set; }
    public List<RowError> Errors { get; set; } = new();
}

public class RowError
{
    public int RowNumber { get; set; }
    public string EmployeeIdentifier { get; set; } // Name or email for clarity
    public List<string> Messages { get; set; } = new();
}

public async Task<ImportResult> ProcessAndReportAsync(Stream excelStream)
{
    var result = new ImportResult();
    var validRows = new List<EmployeeRow>();

    await foreach (var row in ParseExcelStreamAsync(excelStream))
    {
        result.TotalRows++;
        var rowErrors = ValidateRow(row); // Validate ALL rules for this row
        
        if (rowErrors.Any())
        {
            result.Errors.Add(new RowError
            {
                RowNumber = row.RowNumber,
                EmployeeIdentifier = row.Email ?? row.Name,
                Messages = rowErrors
            });
        }
        else
        {
            validRows.Add(row);
        }
    }

    // Bulk insert only valid rows â€” ONE DB round trip for all valid
    if (validRows.Any())
        await BulkInsertAsync(validRows);
    
    result.SuccessCount = validRows.Count;
    result.ErrorCount = result.Errors.Count;
    return result;
}
```

---

## Q227. Background import interrupted by app restart â€” durable processing

```csharp
// 1. Job status tracking in DB
public class ImportJob
{
    public Guid Id { get; set; }
    public string Status { get; set; } // Queued, Processing, Completed, Failed
    public int LastProcessedRow { get; set; } // Checkpoint
    public int TotalRows { get; set; }
    public int ProcessedRows { get; set; }
    public int ErrorCount { get; set; }
    public string? ErrorReportPath { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? CompletedAt { get; set; }
    public int RetryCount { get; set; }
    public string? LastError { get; set; }
}

// 2. On startup â€” resume interrupted jobs
public class ImportWorker : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        // Resume any interrupted jobs from previous run
        await ResumeInterruptedJobsAsync(ct);
        
        // Process new jobs from queue
        await foreach (var message in _queue.ReadAsync(ct))
        {
            await ProcessWithRetryAsync(message.JobId, ct);
        }
    }

    private async Task ResumeInterruptedJobsAsync(CancellationToken ct)
    {
        var interrupted = await _db.ImportJobs
            .Where(j => j.Status == "Processing") // Was processing when app crashed
            .ToListAsync(ct);

        foreach (var job in interrupted)
        {
            job.Status = "Queued"; // Re-queue for processing
            _logger.LogWarning("Resuming interrupted import job {JobId} from row {Row}",
                job.Id, job.LastProcessedRow);
        }
        await _db.SaveChangesAsync(ct);
    }

    private async Task ProcessWithRetryAsync(Guid jobId, CancellationToken ct)
    {
        const int maxRetries = 3;
        var job = await _db.ImportJobs.FindAsync(jobId);
        
        while (job!.RetryCount < maxRetries)
        {
            try
            {
                await ProcessJobAsync(job, ct);
                return;
            }
            catch (Exception ex)
            {
                job.RetryCount++;
                job.LastError = ex.Message;
                if (job.RetryCount >= maxRetries) job.Status = "Failed";
                await _db.SaveChangesAsync(ct);
                await Task.Delay(TimeSpan.FromSeconds(Math.Pow(2, job.RetryCount)), ct);
            }
        }
    }
}
```

---

## Q228. Upload file to blob storage and save metadata in DB â€” consistency

**Problem:** File uploaded to Azure Blob â†’ DB write fails â†’ orphan blob (or vice versa).

```csharp
// Pattern: Save DB record first (Pending), then upload, then mark Complete
public async Task<FileRecord> UploadFileAsync(IFormFile file, CancellationToken ct)
{
    var fileId = Guid.NewGuid();
    var blobName = $"{fileId}/{file.FileName}";

    // 1. Save metadata in DB with "Pending" status
    var record = new FileRecord
    {
        Id = fileId,
        OriginalName = file.FileName,
        BlobPath = blobName,
        Status = "Pending",
        SizeBytes = file.Length,
        CreatedAt = DateTime.UtcNow
    };
    _db.FileRecords.Add(record);
    await _db.SaveChangesAsync(ct);

    try
    {
        // 2. Upload to blob
        await _blobStorage.UploadAsync(blobName, file.OpenReadStream(), ct);

        // 3. Mark as complete
        record.Status = "Active";
        await _db.SaveChangesAsync(ct);
        return record;
    }
    catch (Exception ex)
    {
        // 4. If blob upload fails â€” mark record as Failed (or delete it)
        record.Status = "Failed";
        record.ErrorMessage = ex.Message;
        await _db.SaveChangesAsync(ct);

        // Optional: cleanup partial blob upload
        try { await _blobStorage.DeleteAsync(blobName, ct); } catch { /* best effort */ }
        throw;
    }
}

// Background cleanup: delete Pending records older than 1 hour (stale uploads)
// Cleanup orphan blobs via lifecycle policy in Azure Blob Storage
```

---

## Q229. Controller has 500 lines of business logic â€” refactor without breaking clients

```csharp
// Step 1: Identify responsibilities in the controller
// - Input validation
// - Business rules (promotions, transfers, salary calculation)
// - Data access
// - Response formatting

// Step 2: Extract to application service / command handlers
// Controller only: receives input, dispatches command, returns response

// Before (fat controller):
[HttpPost("{id}/promote")]
public async Task<IActionResult> Promote(int id, PromoteDto dto)
{
    var emp = await _db.Employees.FindAsync(id); // DB access in controller
    if (emp == null) return NotFound();
    if (emp.YearsOfService < 2) return BadRequest("Need 2 years");
    emp.Title = dto.NewTitle;
    emp.Salary *= 1.15m;
    await _db.SaveChangesAsync();
    await _email.SendPromotionAsync(emp.Email);
    return Ok(emp);
}

// After (thin controller + command handler):
[HttpPost("{id}/promote")]
public async Task<IActionResult> Promote(int id, PromoteDto dto)
    => Ok(await _mediator.Send(new PromoteEmployeeCommand(id, dto.NewTitle)));

public class PromoteEmployeeHandler : IRequestHandler<PromoteEmployeeCommand, EmployeeDto>
{
    public async Task<EmployeeDto> Handle(PromoteEmployeeCommand cmd, CancellationToken ct)
    {
        var employee = await _repo.GetByIdAsync(cmd.EmployeeId, ct)
            ?? throw new NotFoundException(cmd.EmployeeId);
        employee.Promote(cmd.NewTitle); // Business rules in domain
        await _repo.SaveChangesAsync(ct);
        await _events.PublishAsync(new EmployeePromoted(employee.Id), ct);
        return _mapper.Map<EmployeeDto>(employee);
    }
}
```

---

## Q230. Small CRUD service with dozens of repositories and interfaces â€” justified?

**Answer:** Almost certainly **not** for a simple CRUD service.

**Decide based on:**
1. Will you ever swap the database? (SQL â†’ NoSQL?) â†’ Repository helps
2. Do you have complex business rules that need isolation from EF Core? â†’ Clean arch helps
3. Do you write unit tests that need mock repositories? â†’ Repository helps
4. Is the service truly simple CRUD with no business rules? â†’ **Direct EF Core is fine**

**Rule:** Abstractions should solve **current** problems, not hypothetical future ones.

```csharp
// For a simple employee lookup microservice â€” this is enough:
app.MapGet("/api/employees/{id}", async (int id, HrDbContext db) =>
    await db.Employees.FindAsync(id) is Employee emp
        ? Results.Ok(emp)
        : Results.NotFound());

// No repository, no mediator, no handler. Testable with InMemoryDatabase.
```

---

## Q231. Monolithic HRMS difficult to deploy â€” split into microservices?

**Decision framework:**
```
Ask these questions FIRST:
1. Is the deployment pain from technical coupling (shared DB, shared code) or team coupling (same team, coordination overhead)?
2. Do you have independent scaling needs? (Payroll needs 10x more resources during month-end)
3. Do you have teams that can own services independently?
4. Are domains clearly bounded with minimal cross-domain transactions?

IF: Same team, shared DB schema, no independent scaling needs
â†’ Start with MODULAR MONOLITH: separate assemblies, no cross-module DB sharing, deploy as one unit

IF: Multiple teams, clear domain boundaries, independent scaling needed
â†’ Extract one service at a time (Strangler Fig pattern)
â†’ Start with the domain that changes most often or needs most scaling (Payroll, Notifications)
â†’ Never do a big-bang rewrite
```

---

## Q232. Two microservices must update related data â€” no distributed transaction

```csharp
// Pattern: Saga with compensating transactions
// Scenario: Create employee (HR service) + Create payroll record (Payroll service)

// Choreography Saga (event-driven):
// 1. HR creates employee â†’ publishes EmployeeCreated
// 2. Payroll subscribes â†’ creates payroll record â†’ publishes PayrollRecordCreated
// 3. If Payroll fails â†’ publishes PayrollCreationFailed
// 4. HR subscribes to failure â†’ deletes employee (compensating transaction)

// Implementation:
public class EmployeeCreatedHandler : IConsumer<EmployeeCreated>
{
    public async Task Consume(ConsumeContext<EmployeeCreated> ctx)
    {
        try
        {
            await _payrollService.CreateRecordAsync(ctx.Message.EmployeeId);
            await ctx.Publish(new PayrollRecordCreated(ctx.Message.EmployeeId));
        }
        catch
        {
            await ctx.Publish(new PayrollCreationFailed(ctx.Message.EmployeeId));
        }
    }
}
```

---

## Q233. Event delivered twice by message broker â€” prevent duplicate processing

```csharp
// Inbox pattern â€” idempotent consumer
public class EmployeeCreatedConsumer : IConsumer<EmployeeCreated>
{
    private readonly HrDbContext _db;

    public async Task Consume(ConsumeContext<EmployeeCreated> ctx)
    {
        var messageId = ctx.MessageId.ToString() ?? Guid.NewGuid().ToString();

        // Check if already processed
        var alreadyProcessed = await _db.ProcessedMessages.AnyAsync(m => m.MessageId == messageId);
        if (alreadyProcessed)
        {
            _logger.LogInformation("Duplicate message {MessageId} skipped", messageId);
            return;
        }

        await using var tx = await _db.Database.BeginTransactionAsync();
        
        // Process the business operation
        await ProcessEmployeeCreatedAsync(ctx.Message);
        
        // Record that we've processed this message
        _db.ProcessedMessages.Add(new ProcessedMessage
        {
            MessageId = messageId,
            ProcessedAt = DateTime.UtcNow,
            EventType = nameof(EmployeeCreated)
        });
        
        await _db.SaveChangesAsync();
        await tx.CommitAsync();
    }
}
```

---

## Q234. Downstream service fails frequently â€” resilience patterns

```csharp
// Timeout + Retry + Circuit Breaker + Bulkhead
builder.Services.AddHttpClient<IReportingClient, ReportingClient>()
    .AddResilienceHandler("reporting", pipeline =>
    {
        // Timeout per attempt
        pipeline.AddTimeout(TimeSpan.FromSeconds(10));

        // Retry â€” only for transient failures
        pipeline.AddRetry(new HttpRetryStrategyOptions
        {
            MaxRetryAttempts = 3,
            BackoffType = DelayBackoffType.Exponential,
            Delay = TimeSpan.FromSeconds(1),
            UseJitter = true
        });

        // Circuit breaker â€” open after 50% failure rate
        pipeline.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
        {
            FailureRatio = 0.5,
            SamplingDuration = TimeSpan.FromSeconds(30),
            MinimumThroughput = 10,
            BreakDuration = TimeSpan.FromSeconds(60) // Wait 60s before retry
        });
    });

// Bulkhead â€” limit concurrent calls to this service
builder.Services.AddResiliencePipeline("reporting-bulkhead", pipeline =>
    pipeline.AddConcurrencyLimiter(10, 5)); // Max 10 concurrent, 5 queued
```

---

## Q235. Database schema change incompatible with previous app version â€” safe migration

```
Blue-Green deployment with backward-compatible migration:

Phase 1 (both v1 and v2 can run simultaneously):
  Migration: Add new column FirstName NULLABLE
  Migration: Add new column LastName NULLABLE
  Deploy v2: Writes to both Name (old) AND FirstName/LastName (new)
  
Phase 2 (after v2 is fully deployed and stable):
  Migration: Backfill FirstName/LastName from Name column
  Migration: Make FirstName/LastName NOT NULL
  
Phase 3 (after confirming no v1 instances):
  Migration: Drop old Name column

NEVER:
- Rename a column in one migration (renames are breaking changes)
- Drop a column while old version is running
- Change a column type in one step
```

---

## Q236. Different authorization rules for different clients and tenants

```csharp
// Policy per tenant type
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminTenant", policy =>
    {
        policy.RequireClaim("TenantType", "Enterprise");
        policy.RequireRole("Admin");
    });

    options.AddPolicy("BasicTenantReadOnly", policy =>
    {
        policy.RequireClaim("TenantType", "Basic");
        policy.RequireAssertion(ctx =>
            ctx.User.IsInRole("Employee") &&
            !ctx.Resource?.ToString()?.Contains("salary") == true);
    });
});

// Resource-based: per-tenant feature flags
public class TenantFeatureRequirement(string feature) : IAuthorizationRequirement;

public class TenantFeatureHandler : AuthorizationHandler<TenantFeatureRequirement>
{
    protected override async Task HandleRequirementAsync(
        AuthorizationHandlerContext ctx, TenantFeatureRequirement req)
    {
        var tenantId = ctx.User.FindFirst("TenantId")?.Value;
        var features = await _featureService.GetTenantFeaturesAsync(tenantId!);
        if (features.Contains(req.Feature)) ctx.Succeed(req);
    }
}
```

---

## Q237. Deploy new API version without downtime

```
Strategy: Blue-Green deployment with health checks

1. Health checks:
   - Liveness: /health/live â†’ 200 = process is running
   - Readiness: /health/ready â†’ 200 = app can serve traffic (DB connected, cache warm)

2. Deployment steps:
   a. Deploy V2 (alongside V1) â€” load balancer still sends to V1
   b. Wait for V2 readiness: /health/ready returns 200
   c. Gradually shift traffic: 5% â†’ 20% â†’ 50% â†’ 100%
   d. Monitor: error rate, P99 latency â€” roll back if metrics degrade
   e. Remove V1 instances after V2 stable for 30+ minutes

3. Database migration BEFORE deploying V2 (backward-compatible)
4. API backward compatible: V2 returns same fields V1 clients expect + new fields
```

---

## Q238. Diagnosing production incidents across five microservices

```csharp
// Distributed tracing â€” one trace ID across all services
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddEntityFrameworkCoreInstrumentation()
        .AddSource("HrmsApi")
        .AddOtlpExporter(o => o.Endpoint = new Uri("http://jaeger:4317")));

// Structured logging with correlation
Log.Logger = new LoggerConfiguration()
    .Enrich.WithProperty("Service", "EmployeeApi")
    .Enrich.WithCorrelationId()
    .WriteTo.OpenTelemetry()
    .CreateLogger();

// Correlation ID propagated via X-Correlation-ID header
// All 5 services log with same trace ID
// Query in Jaeger/Grafana Tempo: trace_id = "abc123"
// â†’ See entire request flow across all 5 services, time spent in each
```

---

## Q239. API must stay responsive when downstream reporting service is unavailable

```csharp
// Circuit breaker isolates the failure
public async Task<DashboardDto> GetDashboardAsync(CancellationToken ct)
{
    var employee = await _employeeService.GetAsync(ct); // Core â€” must succeed
    
    ReportSummary? report = null;
    try
    {
        report = await _reportingCircuitBreaker.ExecuteAsync(
            () => _reportingService.GetSummaryAsync(ct));
    }
    catch (BrokenCircuitException)
    {
        _logger.LogWarning("Reporting service circuit open â€” returning dashboard without report");
        // Circuit is open â€” don't even try the call
    }
    catch (Exception ex)
    {
        _logger.LogWarning(ex, "Reporting service unavailable");
    }

    return new DashboardDto
    {
        Employee = employee,
        Report = report, // null if service down
        ReportAvailable = report != null,
        ReportMessage = report == null ? "Report data temporarily unavailable" : null
    };
}
```

---

## Q240. API must handle 5,000 RPS â€” how to test, profile, scale, validate

```
Step 1: Baseline measurement
  - Single instance, what is current max RPS?
  - Use: k6, NBomber, Apache JMeter
  - Measure: P50, P95, P99 latency at target RPS

Step 2: Profile to find bottlenecks
  - dotnet-trace: CPU hotspots
  - Application Insights: which spans are slow?
  - DB: slow query log, wait statistics
  - Thread pool: threadpool-queue-length, threadpool-thread-count

Step 3: Fix bottlenecks (in order of impact)
  - N+1 queries â†’ use Include() or Dapper with JOIN
  - Sync-over-async â†’ make async all the way
  - Missing DB indexes
  - Unnecessary DB queries â†’ add caching
  - Large allocations â†’ use ArrayPool, Span<T>, ValueTask

Step 4: Scale horizontally
  - Ensure stateless (no IMemoryCache for shared data)
  - Distributed cache (Redis)
  - Load balancer (Nginx, Azure Front Door)
  - Auto-scaling rules: CPU > 70% â†’ add instance

Step 5: Validate
  - Load test: 5,000 RPS for 30 minutes
  - Chaos: Kill 1 instance during load test â€” does traffic shift?
  - Soak test: 2,000 RPS for 24 hours â€” memory leak detection

Target: 5,000 RPS on 4 instances = 1,250 RPS per instance
At 200ms avg latency â†’ Little's Law: need ~250 concurrent requests per instance
Thread pool must handle 250 concurrent async requests â†’ async code is critical
```


---



# Coding Questions: Sections Aâ€“D (Q241â€“272)

---

## Q241. Middleware: log HTTP method, path, status code, execution time

```csharp
public class RequestLoggingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<RequestLoggingMiddleware> _logger;

    public RequestLoggingMiddleware(RequestDelegate next, ILogger<RequestLoggingMiddleware> logger)
    {
        _next = next;
        _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var stopwatch = Stopwatch.StartNew();
        var method = context.Request.Method;
        var path = context.Request.Path;

        try
        {
            await _next(context);
        }
        finally
        {
            stopwatch.Stop();
            var statusCode = context.Response.StatusCode;
            var elapsed = stopwatch.ElapsedMilliseconds;

            var logLevel = statusCode >= 500 ? LogLevel.Error
                : statusCode >= 400 ? LogLevel.Warning
                : elapsed > 2000 ? LogLevel.Warning
                : LogLevel.Information;

            _logger.Log(logLevel,
                "HTTP {Method} {Path} responded {StatusCode} in {Elapsed}ms",
                method, path, statusCode, elapsed);
        }
    }
}

// Extension method
public static class MiddlewareExtensions
{
    public static IApplicationBuilder UseRequestLogging(this IApplicationBuilder app)
        => app.UseMiddleware<RequestLoggingMiddleware>();
}

// Register
app.UseRequestLogging();
```

---

## Q242. Middleware: generate correlation ID if not provided

```csharp
public class CorrelationIdMiddleware
{
    private readonly RequestDelegate _next;
    private const string CorrelationHeader = "X-Correlation-ID";

    public CorrelationIdMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context)
    {
        var correlationId = context.Request.Headers[CorrelationHeader].FirstOrDefault()
            ?? Guid.NewGuid().ToString("N");

        context.Items[CorrelationHeader] = correlationId;

        // Ensure correlation ID is in response headers
        context.Response.OnStarting(() =>
        {
            if (!context.Response.Headers.ContainsKey(CorrelationHeader))
                context.Response.Headers[CorrelationHeader] = correlationId;
            return Task.CompletedTask;
        });

        // Add to logging scope so all logs in this request include the ID
        using var scope = context.RequestServices
            .GetRequiredService<ILogger<CorrelationIdMiddleware>>()
            .BeginScope(new Dictionary<string, object> { [CorrelationHeader] = correlationId });

        await _next(context);
    }
}

// Register in Program.cs
app.UseMiddleware<CorrelationIdMiddleware>();

// Access in controller
var correlationId = HttpContext.Items["X-Correlation-ID"]?.ToString();
```

---

## Q243. Global exception handling with ProblemDetails

```csharp
// Program.cs â€” configure exception handler
app.UseExceptionHandler(errorApp =>
{
    errorApp.Run(async context =>
    {
        var exceptionFeature = context.Features.Get<IExceptionHandlerFeature>();
        var exception = exceptionFeature?.Error;

        var logger = context.RequestServices.GetRequiredService<ILogger<Program>>();
        logger.LogError(exception, "Unhandled exception for {Path}", context.Request.Path);

        var (status, title, detail) = exception switch
        {
            NotFoundException e      => (404, "Not Found", e.Message),
            ConflictException e      => (409, "Conflict", e.Message),
            ValidationException e    => (422, "Validation Failed", e.Message),
            UnauthorizedAccessException => (403, "Forbidden", "Access denied"),
            ArgumentException e      => (400, "Bad Request", e.Message),
            _                        => (500, "Internal Server Error",
                                          "An unexpected error occurred")
        };

        var problem = new ProblemDetails
        {
            Status = status,
            Title = title,
            Detail = context.RequestServices
                .GetRequiredService<IHostEnvironment>().IsDevelopment()
                    ? detail                    // Full detail in dev
                    : status == 500 ? "An unexpected error occurred" : detail,
            Instance = context.Request.Path
        };
        problem.Extensions["traceId"] = context.TraceIdentifier;
        if (exception is ValidationException ve)
            problem.Extensions["errors"] = ve.Errors;

        context.Response.StatusCode = status;
        context.Response.ContentType = "application/problem+json";
        await context.Response.WriteAsJsonAsync(problem);
    });
});
```

---

## Q244. Middleware: catch exceptions, log, return safe HTTP response

```csharp
public class ExceptionHandlingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<ExceptionHandlingMiddleware> _logger;
    private readonly IHostEnvironment _env;

    public ExceptionHandlingMiddleware(RequestDelegate next,
        ILogger<ExceptionHandlingMiddleware> logger, IHostEnvironment env)
    {
        _next = next; _logger = logger; _env = env;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        try
        {
            await _next(context);
        }
        catch (Exception ex)
        {
            await HandleExceptionAsync(context, ex);
        }
    }

    private async Task HandleExceptionAsync(HttpContext context, Exception exception)
    {
        _logger.LogError(exception, "Exception on {Method} {Path}",
            context.Request.Method, context.Request.Path);

        if (context.Response.HasStarted)
        {
            _logger.LogWarning("Cannot write error response â€” headers already sent");
            return;
        }

        var problem = new ProblemDetails
        {
            Status = 500,
            Title = "Internal Server Error",
            Detail = _env.IsDevelopment() ? exception.Message : "An error occurred",
            Instance = context.Request.Path
        };
        problem.Extensions["traceId"] = context.TraceIdentifier;

        context.Response.StatusCode = 500;
        context.Response.ContentType = "application/problem+json";
        await context.Response.WriteAsJsonAsync(problem);
    }
}
```

---

## Q245. Action filter: validate required header before action executes

```csharp
public class RequireHeaderAttribute : TypeFilterAttribute
{
    public RequireHeaderAttribute(string headerName, string? expectedValue = null)
        : base(typeof(RequireHeaderFilter))
    {
        Arguments = new object[] { headerName, expectedValue ?? string.Empty };
    }
}

public class RequireHeaderFilter : IActionFilter
{
    private readonly string _headerName;
    private readonly string? _expectedValue;

    public RequireHeaderFilter(string headerName, string expectedValue)
    {
        _headerName = headerName;
        _expectedValue = string.IsNullOrEmpty(expectedValue) ? null : expectedValue;
    }

    public void OnActionExecuting(ActionExecutingContext context)
    {
        if (!context.HttpContext.Request.Headers.TryGetValue(_headerName, out var value))
        {
            context.Result = new BadRequestObjectResult(new ProblemDetails
            {
                Status = 400,
                Title = "Missing Required Header",
                Detail = $"Header '{_headerName}' is required"
            });
            return;
        }

        if (_expectedValue != null && value != _expectedValue)
        {
            context.Result = new BadRequestObjectResult(new ProblemDetails
            {
                Status = 400,
                Detail = $"Header '{_headerName}' must be '{_expectedValue}'"
            });
        }
    }

    public void OnActionExecuted(ActionExecutedContext context) { }
}

// Usage
[RequireHeader("X-Tenant-ID")]
[HttpGet("{id}")]
public IActionResult Get(int id) { }

[RequireHeader("X-Api-Version", "2.0")]
[HttpPost]
public IActionResult Create(CreateDto dto) { }
```

---

## Q246. Custom authorization: employees access only their department's records

```csharp
// Requirement
public class DepartmentAccessRequirement : IAuthorizationRequirement { }

// Handler
public class DepartmentAccessHandler : AuthorizationHandler<DepartmentAccessRequirement>
{
    private readonly IHttpContextAccessor _httpContextAccessor;
    private readonly IEmployeeRepository _repo;

    public DepartmentAccessHandler(IHttpContextAccessor accessor, IEmployeeRepository repo)
    {
        _httpContextAccessor = accessor;
        _repo = repo;
    }

    protected override async Task HandleRequirementAsync(
        AuthorizationHandlerContext context, DepartmentAccessRequirement requirement)
    {
        var userDeptId = context.User.FindFirst("DepartmentId")?.Value;
        var isAdmin = context.User.IsInRole("Admin");

        if (isAdmin) { context.Succeed(requirement); return; }
        if (string.IsNullOrEmpty(userDeptId)) { context.Fail(); return; }

        var httpContext = _httpContextAccessor.HttpContext;
        var routeId = httpContext?.GetRouteValue("id")?.ToString();

        if (string.IsNullOrEmpty(routeId)) { context.Fail(); return; }

        var employee = await _repo.GetByIdAsync(int.Parse(routeId));

        if (employee?.DepartmentId.ToString() == userDeptId)
            context.Succeed(requirement);
        else
            context.Fail();
    }
}

// Register
builder.Services.AddHttpContextAccessor();
builder.Services.AddScoped<IAuthorizationHandler, DepartmentAccessHandler>();
builder.Services.AddAuthorization(options =>
    options.AddPolicy("DepartmentAccess",
        p => p.Requirements.Add(new DepartmentAccessRequirement())));

// Use
[Authorize(Policy = "DepartmentAccess")]
[HttpGet("{id}")]
public async Task<ActionResult<EmployeeDto>> Get(int id, CancellationToken ct)
{
    var employee = await _repo.GetByIdAsync(id, ct);
    return employee == null ? NotFound() : Ok(_mapper.Map<EmployeeDto>(employee));
}
```

---

## Q247. Endpoint filter for Minimal API with validation

```csharp
// Validator
public class CreateEmployeeDtoValidator : AbstractValidator<CreateEmployeeDto>
{
    public CreateEmployeeDtoValidator()
    {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(100);
        RuleFor(x => x.Email).NotEmpty().EmailAddress();
        RuleFor(x => x.DepartmentId).GreaterThan(0);
    }
}

// Generic validation filter
public class ValidationFilter<T> : IEndpointFilter where T : class
{
    public async ValueTask<object?> InvokeAsync(
        EndpointFilterInvocationContext context, EndpointFilterDelegate next)
    {
        var dto = context.Arguments.OfType<T>().FirstOrDefault();

        if (dto == null)
            return Results.BadRequest(new ProblemDetails
            {
                Status = 400,
                Title = "Bad Request",
                Detail = "Request body is required"
            });

        var validator = context.HttpContext.RequestServices.GetService<IValidator<T>>();

        if (validator != null)
        {
            var result = await validator.ValidateAsync(dto);
            if (!result.IsValid)
            {
                var errors = result.Errors
                    .GroupBy(e => e.PropertyName)
                    .ToDictionary(g => g.Key, g => g.Select(e => e.ErrorMessage).ToArray());

                return Results.ValidationProblem(errors);
            }
        }

        return await next(context);
    }
}

// Register validator
builder.Services.AddScoped<IValidator<CreateEmployeeDto>, CreateEmployeeDtoValidator>();

// Use on endpoint
app.MapPost("/api/employees", async (CreateEmployeeDto dto, IEmployeeService service) =>
{
    var employee = await service.CreateAsync(dto);
    return Results.Created($"/api/employees/{employee.Id}", employee);
})
.AddEndpointFilter<ValidationFilter<CreateEmployeeDto>>();
```

---

## Q248. Request logging that excludes sensitive fields

```csharp
public class SecureRequestLoggingMiddleware
{
    private readonly RequestDelegate _next;
    private readonly ILogger<SecureRequestLoggingMiddleware> _logger;

    private static readonly HashSet<string> SensitiveHeaders =
        new(StringComparer.OrdinalIgnoreCase)
        {
            "Authorization", "Cookie", "X-Api-Key", "Set-Cookie", "X-Auth-Token"
        };

    private static readonly string[] SensitiveBodyFields =
        { "password", "ssn", "creditCard", "token", "secret", "pin", "cvv" };

    public SecureRequestLoggingMiddleware(RequestDelegate next, ILogger<SecureRequestLoggingMiddleware> logger)
    {
        _next = next; _logger = logger;
    }

    public async Task InvokeAsync(HttpContext context)
    {
        var safeHeaders = context.Request.Headers
            .Where(h => !SensitiveHeaders.Contains(h.Key))
            .ToDictionary(h => h.Key, h => h.Value.ToString());

        // Read and buffer request body
        context.Request.EnableBuffering();
        var body = await new StreamReader(context.Request.Body, leaveOpen: true).ReadToEndAsync();
        context.Request.Body.Position = 0;
        var redactedBody = RedactSensitiveFields(body);

        _logger.LogInformation(
            "Request {Method} {Path} | Headers: {@SafeHeaders} | Body: {Body}",
            context.Request.Method, context.Request.Path, safeHeaders, redactedBody);

        await _next(context);

        _logger.LogInformation("Response {StatusCode} for {Method} {Path}",
            context.Response.StatusCode, context.Request.Method, context.Request.Path);
    }

    private static string RedactSensitiveFields(string json)
    {
        if (string.IsNullOrEmpty(json)) return json;

        foreach (var field in SensitiveBodyFields)
        {
            json = Regex.Replace(json,
                $@"""{field}""\s*:\s*""[^""]*""",
                $@"""{field}"":""***REDACTED***""",
                RegexOptions.IgnoreCase);
        }
        return json;
    }
}
```

---

## Q249. Create IEmployeeService, EmployeeService, IEmployeeRepository â€” proper DI

```csharp
// Domain
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string Email { get; set; } = string.Empty;
    public int DepartmentId { get; set; }
    public DateTime CreatedAt { get; set; }
}

public class CreateEmployeeDto
{
    [Required, StringLength(100)] public string Name { get; set; } = string.Empty;
    [Required, EmailAddress] public string Email { get; set; } = string.Empty;
    [Range(1, int.MaxValue)] public int DepartmentId { get; set; }
}

// Repository interface
public interface IEmployeeRepository
{
    Task<Employee?> GetByIdAsync(int id, CancellationToken ct = default);
    Task<bool> EmailExistsAsync(string email, CancellationToken ct = default);
    Task AddAsync(Employee employee, CancellationToken ct = default);
    Task SaveChangesAsync(CancellationToken ct = default);
}

// Service interface
public interface IEmployeeService
{
    Task<Employee?> GetByIdAsync(int id, CancellationToken ct = default);
    Task<Employee> CreateAsync(CreateEmployeeDto dto, CancellationToken ct = default);
}

// Repository implementation
public class EfEmployeeRepository : IEmployeeRepository
{
    private readonly HrDbContext _context;
    public EfEmployeeRepository(HrDbContext context) => _context = context;

    public Task<Employee?> GetByIdAsync(int id, CancellationToken ct)
        => _context.Employees.AsNoTracking().FirstOrDefaultAsync(e => e.Id == id, ct);

    public Task<bool> EmailExistsAsync(string email, CancellationToken ct)
        => _context.Employees.AnyAsync(e => e.Email == email, ct);

    public async Task AddAsync(Employee employee, CancellationToken ct)
        => await _context.Employees.AddAsync(employee, ct);

    public Task SaveChangesAsync(CancellationToken ct)
        => _context.SaveChangesAsync(ct);
}

// Service implementation
public class EmployeeService : IEmployeeService
{
    private readonly IEmployeeRepository _repo;
    private readonly ILogger<EmployeeService> _logger;

    public EmployeeService(IEmployeeRepository repo, ILogger<EmployeeService> logger)
    {
        _repo = repo; _logger = logger;
    }

    public Task<Employee?> GetByIdAsync(int id, CancellationToken ct)
        => _repo.GetByIdAsync(id, ct);

    public async Task<Employee> CreateAsync(CreateEmployeeDto dto, CancellationToken ct)
    {
        if (await _repo.EmailExistsAsync(dto.Email, ct))
            throw new ConflictException($"Email '{dto.Email}' already registered");

        var employee = new Employee
        {
            Name = dto.Name,
            Email = dto.Email,
            DepartmentId = dto.DepartmentId,
            CreatedAt = DateTime.UtcNow
        };
        await _repo.AddAsync(employee, ct);
        await _repo.SaveChangesAsync(ct);
        _logger.LogInformation("Created employee {Id}", employee.Id);
        return employee;
    }
}

// Program.cs registration
builder.Services.AddDbContext<HrDbContext>(o =>
    o.UseSqlServer(builder.Configuration.GetConnectionString("Default")));
builder.Services.AddScoped<IEmployeeRepository, EfEmployeeRepository>();
builder.Services.AddScoped<IEmployeeService, EmployeeService>();
```

---

## Q250. Demonstrate transient, scoped, singleton lifetimes

```csharp
// Services
public class TransientService { public Guid Id { get; } = Guid.NewGuid(); }
public class ScopedService  { public Guid Id { get; } = Guid.NewGuid(); }
public class SingletonService { public Guid Id { get; } = Guid.NewGuid(); }

// Register
builder.Services.AddTransient<TransientService>();
builder.Services.AddScoped<ScopedService>();
builder.Services.AddSingleton<SingletonService>();

// Endpoint to demonstrate
app.MapGet("/di-demo", (TransientService t1, TransientService t2,
    ScopedService s1, ScopedService s2, SingletonService sing1) =>
{
    return Results.Ok(new
    {
        TransientSameRequest = t1.Id == t2.Id, // false â€” different instances
        ScopedSameRequest = s1.Id == s2.Id,    // true â€” same within request
        SingletonId = sing1.Id                  // same across all requests
    });
});

// Test by calling endpoint twice:
// Request 1: Transient ids differ, Scoped same, Singleton = X
// Request 2: Transient ids differ, Scoped same, Singleton = X (same X!)
```

---

## Q251. Background worker with scoped repository â€” no captive dependency

```csharp
public class EmployeeImportWorker : BackgroundService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private readonly ILogger<EmployeeImportWorker> _logger;
    private readonly Channel<ImportBatch> _channel;

    public EmployeeImportWorker(IServiceScopeFactory scopeFactory,
        ILogger<EmployeeImportWorker> logger, Channel<ImportBatch> channel)
    {
        _scopeFactory = scopeFactory;
        _logger = logger;
        _channel = channel;
    }

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _logger.LogInformation("Import worker started");

        await foreach (var batch in _channel.Reader.ReadAllAsync(stoppingToken))
        {
            // New scope per batch â€” fresh DbContext, no captive dependency
            await using var scope = _scopeFactory.CreateAsyncScope();
            
            var repo = scope.ServiceProvider.GetRequiredService<IEmployeeRepository>();
            var validator = scope.ServiceProvider.GetRequiredService<IEmployeeValidator>();

            try
            {
                var (valid, errors) = await validator.ValidateAsync(batch.Rows);
                
                if (valid.Any())
                {
                    foreach (var emp in valid)
                        await repo.AddAsync(new Employee { Name = emp.Name, Email = emp.Email });
                    await repo.SaveChangesAsync(stoppingToken);
                }

                _logger.LogInformation("Batch processed: {Valid} valid, {Errors} errors",
                    valid.Count, errors.Count);
            }
            catch (Exception ex)
            {
                _logger.LogError(ex, "Batch processing failed for batch {Id}", batch.Id);
            }
            // Scope disposed â†’ DbContext disposed â†’ connection returned to pool
        }
    }
}

// Register
builder.Services.AddSingleton(Channel.CreateBounded<ImportBatch>(new BoundedChannelOptions(100)
{
    FullMode = BoundedChannelFullMode.Wait,
    SingleReader = true
}));
builder.Services.AddHostedService<EmployeeImportWorker>();
```

---

## Q252. Refactor service using new to use constructor injection

```csharp
// BEFORE â€” tightly coupled
public class EmployeeService
{
    private readonly EmployeeRepository _repo;
    private readonly EmailService _email;

    public EmployeeService()
    {
        _repo = new EmployeeRepository(new HrDbContext()); // âŒ new!
        _email = new EmailService(new SmtpClient());       // âŒ new!
    }
}

// AFTER â€” injected
public class EmployeeService : IEmployeeService
{
    private readonly IEmployeeRepository _repo;
    private readonly IEmailService _email;
    private readonly ILogger<EmployeeService> _logger;

    public EmployeeService(IEmployeeRepository repo, IEmailService email,
        ILogger<EmployeeService> logger)
    {
        _repo = repo;
        _email = email;
        _logger = logger;
    }
}

// Register
builder.Services.AddScoped<IEmployeeRepository, EmployeeRepository>();
builder.Services.AddTransient<IEmailService, SmtpEmailService>();
builder.Services.AddScoped<IEmployeeService, EmployeeService>();
```

---

## Q253. Unit tests with mocked dependencies

```csharp
public class EmployeeServiceTests
{
    private readonly Mock<IEmployeeRepository> _repoMock = new();
    private readonly Mock<IEmailService> _emailMock = new();
    private readonly Mock<ILogger<EmployeeService>> _loggerMock = new();
    private readonly EmployeeService _sut;

    public EmployeeServiceTests()
    {
        _sut = new EmployeeService(_repoMock.Object, _emailMock.Object, _loggerMock.Object);
    }

    [Fact]
    public async Task CreateAsync_ShouldCreateEmployee_WhenEmailNotDuplicate()
    {
        var dto = new CreateEmployeeDto { Name = "John", Email = "john@test.com", DepartmentId = 1 };
        _repoMock.Setup(r => r.EmailExistsAsync(dto.Email, It.IsAny<CancellationToken>()))
            .ReturnsAsync(false);
        
        var result = await _sut.CreateAsync(dto, CancellationToken.None);
        
        Assert.Equal("John", result.Name);
        _repoMock.Verify(r => r.AddAsync(It.IsAny<Employee>(), It.IsAny<CancellationToken>()), Times.Once);
        _repoMock.Verify(r => r.SaveChangesAsync(It.IsAny<CancellationToken>()), Times.Once);
    }

    [Fact]
    public async Task CreateAsync_ShouldThrowConflict_WhenEmailExists()
    {
        var dto = new CreateEmployeeDto { Name = "John", Email = "existing@test.com" };
        _repoMock.Setup(r => r.EmailExistsAsync(dto.Email, It.IsAny<CancellationToken>()))
            .ReturnsAsync(true);
        
        await Assert.ThrowsAsync<ConflictException>(() =>
            _sut.CreateAsync(dto, CancellationToken.None));
        
        _repoMock.Verify(r => r.AddAsync(It.IsAny<Employee>(), It.IsAny<CancellationToken>()), Times.Never);
    }
}
```

---

## Q254. IHttpClientFactory typed client for external API

```csharp
// Typed client
public class ExternalEmployeeVerificationClient
{
    private readonly HttpClient _httpClient;
    private readonly ILogger<ExternalEmployeeVerificationClient> _logger;

    public ExternalEmployeeVerificationClient(HttpClient httpClient,
        ILogger<ExternalEmployeeVerificationClient> logger)
    {
        _httpClient = httpClient;
        _logger = logger;
    }

    public async Task<VerificationResult?> VerifyAsync(string nationalId, CancellationToken ct)
    {
        try
        {
            var response = await _httpClient.GetAsync($"/verify/{nationalId}", ct);

            if (response.StatusCode == HttpStatusCode.NotFound)
                return null;

            response.EnsureSuccessStatusCode();
            return await response.Content.ReadFromJsonAsync<VerificationResult>(ct);
        }
        catch (HttpRequestException ex)
        {
            _logger.LogError(ex, "Verification API call failed for {NationalId}", nationalId);
            throw;
        }
    }
}

// Register
builder.Services.AddHttpClient<ExternalEmployeeVerificationClient>(client =>
{
    client.BaseAddress = new Uri(builder.Configuration["ExternalApis:Verification:BaseUrl"]!);
    client.Timeout = TimeSpan.FromSeconds(30);
    client.DefaultRequestHeaders.Add("X-Api-Key",
        builder.Configuration["ExternalApis:Verification:ApiKey"]);
})
.AddResilienceHandler("verification", pipeline =>
{
    pipeline.AddRetry(new HttpRetryStrategyOptions
    {
        MaxRetryAttempts = 2,
        BackoffType = DelayBackoffType.Exponential,
        Delay = TimeSpan.FromSeconds(1)
    });
    pipeline.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
    {
        FailureRatio = 0.5,
        MinimumThroughput = 5,
        BreakDuration = TimeSpan.FromSeconds(30)
    });
});
```

---

## Q255. Complete CRUD Web API for Employee

```csharp
[ApiController]
[Route("api/[controller]")]
[Produces("application/json")]
public class EmployeesController : ControllerBase
{
    private readonly IEmployeeService _service;
    private readonly IMapper _mapper;

    public EmployeesController(IEmployeeService service, IMapper mapper)
    {
        _service = service; _mapper = mapper;
    }

    // GET api/employees?page=1&pageSize=20
    [HttpGet]
    [ProducesResponseType(typeof(PagedResult<EmployeeDto>), 200)]
    public async Task<ActionResult<PagedResult<EmployeeDto>>> GetAll(
        [FromQuery] int page = 1, [FromQuery] int pageSize = 20, CancellationToken ct = default)
    {
        pageSize = Math.Clamp(pageSize, 1, 100);
        var result = await _service.GetPagedAsync(page, pageSize, ct);
        return Ok(result);
    }

    // GET api/employees/5
    [HttpGet("{id:int}")]
    [ProducesResponseType(typeof(EmployeeDto), 200)]
    [ProducesResponseType(typeof(ProblemDetails), 404)]
    public async Task<ActionResult<EmployeeDto>> Get(int id, CancellationToken ct)
    {
        var employee = await _service.GetByIdAsync(id, ct);
        return employee == null ? NotFound() : Ok(_mapper.Map<EmployeeDto>(employee));
    }

    // POST api/employees
    [HttpPost]
    [ProducesResponseType(typeof(EmployeeDto), 201)]
    [ProducesResponseType(typeof(ValidationProblemDetails), 400)]
    [ProducesResponseType(typeof(ProblemDetails), 409)]
    public async Task<ActionResult<EmployeeDto>> Create(CreateEmployeeDto dto, CancellationToken ct)
    {
        var employee = await _service.CreateAsync(dto, ct);
        var result = _mapper.Map<EmployeeDto>(employee);
        return CreatedAtAction(nameof(Get), new { id = employee.Id }, result);
    }

    // PUT api/employees/5 â€” full replace
    [HttpPut("{id:int}")]
    [ProducesResponseType(204)]
    [ProducesResponseType(typeof(ProblemDetails), 404)]
    [ProducesResponseType(typeof(ProblemDetails), 409)]
    public async Task<IActionResult> Update(int id, UpdateEmployeeDto dto, CancellationToken ct)
    {
        await _service.UpdateAsync(id, dto, ct);
        return NoContent();
    }

    // PATCH api/employees/5 â€” partial update
    [HttpPatch("{id:int}")]
    [ProducesResponseType(204)]
    [ProducesResponseType(typeof(ProblemDetails), 404)]
    public async Task<IActionResult> Patch(int id,
        [FromBody] JsonPatchDocument<UpdateEmployeeDto> patchDoc, CancellationToken ct)
    {
        var employee = await _service.GetByIdAsync(id, ct);
        if (employee == null) return NotFound();

        var dto = _mapper.Map<UpdateEmployeeDto>(employee);
        patchDoc.ApplyTo(dto, ModelState);
        if (!ModelState.IsValid) return ValidationProblem(ModelState);

        await _service.UpdateAsync(id, dto, ct);
        return NoContent();
    }

    // DELETE api/employees/5
    [HttpDelete("{id:int}")]
    [ProducesResponseType(204)]
    [ProducesResponseType(typeof(ProblemDetails), 404)]
    public async Task<IActionResult> Delete(int id, CancellationToken ct)
    {
        await _service.DeleteAsync(id, ct);
        return NoContent();
    }
}
```

---

## Q265. Configure JWT authentication and secure an endpoint

```csharp
// Program.cs
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidateAudience = true,
            ValidAudience = builder.Configuration["Jwt:Audience"],
            ValidateLifetime = true,
            ClockSkew = TimeSpan.FromMinutes(5),
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:SecretKey"]!))
        };
        options.Events = new JwtBearerEvents
        {
            OnAuthenticationFailed = ctx =>
            {
                if (ctx.Exception is SecurityTokenExpiredException)
                    ctx.Response.Headers["Token-Expired"] = "true";
                return Task.CompletedTask;
            }
        };
    });

builder.Services.AddAuthorization();
app.UseAuthentication();
app.UseAuthorization();

// Secure endpoint
[Authorize]
[HttpGet("profile")]
public IActionResult GetProfile()
{
    var userId = User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
    var email = User.FindFirst(ClaimTypes.Email)?.Value;
    return Ok(new { userId, email });
}
```

---

## Q266. Role-based authorization for admin-only endpoint

```csharp
// Register policies
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy =>
        policy.RequireRole("Admin"));
});

[ApiController]
[Route("api/admin")]
[Authorize(Roles = "Admin")] // All actions require Admin role
public class AdminController : ControllerBase
{
    [HttpDelete("employees/{id}")]
    public async Task<IActionResult> DeleteEmployee(int id)
    {
        await _service.DeleteAsync(id);
        return NoContent();
    }

    [HttpGet("all-salaries")]
    [Authorize(Policy = "AdminOnly")] // Alternative: policy-based
    public async Task<IActionResult> GetAllSalaries()
    {
        return Ok(await _service.GetAllSalariesAsync());
    }
}
```

---

## Q267. Policy-based authorization with custom requirement

(See Q246 above for full implementation. Summary:)

```csharp
// 1. Record: public class DepartmentAccessRequirement : IAuthorizationRequirement {}
// 2. Handler: AuthorizationHandler<DepartmentAccessRequirement> â†’ checks dept claim vs resource
// 3. Register: services.AddScoped<IAuthorizationHandler, DepartmentAccessHandler>()
// 4. Policy: options.AddPolicy("DeptAccess", p => p.Requirements.Add(new DepartmentAccessRequirement()))
// 5. Use: [Authorize(Policy = "DeptAccess")]
```

---

## Q268. Authorization handler checking user can view/modify specific employee

```csharp
public class EmployeeResourceHandler : AuthorizationHandler<OperationAuthorizationRequirement, Employee>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        OperationAuthorizationRequirement operation,
        Employee resource)
    {
        var userId = context.User.FindFirst(ClaimTypes.NameIdentifier)?.Value;
        var userDeptId = context.User.FindFirst("DepartmentId")?.Value;
        var isAdmin = context.User.IsInRole("Admin");
        var isHrManager = context.User.IsInRole("HrManager");

        if (isAdmin)
        {
            context.Succeed(operation); // Admins can do anything
            return Task.CompletedTask;
        }

        if (operation.Name == "Read")
        {
            // Read: allowed if same department or self
            if (resource.DepartmentId.ToString() == userDeptId || resource.Id.ToString() == userId)
                context.Succeed(operation);
        }
        else if (operation.Name == "Update")
        {
            // Update: only HR managers in same department or self updating own profile
            if ((isHrManager && resource.DepartmentId.ToString() == userDeptId)
                || resource.Id.ToString() == userId)
                context.Succeed(operation);
        }

        return Task.CompletedTask;
    }
}

// Usage in service
var authResult = await _authService.AuthorizeAsync(user, employee, new OperationAuthorizationRequirement { Name = "Read" });
if (!authResult.Succeeded) throw new ForbiddenException();
```

---

## Q269. Configure CORS for specific frontend

```csharp
var allowedOrigin = builder.Configuration["Cors:AllowedOrigin"]!; // "https://hrms.mycompany.com"

builder.Services.AddCors(options =>
{
    options.AddPolicy("FrontendPolicy", policy =>
    {
        policy.WithOrigins(allowedOrigin)
              .WithMethods("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS")
              .WithHeaders("Content-Type", "Authorization", "X-Correlation-ID", "X-Tenant-ID")
              .WithExposedHeaders("X-Correlation-ID", "X-Total-Count")
              .AllowCredentials()
              .SetPreflightMaxAge(TimeSpan.FromMinutes(10)); // Cache preflight for 10 min
    });

    // Strict policy for webhooks
    options.AddPolicy("WebhookOnly", policy =>
        policy.WithOrigins("https://webhook.partner.com")
              .WithMethods("POST")
              .WithHeaders("Content-Type", "X-Signature"));
});

// Apply globally
app.UseCors("FrontendPolicy");

// Or per-endpoint
app.MapGet("/api/employees", GetEmployees).RequireCors("FrontendPolicy");
```

---

## Q270. Refresh token rotation

```csharp
// Entity
public class RefreshToken
{
    public int Id { get; set; }
    public string Token { get; set; } = string.Empty; // Hashed
    public string FamilyId { get; set; } = string.Empty; // Detect reuse
    public int UserId { get; set; }
    public DateTime ExpiresAt { get; set; }
    public bool IsRevoked { get; set; }
    public string? ReplacedByToken { get; set; }
    public DateTime CreatedAt { get; set; }
}

// Service
public class RefreshTokenService
{
    public async Task<TokenResponse> RotateAsync(string rawRefreshToken, CancellationToken ct)
    {
        var tokenHash = ComputeSha256(rawRefreshToken);
        var storedToken = await _db.RefreshTokens
            .FirstOrDefaultAsync(t => t.Token == tokenHash, ct)
            ?? throw new SecurityException("Invalid refresh token");

        if (storedToken.IsRevoked)
        {
            // Token reuse detected â€” revoke entire family
            await _db.RefreshTokens
                .Where(t => t.FamilyId == storedToken.FamilyId)
                .ExecuteUpdateAsync(t => t.SetProperty(x => x.IsRevoked, true), ct);
            throw new SecurityException("Token reuse detected. All sessions revoked.");
        }

        if (storedToken.ExpiresAt < DateTime.UtcNow)
            throw new SecurityException("Refresh token expired");

        // Generate new tokens
        var newRawRefreshToken = Convert.ToBase64String(RandomNumberGenerator.GetBytes(64));
        var newTokenHash = ComputeSha256(newRawRefreshToken);

        storedToken.IsRevoked = true;
        storedToken.ReplacedByToken = newTokenHash;

        _db.RefreshTokens.Add(new RefreshToken
        {
            Token = newTokenHash,
            FamilyId = storedToken.FamilyId,
            UserId = storedToken.UserId,
            ExpiresAt = DateTime.UtcNow.AddDays(7),
            CreatedAt = DateTime.UtcNow
        });
        await _db.SaveChangesAsync(ct);

        return new TokenResponse
        {
            AccessToken = _jwtService.Generate(storedToken.UserId),
            RefreshToken = newRawRefreshToken // Return RAW token to client
        };
    }

    private static string ComputeSha256(string token)
    {
        var bytes = SHA256.HashData(Encoding.UTF8.GetBytes(token));
        return Convert.ToBase64String(bytes);
    }
}
```

---

## Q271. Validate uploads â€” reject oversized and wrong file types

```csharp
public class FileValidationService
{
    private static readonly Dictionary<string, byte[]> FileSignatures = new()
    {
        [".xlsx"] = new byte[] { 0x50, 0x4B, 0x03, 0x04 }, // PK header (ZIP)
        [".pdf"]  = new byte[] { 0x25, 0x50, 0x44, 0x46 }, // %PDF
        [".csv"]  = new byte[] { }                          // Text â€” no magic bytes
    };

    public async Task<ValidationResult> ValidateAsync(IFormFile file, 
        string[] allowedExtensions, long maxSizeBytes)
    {
        var errors = new List<string>();

        if (file.Length == 0) errors.Add("File is empty");
        if (file.Length > maxSizeBytes)
            errors.Add($"File exceeds maximum size of {maxSizeBytes / 1024 / 1024}MB");

        var ext = Path.GetExtension(file.FileName).ToLowerInvariant();
        if (!allowedExtensions.Contains(ext))
            errors.Add($"Extension '{ext}' not allowed. Allowed: {string.Join(", ", allowedExtensions)}");

        // Magic bytes check
        if (errors.Count == 0 && FileSignatures.TryGetValue(ext, out var signature) && signature.Length > 0)
        {
            await using var stream = file.OpenReadStream();
            var header = new byte[signature.Length];
            await stream.ReadAsync(header, 0, header.Length);
            if (!header.SequenceEqual(signature))
                errors.Add("File content does not match the declared file type");
        }

        return errors.Count == 0
            ? ValidationResult.Success
            : new ValidationResult(string.Join("; ", errors));
    }
}
```

---

## Q272. Move sensitive config out of source code â€” environment-based

```csharp
// Development: User Secrets (never committed to source control)
// dotnet user-secrets init
// dotnet user-secrets set "Jwt:SecretKey" "dev-only-secret-32chars-minimum!"

// appsettings.json â€” has placeholders only, committed to source control
{
  "Jwt": {
    "Issuer": "https://hrms.mycompany.com",
    "Audience": "hrms-api",
    "SecretKey": "" // Populated from environment or user secrets
  }
}

// appsettings.Development.json
{
  "Jwt": {
    "Issuer": "https://localhost:5001"
    // SecretKey comes from user secrets
  }
}

// Program.cs â€” configuration sources (later sources override earlier)
var builder = WebApplication.CreateBuilder(args);
// Default sources (already added by CreateBuilder):
// 1. appsettings.json
// 2. appsettings.{Environment}.json
// 3. User Secrets (Development only)
// 4. Environment variables
// 5. Command-line args

// Production: add Azure Key Vault
if (builder.Environment.IsProduction())
{
    builder.Configuration.AddAzureKeyVault(
        new Uri(builder.Configuration["KeyVault:Uri"]!),
        new DefaultAzureCredential());
}

// Validate required secrets at startup
var jwtKey = builder.Configuration["Jwt:SecretKey"];
if (string.IsNullOrEmpty(jwtKey) || jwtKey.Length < 32)
    throw new InvalidOperationException("Jwt:SecretKey is required and must be at least 32 characters");
```


---



# Coding Questions: Sections Eâ€“G + Senior Exercises (Q273â€“302 + Ex 1â€“4)

---

## Q273. IMemoryCache for employee details â€” absolute and sliding expiration

```csharp
public class CachedEmployeeService : IEmployeeService
{
    private readonly IEmployeeRepository _repo;
    private readonly IMemoryCache _cache;

    public CachedEmployeeService(IEmployeeRepository repo, IMemoryCache cache)
    {
        _repo = repo; _cache = cache;
    }

    public async Task<Employee?> GetByIdAsync(int id, CancellationToken ct = default)
    {
        var key = $"employee:{id}";

        return await _cache.GetOrCreateAsync(key, async entry =>
        {
            // Absolute: never cache longer than 60 minutes regardless of access
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(60);
            // Sliding: expire after 15 minutes of inactivity
            entry.SlidingExpiration = TimeSpan.FromMinutes(15);
            entry.Priority = CacheItemPriority.Normal;
            entry.Size = 1; // Required when SizeLimit is set
            
            return await _repo.GetByIdAsync(id, ct);
        });
    }

    public async Task InvalidateCacheAsync(int id)
    {
        _cache.Remove($"employee:{id}");
    }
}

// Register with size limit to prevent unbounded growth
builder.Services.AddMemoryCache(options =>
{
    options.SizeLimit = 2000;              // Max 2000 entries
    options.CompactionPercentage = 0.25;   // Remove 25% when limit hit
    options.ExpirationScanFrequency = TimeSpan.FromMinutes(5);
});
```

---

## Q274. Distributed caching with IDistributedCache and Redis

```csharp
// Registration
builder.Services.AddStackExchangeRedisCache(options =>
{
    options.Configuration = builder.Configuration.GetConnectionString("Redis");
    options.InstanceName = "hrms:"; // All keys prefixed with "hrms:"
});

public class DistributedEmployeeService
{
    private readonly IDistributedCache _cache;
    private readonly IEmployeeRepository _repo;
    private static readonly JsonSerializerOptions JsonOpts = new() { PropertyNameCaseInsensitive = true };

    public async Task<Employee?> GetByIdAsync(int id, CancellationToken ct)
    {
        var key = $"employee:{id}";
        
        var cached = await _cache.GetStringAsync(key, ct);
        if (cached != null)
            return JsonSerializer.Deserialize<Employee>(cached, JsonOpts);

        var employee = await _repo.GetByIdAsync(id, ct);
        if (employee != null)
        {
            await _cache.SetStringAsync(key, JsonSerializer.Serialize(employee), 
                new DistributedCacheEntryOptions
                {
                    AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(60),
                    SlidingExpiration = TimeSpan.FromMinutes(15)
                }, ct);
        }
        return employee;
    }

    public async Task InvalidateAsync(int id, CancellationToken ct)
        => await _cache.RemoveAsync($"employee:{id}", ct);
}
```

---

## Q275. Output caching for read-only endpoint

```csharp
// Registration (.NET 7+)
builder.Services.AddOutputCache(options =>
{
    options.AddBasePolicy(policy => policy.NoCache()); // Default: no cache
    
    options.AddPolicy("Employees", policy =>
        policy.Expire(TimeSpan.FromMinutes(5))
              .SetVaryByQuery("department", "page", "pageSize")
              .Tag("employees"));
    
    options.AddPolicy("EmployeeById", policy =>
        policy.Expire(TimeSpan.FromMinutes(30))
              .SetVaryByRouteValue("id")
              .Tag("employees"));
});

app.UseOutputCache();

// Apply to endpoints
app.MapGet("/api/employees", GetAllEmployees)
    .CacheOutput("Employees");

app.MapGet("/api/employees/{id}", GetEmployee)
    .CacheOutput("EmployeeById");

// Invalidate by tag (e.g., after an update)
public class EmployeeController : ControllerBase
{
    private readonly IOutputCacheStore _cacheStore;

    [HttpPut("{id}")]
    public async Task<IActionResult> Update(int id, UpdateEmployeeDto dto, CancellationToken ct)
    {
        await _service.UpdateAsync(id, dto, ct);
        await _cacheStore.EvictByTagAsync("employees", ct); // Invalidates all tagged entries
        return NoContent();
    }
}
```

---

## Q276. Invalidate employee cache after update

```csharp
public class EmployeeService : IEmployeeService
{
    private readonly IEmployeeRepository _repo;
    private readonly IMemoryCache _localCache;
    private readonly IDistributedCache _distributedCache;
    private readonly IOutputCacheStore _outputCache;

    public async Task UpdateAsync(int id, UpdateEmployeeDto dto, CancellationToken ct)
    {
        await _repo.UpdateAsync(id, dto, ct);
        await _repo.SaveChangesAsync(ct);
        
        // 1. Remove from local cache
        _localCache.Remove($"employee:{id}");
        
        // 2. Remove from distributed cache (Redis)
        await _distributedCache.RemoveAsync($"employee:{id}", ct);
        
        // 3. Invalidate output cache by tag
        await _outputCache.EvictByTagAsync("employees", ct);
        
        // 4. For multi-instance local caches: publish Redis event
        // await _redisPublisher.PublishAsync("cache:invalidate", $"employee:{id}");
    }
}
```

---

## Q277. Cache-aside pattern â€” cache first, DB on miss

```csharp
public class EmployeeReadService
{
    private readonly IDistributedCache _cache;
    private readonly IEmployeeRepository _repo;

    public async Task<Employee?> GetByIdAsync(int id, CancellationToken ct)
    {
        var key = $"employee:{id}";

        // 1. Try cache first
        var bytes = await _cache.GetAsync(key, ct);
        if (bytes != null)
            return JsonSerializer.Deserialize<Employee>(bytes);

        // 2. Cache miss â€” go to DB
        var employee = await _repo.GetByIdAsync(id, ct);

        // 3. Populate cache for next time
        if (employee != null)
        {
            var serialized = JsonSerializer.SerializeToUtf8Bytes(employee);
            await _cache.SetAsync(key, serialized, new DistributedCacheEntryOptions
            {
                AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30)
            }, ct);
        }

        return employee; // May be null if not found
    }
}
```

---

## Q278. Prevent multiple concurrent requests from doing same DB work

```csharp
public class CachePopulationService
{
    private readonly IDistributedCache _cache;
    private readonly IEmployeeRepository _repo;
    private readonly ConcurrentDictionary<string, SemaphoreSlim> _locks = new();

    public async Task<Employee?> GetByIdAsync(int id, CancellationToken ct)
    {
        var key = $"employee:{id}";

        // Fast path: check cache first (no lock needed)
        var bytes = await _cache.GetAsync(key, ct);
        if (bytes != null) return JsonSerializer.Deserialize<Employee>(bytes);

        // Slow path: acquire per-key lock
        var semaphore = _locks.GetOrAdd(key, _ => new SemaphoreSlim(1, 1));
        await semaphore.WaitAsync(ct);
        try
        {
            // Double-check inside the lock â€” another thread may have populated it
            bytes = await _cache.GetAsync(key, ct);
            if (bytes != null) return JsonSerializer.Deserialize<Employee>(bytes);

            // Only ONE thread reaches here for this key
            var employee = await _repo.GetByIdAsync(id, ct);
            if (employee != null)
            {
                var data = JsonSerializer.SerializeToUtf8Bytes(employee);
                await _cache.SetAsync(key, data, new DistributedCacheEntryOptions
                {
                    AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(30)
                }, ct);
            }
            return employee;
        }
        finally
        {
            semaphore.Release();
            _locks.TryRemove(key, out _);
        }
    }
}
```

---

## Q279. Refactor synchronous DB calls to async with cancellation tokens

```csharp
// BEFORE â€” synchronous
public class EmployeeService
{
    public Employee GetById(int id)
    {
        return _context.Employees.FirstOrDefault(e => e.Id == id); // Blocks thread!
    }

    public List<Employee> GetByDepartment(int deptId)
    {
        return _context.Employees.Where(e => e.DepartmentId == deptId).ToList();
    }
}

// AFTER â€” fully async with CancellationToken
public class EmployeeService
{
    public async Task<Employee?> GetByIdAsync(int id, CancellationToken ct = default)
        => await _context.Employees
            .AsNoTracking()
            .FirstOrDefaultAsync(e => e.Id == id, ct); // Frees thread during I/O

    public async Task<List<EmployeeDto>> GetByDepartmentAsync(int deptId, CancellationToken ct = default)
        => await _context.Employees
            .AsNoTracking()
            .Where(e => e.DepartmentId == deptId)
            .Select(e => new EmployeeDto { Id = e.Id, Name = e.Name }) // Project in SQL
            .ToListAsync(ct);

    public async Task<int> GetCountAsync(CancellationToken ct = default)
        => await _context.Employees.CountAsync(ct);
}

// Controller â€” pass HttpContext's CancellationToken
[HttpGet("{id}")]
public async Task<IActionResult> Get(int id, CancellationToken cancellationToken)
    => Ok(await _service.GetByIdAsync(id, cancellationToken));
```

---

## Q280. Task.WhenAll for concurrent calls with cancellation and partial failure handling

```csharp
public class EmployeeDashboardService
{
    public async Task<DashboardDto> GetDashboardAsync(int employeeId, CancellationToken ct)
    {
        using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
        cts.CancelAfter(TimeSpan.FromSeconds(10)); // Overall 10s timeout

        var employeeTask = GetEmployeeDataAsync(employeeId, cts.Token);
        var salaryTask   = GetSalaryDataAsync(employeeId, cts.Token);
        var benefitsTask = GetBenefitsDataAsync(employeeId, cts.Token);

        // Run all in parallel, don't throw on individual failures
        await Task.WhenAll(employeeTask, salaryTask, benefitsTask);

        // Check results individually â€” some may have failed
        var employee = employeeTask.IsCompletedSuccessfully ? await employeeTask : null;
        var salary   = salaryTask.IsCompletedSuccessfully ? await salaryTask : null;
        var benefits = benefitsTask.IsCompletedSuccessfully ? await benefitsTask : null;

        if (employee == null)
            throw new ServiceUnavailableException("Core employee data is unavailable");

        return new DashboardDto
        {
            Employee = employee,
            Salary = salary,
            Benefits = benefits,
            Warnings = BuildWarnings(salary, benefits)
        };
    }

    private async Task<EmployeeDto?> GetEmployeeDataAsync(int id, CancellationToken ct)
    {
        try { return await _employeeService.GetAsync(id, ct); }
        catch (Exception ex) { _logger.LogWarning(ex, "Employee service failed"); return null; }
    }

    private static List<string> BuildWarnings(SalaryDto? salary, BenefitsDto? benefits)
    {
        var warnings = new List<string>();
        if (salary == null) warnings.Add("Salary data temporarily unavailable");
        if (benefits == null) warnings.Add("Benefits data temporarily unavailable");
        return warnings;
    }
}
```

---

## Q281. Outbound HTTP client with timeout, error handling, and resilience

```csharp
// Typed client
public class PayrollServiceClient
{
    private readonly HttpClient _httpClient;
    private readonly ILogger<PayrollServiceClient> _logger;

    public PayrollServiceClient(HttpClient httpClient, ILogger<PayrollServiceClient> logger)
    {
        _httpClient = httpClient; _logger = logger;
    }

    public async Task<PayrollRecord?> GetPayrollAsync(int employeeId, CancellationToken ct)
    {
        try
        {
            var response = await _httpClient.GetAsync($"/api/payroll/{employeeId}", ct);
            
            return response.StatusCode switch
            {
                HttpStatusCode.OK => await response.Content.ReadFromJsonAsync<PayrollRecord>(ct),
                HttpStatusCode.NotFound => null,
                _ => throw new HttpRequestException(
                    $"Payroll service returned {(int)response.StatusCode}")
            };
        }
        catch (TaskCanceledException ex) when (!ct.IsCancellationRequested)
        {
            _logger.LogWarning(ex, "Payroll service timed out for employee {Id}", employeeId);
            throw new ServiceTimeoutException("Payroll service timed out");
        }
        catch (HttpRequestException ex)
        {
            _logger.LogError(ex, "Payroll service HTTP error for employee {Id}", employeeId);
            throw;
        }
    }
}

// Register with resilience
builder.Services.AddHttpClient<PayrollServiceClient>(client =>
{
    client.BaseAddress = new Uri(builder.Configuration["Services:Payroll:BaseUrl"]!);
    client.Timeout = TimeSpan.FromSeconds(30);
})
.AddResilienceHandler("payroll", pipeline =>
{
    pipeline.AddTimeout(TimeSpan.FromSeconds(10)); // Per-attempt timeout
    pipeline.AddRetry(new HttpRetryStrategyOptions
    {
        MaxRetryAttempts = 3,
        BackoffType = DelayBackoffType.Exponential,
        Delay = TimeSpan.FromMilliseconds(500),
        UseJitter = true,
        ShouldHandle = args => args.Outcome switch
        {
            { Exception: HttpRequestException or TaskCanceledException } => PredicateResult.True(),
            { Result.StatusCode: HttpStatusCode.ServiceUnavailable or HttpStatusCode.TooManyRequests } => PredicateResult.True(),
            _ => PredicateResult.False()
        }
    });
    pipeline.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
    {
        FailureRatio = 0.5,
        SamplingDuration = TimeSpan.FromSeconds(60),
        MinimumThroughput = 10,
        BreakDuration = TimeSpan.FromSeconds(30)
    });
});
```

---

## Q282. CancellationToken propagation through all layers

```csharp
// Controller â€” framework injects CancellationToken (honors client disconnect)
[HttpGet("{id}")]
public async Task<ActionResult<EmployeeDto>> Get(int id, CancellationToken cancellationToken)
{
    var employee = await _service.GetByIdAsync(id, cancellationToken); // Pass down
    return employee == null ? NotFound() : Ok(employee);
}

// Service layer â€” receives and propagates
public async Task<Employee?> GetByIdAsync(int id, CancellationToken ct)
{
    // Validate business rules
    await _validator.ValidateAndThrowAsync(id, ct); // Pass to validator
    return await _repo.GetByIdAsync(id, ct);        // Pass to repository
}

// Repository layer â€” propagates to EF Core
public async Task<Employee?> GetByIdAsync(int id, CancellationToken ct)
    => await _context.Employees
        .AsNoTracking()
        .FirstOrDefaultAsync(e => e.Id == id, ct); // EF Core respects cancellation

// HTTP client â€” propagates to downstream call
public async Task<SalaryDto?> GetSalaryAsync(int empId, CancellationToken ct)
    => await _httpClient.GetFromJsonAsync<SalaryDto>($"/salary/{empId}", ct);

// If client disconnects â†’ ct is cancelled â†’ EF Core and HttpClient abort â†’ no wasted resources
```

---

## Q283. EF Core with AsNoTracking for read-only operations

```csharp
public class EfEmployeeRepository : IEmployeeRepository
{
    private readonly HrDbContext _context;

    // READ â€” AsNoTracking for better performance
    public async Task<Employee?> GetByIdAsync(int id, CancellationToken ct)
        => await _context.Employees
            .AsNoTracking()                    // No change tracking overhead
            .Include(e => e.Department)        // JOIN for department name
            .FirstOrDefaultAsync(e => e.Id == id, ct);

    public async Task<List<EmployeeDto>> GetPagedAsync(int page, int size, CancellationToken ct)
        => await _context.Employees
            .AsNoTracking()
            .OrderBy(e => e.Name)
            .Skip((page - 1) * size)
            .Take(size)
            .Select(e => new EmployeeDto          // Project â†’ only needed columns from DB
            {
                Id = e.Id,
                Name = e.Name,
                Department = e.Department.Name
            })
            .ToListAsync(ct);

    // WRITE â€” tracking needed for updates
    public async Task<Employee?> GetByIdForUpdateAsync(int id, CancellationToken ct)
        => await _context.Employees              // No AsNoTracking â€” track changes
            .FirstOrDefaultAsync(e => e.Id == id, ct);

    public async Task AddAsync(Employee employee, CancellationToken ct)
        => await _context.Employees.AddAsync(employee, ct);

    public Task SaveChangesAsync(CancellationToken ct)
        => _context.SaveChangesAsync(ct);
}
```

---

## Q284. Same operation with Dapper â€” comparison

```csharp
// EF Core
public async Task<Employee?> GetByIdAsync(int id, CancellationToken ct)
    => await _context.Employees
        .AsNoTracking()
        .Include(e => e.Department)
        .FirstOrDefaultAsync(e => e.Id == id, ct);

// Dapper â€” same result, more control over SQL
public async Task<Employee?> GetByIdWithDapperAsync(int id, CancellationToken ct)
{
    await using var conn = new SqlConnection(_connectionString);
    
    const string sql = @"
        SELECT e.Id, e.Name, e.Email, d.Name AS DepartmentName
        FROM Employees e
        INNER JOIN Departments d ON e.DepartmentId = d.Id
        WHERE e.Id = @Id";

    return await conn.QueryFirstOrDefaultAsync<Employee>(
        new CommandDefinition(sql, new { Id = id }, cancellationToken: ct));
}

/*
Trade-offs:
â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¬â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
â”‚ Feature          â”‚ EF Core                     â”‚ Dapper                       â”‚
â”œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¼â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”¤
â”‚ Boilerplate      â”‚ Minimal (LINQ)              â”‚ Manual SQL                   â”‚
â”‚ Performance      â”‚ Good (near Dapper w/ proj)  â”‚ Slightly faster              â”‚
â”‚ Complex queries  â”‚ LINQ can be verbose         â”‚ Full SQL control              â”‚
â”‚ Migrations       â”‚ Built-in                    â”‚ Manual (FluentMigrator etc.) â”‚
â”‚ Tracking         â”‚ Built-in UoW                â”‚ Manual                       â”‚
â”‚ Type safety      â”‚ Compile-time LINQ           â”‚ Runtime string SQL           â”‚
â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”´â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
*/
```

---

## Q285. Bulk import service for large CSV/Excel file in batches

```csharp
public class BulkImportService
{
    private readonly IServiceScopeFactory _scopeFactory;
    private const int BatchSize = 1000;

    public async Task ImportFromCsvAsync(Stream csvStream, Guid jobId, CancellationToken ct)
    {
        await UpdateJobStatusAsync(jobId, "Processing", ct);
        var lineNumber = 0;
        var errors = new List<ImportError>();
        var batch = new List<EmployeeRow>(BatchSize);

        using var reader = new StreamReader(csvStream);
        await reader.ReadLineAsync(ct); // Skip header

        while (!reader.EndOfStream && !ct.IsCancellationRequested)
        {
            lineNumber++;
            var line = await reader.ReadLineAsync(ct);
            if (string.IsNullOrWhiteSpace(line)) continue;

            var row = ParseCsvLine(lineNumber, line);
            var rowErrors = ValidateRow(row);

            if (rowErrors.Any())
                errors.AddRange(rowErrors.Select(e => new ImportError(lineNumber, e)));
            else
                batch.Add(row);

            if (batch.Count >= BatchSize)
            {
                await ProcessBatchAsync(batch, jobId, ct);
                batch.Clear();
                await UpdateProgressAsync(jobId, lineNumber, ct);
            }
        }

        if (batch.Any())
            await ProcessBatchAsync(batch, jobId, ct); // Last partial batch

        await SaveErrorsAsync(jobId, errors, ct);
        await UpdateJobStatusAsync(jobId, "Completed", ct);
    }

    private async Task ProcessBatchAsync(List<EmployeeRow> batch, Guid jobId, CancellationToken ct)
    {
        using var scope = _scopeFactory.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<HrDbContext>();

        var employees = batch.Select(r => new Employee
        {
            Name = r.Name,
            Email = r.Email,
            DepartmentId = r.DepartmentId,
            CreatedAt = DateTime.UtcNow
        }).ToList();

        await db.Employees.AddRangeAsync(employees, ct);
        await db.SaveChangesAsync(ct);
    }
}
```

---

## Q286. SqlBulkCopy for high-volume insertion

```csharp
public class SqlBulkImportService
{
    private readonly string _connectionString;

    public async Task BulkInsertAsync(IEnumerable<Employee> employees, CancellationToken ct)
    {
        var table = CreateDataTable(employees);

        await using var conn = new SqlConnection(_connectionString);
        await conn.OpenAsync(ct);

        await using var transaction = conn.BeginTransaction();
        try
        {
            using var bulkCopy = new SqlBulkCopy(conn, SqlBulkCopyOptions.Default, transaction)
            {
                DestinationTableName = "dbo.Employees",
                BatchSize = 5000,           // Rows per network batch
                BulkCopyTimeout = 300,      // 5 minutes timeout
                EnableStreaming = true,      // Reduces memory for large datasets
                NotifyAfter = 10000         // Fire event every 10K rows
            };

            bulkCopy.SqlRowsCopied += (_, e) =>
                Console.WriteLine($"Copied {e.RowsCopied:N0} rows...");

            bulkCopy.ColumnMappings.Add("Name", "Name");
            bulkCopy.ColumnMappings.Add("Email", "Email");
            bulkCopy.ColumnMappings.Add("DepartmentId", "DepartmentId");
            bulkCopy.ColumnMappings.Add("CreatedAt", "CreatedAt");

            await bulkCopy.WriteToServerAsync(table, ct);
            await transaction.CommitAsync(ct);
        }
        catch
        {
            await transaction.RollbackAsync(ct);
            throw;
        }
    }

    private static DataTable CreateDataTable(IEnumerable<Employee> employees)
    {
        var table = new DataTable();
        table.Columns.Add("Name", typeof(string));
        table.Columns.Add("Email", typeof(string));
        table.Columns.Add("DepartmentId", typeof(int));
        table.Columns.Add("CreatedAt", typeof(DateTime));

        foreach (var emp in employees)
            table.Rows.Add(emp.Name, emp.Email, emp.DepartmentId, DateTime.UtcNow);

        return table;
    }
}
```

---

## Q289. Prevent duplicate employee registration â€” concurrent requests

```csharp
// Database unique constraint + exception handling
public class Employee
{
    public int Id { get; set; }
    public string Email { get; set; } = string.Empty; // Unique index in DB
}

// In EF Core model builder or migration
modelBuilder.Entity<Employee>()
    .HasIndex(e => e.Email)
    .IsUnique();

// Service handles the unique constraint violation
public async Task<Employee> CreateAsync(CreateEmployeeDto dto, CancellationToken ct)
{
    var employee = new Employee { Name = dto.Name, Email = dto.Email };
    _context.Employees.Add(employee);

    try
    {
        await _context.SaveChangesAsync(ct);
        return employee;
    }
    catch (DbUpdateException ex) when (IsDuplicateKeyException(ex))
    {
        throw new ConflictException($"Employee with email '{dto.Email}' already exists");
    }
}

private static bool IsDuplicateKeyException(DbUpdateException ex)
    => ex.InnerException?.Message.Contains("UNIQUE constraint") == true
    || ex.InnerException?.Message.Contains("duplicate key") == true;

// Controller returns 409
catch (ConflictException ex) => Conflict(new ProblemDetails { Detail = ex.Message });
```

---

## Q291. Optimistic concurrency in EF Core â€” return conflict response

```csharp
// Entity
public class Employee
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    [Timestamp]
    public byte[] RowVersion { get; set; } = Array.Empty<byte>();
}

// Service
public async Task<UpdateResult> UpdateAsync(int id, UpdateEmployeeDto dto, CancellationToken ct)
{
    var employee = await _context.Employees
        .FirstOrDefaultAsync(e => e.Id == id, ct);
    
    if (employee == null) return UpdateResult.NotFound;

    employee.Name = dto.Name;
    employee.Email = dto.Email;

    // Set original RowVersion â€” EF Core uses this in WHERE clause
    _context.Entry(employee)
        .OriginalValues["RowVersion"] = dto.RowVersion;

    try
    {
        await _context.SaveChangesAsync(ct);
        return UpdateResult.Success;
    }
    catch (DbUpdateConcurrencyException)
    {
        return UpdateResult.Conflict;
    }
}

// Controller
[HttpPut("{id}")]
public async Task<IActionResult> Update(int id, UpdateEmployeeDto dto, CancellationToken ct)
{
    var result = await _service.UpdateAsync(id, dto, ct);
    return result switch
    {
        UpdateResult.Success  => NoContent(),
        UpdateResult.NotFound => NotFound(),
        UpdateResult.Conflict => Conflict(new ProblemDetails
        {
            Status = 409,
            Detail = "The record was modified by another user. Please reload and retry.",
            Extensions = { ["conflictType"] = "concurrency" }
        }),
        _ => StatusCode(500)
    };
}
```

---

## Q292. Large exports without loading all records in memory

```csharp
// Stream using IAsyncEnumerable â€” one row at a time
[HttpGet("employees/export")]
public async IAsyncEnumerable<EmployeeExportDto> ExportEmployees(
    [FromQuery] int? departmentId,
    [EnumeratorCancellation] CancellationToken ct)
{
    var query = _context.Employees
        .AsNoTracking()
        .AsQueryable();

    if (departmentId.HasValue)
        query = query.Where(e => e.DepartmentId == departmentId);

    await foreach (var employee in query
        .OrderBy(e => e.Name)
        .Select(e => new EmployeeExportDto { Id = e.Id, Name = e.Name, Email = e.Email })
        .AsAsyncEnumerable()
        .WithCancellation(ct))
    {
        yield return employee; // Streamed as JSON array items, one at a time
    }
}

// CSV streaming export
[HttpGet("employees/export/csv")]
public async Task ExportCsv(CancellationToken ct)
{
    Response.ContentType = "text/csv";
    Response.Headers.ContentDisposition = "attachment; filename=\"employees.csv\"";
    Response.Headers.CacheControl = "no-store";

    await using var writer = new StreamWriter(Response.Body, leaveOpen: true);
    await writer.WriteLineAsync("Id,Name,Email,Department");

    await foreach (var emp in _context.Employees
        .AsNoTracking()
        .Select(e => new { e.Id, e.Name, e.Email, Dept = e.Department.Name })
        .AsAsyncEnumerable()
        .WithCancellation(ct))
    {
        await writer.WriteLineAsync($"{emp.Id},{EscapeCsv(emp.Name)},{EscapeCsv(emp.Email)},{EscapeCsv(emp.Dept)}");
    }
}

private static string EscapeCsv(string value)
    => value.Contains(',') || value.Contains('"')
        ? $"\"{value.Replace("\"", "\"\"")}\""
        : value;
```

---

## Q293. Refactor controller business logic into service + repository

```csharp
// BEFORE â€” fat controller
[HttpPost("{id}/transfer")]
public async Task<IActionResult> Transfer(int id, TransferDto dto)
{
    var emp = _db.Employees.Find(id); // DB in controller
    if (emp == null) return NotFound();
    var dept = _db.Departments.Find(dto.DepartmentId);
    if (dept == null) return BadRequest("Invalid department");
    if (dept.CurrentHeadcount >= dept.MaxHeadcount) return BadRequest("Department full");
    emp.DepartmentId = dto.DepartmentId;
    dept.CurrentHeadcount++;
    _db.SaveChanges();
    return Ok();
}

// AFTER â€” thin controller
[HttpPost("{id}/transfer")]
public async Task<IActionResult> Transfer(int id, TransferDto dto, CancellationToken ct)
    => await _mediator.Send(new TransferEmployeeCommand(id, dto.DepartmentId), ct) switch
    {
        TransferResult.Success => NoContent(),
        TransferResult.EmployeeNotFound => NotFound(),
        TransferResult.DepartmentFull => Conflict(new ProblemDetails { Detail = "Department is at capacity" }),
        _ => StatusCode(500)
    };

// Application layer command handler
public class TransferEmployeeHandler : IRequestHandler<TransferEmployeeCommand, TransferResult>
{
    public async Task<TransferResult> Handle(TransferEmployeeCommand cmd, CancellationToken ct)
    {
        var employee = await _repo.GetByIdAsync(cmd.EmployeeId, ct);
        if (employee == null) return TransferResult.EmployeeNotFound;

        var dept = await _deptRepo.GetByIdAsync(cmd.DepartmentId, ct);
        if (dept == null) return TransferResult.DepartmentFull;

        employee.Transfer(cmd.DepartmentId); // Domain method â€” validates rules
        await _uow.SaveChangesAsync(ct);
        await _events.PublishAsync(new EmployeeTransferred(cmd.EmployeeId, cmd.DepartmentId), ct);
        return TransferResult.Success;
    }
}
```

---

## Q294. CQRS command and handler with MediatR

```csharp
// Command with validation
public record CreateEmployeeCommand(string Name, string Email, int DepartmentId) 
    : IRequest<Result<int>>;

public class CreateEmployeeValidator : AbstractValidator<CreateEmployeeCommand>
{
    public CreateEmployeeValidator(IEmployeeRepository repo)
    {
        RuleFor(x => x.Name).NotEmpty().MaximumLength(100);
        RuleFor(x => x.Email).NotEmpty().EmailAddress()
            .MustAsync(async (email, ct) => !await repo.EmailExistsAsync(email, ct))
            .WithMessage("Email already registered");
        RuleFor(x => x.DepartmentId).GreaterThan(0);
    }
}

// Validation pipeline behavior
public class ValidationBehavior<TRequest, TResponse> : IPipelineBehavior<TRequest, TResponse>
    where TRequest : IRequest<TResponse>
{
    private readonly IEnumerable<IValidator<TRequest>> _validators;

    public async Task<TResponse> Handle(TRequest request, 
        RequestHandlerDelegate<TResponse> next, CancellationToken ct)
    {
        var failures = (await Task.WhenAll(
            _validators.Select(v => v.ValidateAsync(request, ct))))
            .SelectMany(r => r.Errors)
            .Where(f => f != null)
            .ToList();

        if (failures.Any())
            throw new ValidationException(failures);

        return await next();
    }
}

// Handler
public class CreateEmployeeHandler : IRequestHandler<CreateEmployeeCommand, Result<int>>
{
    private readonly IEmployeeRepository _repo;
    private readonly IUnitOfWork _uow;

    public async Task<Result<int>> Handle(CreateEmployeeCommand cmd, CancellationToken ct)
    {
        var employee = new Employee(cmd.Name, cmd.Email, cmd.DepartmentId);
        await _repo.AddAsync(employee, ct);
        await _uow.SaveChangesAsync(ct);
        return Result.Success(employee.Id);
    }
}

// Registration
builder.Services.AddMediatR(cfg =>
{
    cfg.RegisterServicesFromAssembly(typeof(Program).Assembly);
    cfg.AddBehavior(typeof(IPipelineBehavior<,>), typeof(ValidationBehavior<,>));
});
```

---

## Q296. Integration tests with WebApplicationFactory

```csharp
public class EmployeesApiIntegrationTests : IClassFixture<CustomWebApplicationFactory>
{
    private readonly HttpClient _client;

    public EmployeesApiIntegrationTests(CustomWebApplicationFactory factory)
    {
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task GetEmployee_Returns200_WhenEmployeeExists()
    {
        var response = await _client.GetAsync("/api/employees/1");
        
        response.StatusCode.Should().Be(HttpStatusCode.OK);
        var employee = await response.Content.ReadFromJsonAsync<EmployeeDto>();
        employee.Should().NotBeNull();
        employee!.Id.Should().Be(1);
    }

    [Fact]
    public async Task CreateEmployee_Returns409_WhenEmailDuplicate()
    {
        var dto = new { Name = "John", Email = "existing@test.com", DepartmentId = 1 };
        
        var response = await _client.PostAsJsonAsync("/api/employees", dto);
        
        response.StatusCode.Should().Be(HttpStatusCode.Conflict);
    }
}

public class CustomWebApplicationFactory : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.ConfigureTestServices(services =>
        {
            // Replace real DB with in-memory test DB
            services.RemoveAll<DbContextOptions<HrDbContext>>();
            services.AddDbContext<HrDbContext>(options =>
                options.UseInMemoryDatabase($"TestDb_{Guid.NewGuid()}"));

            // Replace external HTTP clients with mocks
            services.RemoveAll<IExternalApiClient>();
            services.AddSingleton<IExternalApiClient>(new MockExternalApiClient());

            // Seed test data
            var sp = services.BuildServiceProvider();
            using var scope = sp.CreateScope();
            var db = scope.ServiceProvider.GetRequiredService<HrDbContext>();
            db.Database.EnsureCreated();
            SeedTestData(db);
        });
    }

    private static void SeedTestData(HrDbContext db)
    {
        db.Employees.AddRange(
            new Employee { Id = 1, Name = "Test User", Email = "existing@test.com", DepartmentId = 1 }
        );
        db.SaveChanges();
    }
}
```

---

## Q297. Health check â€” liveness vs readiness

```csharp
// Registration
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: new[] { "live" })
    .AddSqlServer(connectionString, name: "database", tags: new[] { "ready" })
    .AddRedis(redisConnection, name: "redis", tags: new[] { "ready" })
    .AddCheck<ExternalApiHealthCheck>("external-api", tags: new[] { "ready" });

// Liveness â€” is the app running? (restart if fails)
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("live"),
    ResponseWriter = (ctx, report) =>
    {
        ctx.Response.ContentType = "application/json";
        return ctx.Response.WriteAsync("{\"status\":\"" + report.Status + "\"}");
    }
});

// Readiness â€” can it serve traffic? (remove from LB if fails)
app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("ready"),
    ResponseWriter = UIResponseWriter.WriteHealthCheckUIResponse
});

// Custom health check
public class ExternalApiHealthCheck : IHealthCheck
{
    private readonly HttpClient _http;

    public async Task<HealthCheckResult> CheckHealthAsync(
        HealthCheckContext context, CancellationToken ct)
    {
        try
        {
            var response = await _http.GetAsync("/health", ct);
            return response.IsSuccessStatusCode
                ? HealthCheckResult.Healthy()
                : HealthCheckResult.Degraded($"External API returned {(int)response.StatusCode}");
        }
        catch (Exception ex)
        {
            return HealthCheckResult.Unhealthy("External API unreachable", ex);
        }
    }
}
```

---

## Q298. Retry and circuit breaker for outbound HTTP

(See Q281 above for full implementation. Key pattern:)
```csharp
.AddResilienceHandler("pipeline", pipeline =>
{
    pipeline.AddTimeout(TimeSpan.FromSeconds(10));  // Per-attempt timeout
    pipeline.AddRetry(new HttpRetryStrategyOptions  // 3 exponential retries
    {
        MaxRetryAttempts = 3,
        BackoffType = DelayBackoffType.Exponential,
        Delay = TimeSpan.FromSeconds(1),
        UseJitter = true,
        ShouldHandle = args => ValueTask.FromResult(
            args.Outcome.Exception is HttpRequestException
            || args.Outcome.Result?.StatusCode is HttpStatusCode.ServiceUnavailable
                or HttpStatusCode.TooManyRequests)
    });
    pipeline.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions // Open after 50% failure
    {
        FailureRatio = 0.5,
        SamplingDuration = TimeSpan.FromSeconds(30),
        MinimumThroughput = 10,
        BreakDuration = TimeSpan.FromSeconds(30)
    });
});
```

---

## Q300. Write business record and outbox event in same transaction

```csharp
public class EmployeeCreationService
{
    private readonly HrDbContext _context;

    public async Task<Employee> CreateWithEventAsync(CreateEmployeeDto dto, CancellationToken ct)
    {
        await using var tx = await _context.Database.BeginTransactionAsync(ct);
        try
        {
            // 1. Create the business entity
            var employee = new Employee
            {
                Name = dto.Name,
                Email = dto.Email,
                DepartmentId = dto.DepartmentId,
                CreatedAt = DateTime.UtcNow
            };
            _context.Employees.Add(employee);

            // 2. Save to generate the ID
            await _context.SaveChangesAsync(ct);

            // 3. Create outbox entry (same transaction, same DB, guaranteed atomicity)
            var outbox = new OutboxMessage
            {
                Id = Guid.NewGuid(),
                EventType = "EmployeeCreated",
                Payload = JsonSerializer.Serialize(new
                {
                    EmployeeId = employee.Id,
                    employee.Name,
                    employee.Email,
                    Timestamp = DateTime.UtcNow
                }),
                CreatedAt = DateTime.UtcNow
            };
            _context.OutboxMessages.Add(outbox);

            await _context.SaveChangesAsync(ct);
            await tx.CommitAsync(ct);
            return employee;
        }
        catch
        {
            await tx.RollbackAsync(ct);
            throw;
        }
    }
}
```

---

## Q301. Structured logging and distributed trace correlation

```csharp
// Program.cs â€” OpenTelemetry + Serilog
builder.Host.UseSerilog((ctx, cfg) => cfg
    .ReadFrom.Configuration(ctx.Configuration)
    .Enrich.FromLogContext()
    .Enrich.WithProperty("Service", "EmployeeApi")
    .Enrich.WithProperty("Environment", ctx.HostingEnvironment.EnvironmentName)
    .WriteTo.Console(new JsonFormatter())
    .WriteTo.OpenTelemetry());

builder.Services.AddOpenTelemetry()
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation(opts =>
        {
            opts.EnrichWithHttpRequest = (activity, request) =>
            {
                activity.SetTag("user.id", request.HttpContext.User.FindFirst(ClaimTypes.NameIdentifier)?.Value);
                activity.SetTag("tenant.id", request.HttpContext.User.FindFirst("TenantId")?.Value);
            };
        })
        .AddHttpClientInstrumentation()
        .AddEntityFrameworkCoreInstrumentation()
        .AddOtlpExporter());

// Usage â€” trace ID is automatically propagated via W3C TraceContext headers
[HttpGet("{id}")]
public async Task<IActionResult> Get(int id, CancellationToken ct)
{
    using var activity = Activity.Current;
    activity?.SetTag("employee.id", id);
    
    _logger.LogInformation("Fetching employee {EmployeeId}", id); // TraceId auto-attached by OTel
    
    var employee = await _service.GetByIdAsync(id, ct);
    return employee == null ? NotFound() : Ok(employee);
}

// HTTP client to downstream service â€” W3C trace propagated automatically by OTel
public async Task<SalaryDto?> GetSalaryAsync(int empId, CancellationToken ct)
    => await _httpClient.GetFromJsonAsync<SalaryDto>($"/salary/{empId}", ct);
// Outgoing request includes: traceparent: 00-{traceId}-{spanId}-01
```

---

## Senior Exercise 1: Employee Management API

**Complete design summary:**

```csharp
// Key components:
// 1. JWT auth with department claim
// 2. DepartmentAccessHandler for resource-level auth
// 3. EF Core with optimistic concurrency (RowVersion)
// 4. Output Cache with per-department keys
// 5. Global exception middleware â†’ ProblemDetails

// Prevent unauthorized access:
[Authorize(Policy = "DepartmentAccess")]
[HttpGet("{id}")]
public async Task<IActionResult> Get(int id) { }

// Prevent concurrent overwrites:
// Entity has [Timestamp] RowVersion
// Client must send RowVersion back with updates
// DbUpdateConcurrencyException â†’ 409 Conflict

// Test without production DB:
// WebApplicationFactory + InMemoryDatabase + seeded test data

// Caching without stale/unauthorized data:
var cacheKey = $"emp:t{tenantId}:d{deptId}:{empId}"; // Tenant + dept in key
// Invalidate on update: _outputCacheStore.EvictByTagAsync("employees");
```

---

## Senior Exercise 2: High-volume Employee Import

**Design:**
```
Upload â†’ Azure Blob â†’ Return Job ID (202) â†’ Background Worker processes:
  Parse CSV in streaming mode
  Validate batches (check duplicates: one DB query per batch, not per row)
  SqlBulkCopy for valid rows (batch size: 5000)
  Save errors to error table
  Update checkpoint every batch (resume if restart)
  Client polls /api/jobs/{id}

Why SqlBulkCopy: 500K rows â‰ˆ 15-30s vs EF Core â‰ˆ 10+ minutes
Restart handling: LastProcessedRow stored in DB, resume from checkpoint
Retry without duplication: Idempotency via unique index on email + error tracking
Progress: Update ImportJob.ProcessedRows after each batch
```

---

## Senior Exercise 3: Slow API Investigation

**Diagnosis tree:**
```
Tool: OpenTelemetry traces â†’ Jaeger/Grafana Tempo
Find: Which span takes the most time?

â†’ DB span slow? 
   Check: EXPLAIN/query plan, indexes, N+1 queries, parameter sniffing
â†’ HTTP client span slow?
   Check: Circuit breaker open? DNS stale? Network latency?
â†’ Application span slow?
   Check: CPU (dotnet-trace), allocation (memory profiler), sync-over-async

3 sequential downstream calls â†’ parallelize with Task.WhenAll
Add: per-call timeout (10s), circuit breaker, cache (5-30 min), fallback response

Metrics to collect:
  - P99 latency per endpoint per service
  - DB connection pool usage
  - Thread pool queue length
  - Cache hit ratio
```

---

## Senior Exercise 4: Production-grade Employee Onboarding API

**Full design:**

```csharp
[HttpPost("onboard")]
public async Task<IActionResult> Onboard(
    [FromHeader(Name = "Idempotency-Key")] string idempotencyKey,
    OnboardEmployeeDto dto, CancellationToken ct)
{
    // 1. Check idempotency key â€” return previous result if duplicate
    var existing = await _idempotencyStore.GetAsync<OnboardingResult>(idempotencyKey, ct);
    if (existing != null) return Accepted(existing);

    // 2. Create employee + outbox event in ONE transaction
    var result = await _onboardingService.OnboardAsync(idempotencyKey, dto, ct);
    
    // 3. Store result for idempotency (24h)
    await _idempotencyStore.SetAsync(idempotencyKey, result, TimeSpan.FromHours(24), ct);
    
    return Accepted(result);
}

// Onboarding service with Outbox pattern
public async Task<OnboardingResult> OnboardAsync(string idempotencyKey, OnboardEmployeeDto dto, CancellationToken ct)
{
    await using var tx = await _db.Database.BeginTransactionAsync(ct);
    
    var employee = new Employee { Name = dto.Name, Email = dto.Email };
    _db.Employees.Add(employee);
    
    _db.OutboxMessages.Add(new OutboxMessage   // Same transaction!
    {
        EventType = "EmployeeOnboarded",
        Payload = JsonSerializer.Serialize(new { employee.Id, dto.StartDate })
    });
    
    await _db.SaveChangesAsync(ct);
    await tx.CommitAsync(ct);
    
    // OutboxPublisher background service publishes event asynchronously
    return new OnboardingResult { EmployeeId = employee.Id, Status = "Processing" };
}

// Downstream services (AD account, equipment) via message bus â€” not HTTP
// Reason: HTTP = synchronous coupling, failure propagates immediately
// Message bus = async, downstream services can be down and process when they recover

// Retries are safe because:
// 1. Idempotency key prevents duplicate employee records
// 2. Outbox ensures event is delivered exactly once (inbox pattern on consumer side)
```


---

