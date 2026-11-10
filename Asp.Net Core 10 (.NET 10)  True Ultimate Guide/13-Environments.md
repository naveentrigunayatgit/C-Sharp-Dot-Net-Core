# 1️⃣3️⃣ Environments

---

## 13.1 What are Environments?

### 🧒 Simple Explanation
When building an application, you run it in different stages:
1. **Development (Local PC):** Show detailed yellow-screen error pages, use local mock databases, reload on changes.
2. **Staging (Testing Server):** Test with real-world infrastructure before going live to real users.
3. **Production (Live Public Server):** Hide internal stack traces, show friendly error pages, connect to live secure production databases.

In ASP.NET Core, the current environment is controlled by the **`ASPNETCORE_ENVIRONMENT`** variable!

```
ASPNETCORE_ENVIRONMENT:
  ├── "Development"
  ├── "Staging"
  └── "Production"
```

---

## 13.2 Setting the Environment

### 1. In `launchSettings.json` (Local Development)
```json
"Kestrel": {
  "commandName": "Project",
  "environmentVariables": {
    "ASPNETCORE_ENVIRONMENT": "Development"
  }
}
```

### 2. In CLI
```bash
dotnet run --environment Production
```

### 3. In Windows / Linux OS System Variables
Set `ASPNETCORE_ENVIRONMENT = Production` globally on your cloud/VPS host.

---

## 13.3 Checking Environment in Code (`IWebHostEnvironment`)

Inject **`IWebHostEnvironment`** anywhere in your application:

```csharp
public class HomeController : Controller
{
    private readonly IWebHostEnvironment _env;

    public HomeController(IWebHostEnvironment env)
    {
        _env = env;
    }

    [Route("/")]
    public IActionResult Index()
    {
        if (_env.IsDevelopment())
        {
            ViewBag.Message = "Running in Local Developer Mode 💻";
        }
        else if (_env.IsProduction())
        {
            ViewBag.Message = "Running in Live Production 🚀";
        }
        return View();
    }
}
```

---

## 13.4 Environment Tag Helper

In Razor views, show or hide HTML tags based on the active environment:

```html
<!-- Load raw unminified scripts during development: -->
<environment include="Development">
    <link rel="stylesheet" href="~/css/bootstrap.css" />
    <script src="~/js/site.js"></script>
    <div class="alert alert-warning">Dev Banner: Debugging Enabled</div>
</environment>

<!-- Load bundled & minified CDN scripts in Staging or Production: -->
<environment exclude="Development">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" />
    <script src="~/js/site.min.js"></script>
</environment>
```

---

### 🎯 Interview Questions & Answers

1. **What is the default environment in ASP.NET Core if none is set?**
   *Answer:* It defaults to `Production`.
2. **How do you check if the app is running in Development in C#?**
   *Answer:* Inject `IWebHostEnvironment` and call `env.IsDevelopment()`.
3. **What is the purpose of the `<environment>` tag helper?**
   *Answer:* It conditionally renders markup (such as unminified debug scripts vs CDN production bundles) based on whether the current environment matches `include` or `exclude`.
