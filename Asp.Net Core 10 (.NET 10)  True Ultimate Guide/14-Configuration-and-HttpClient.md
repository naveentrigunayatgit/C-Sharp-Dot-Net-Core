# 1️⃣4️⃣ Configuration & HttpClient

---

## 14.1 Configuration Basics (`appsettings.json`)

### 🧒 Simple Explanation
Never hardcode connection strings, API keys, or timeout values in C# code!
If an API key changes, you'd have to recompile and redeploy your entire application.
Instead, store application settings in **`appsettings.json`**.

```json
{
  "WeatherApi": {
    "BaseUrl": "https://api.weather.com",
    "ApiKey": "secret-key-12345",
    "TimeoutSeconds": 30
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information"
    }
  }
}
```

### 📂 Hierarchical Configuration & Overriding Order
ASP.NET Core loads configuration sources in this priority (later sources override earlier ones!):
1. `appsettings.json`
2. `appsettings.{Environment}.json` (e.g. `appsettings.Development.json`)
3. User Secrets (in Development only)
4. Environment Variables
5. Command Line arguments

---

## 14.2 Reading Configuration via `IConfiguration`

Inject `IConfiguration` into your controllers:

```csharp
public class WeatherController : Controller
{
    private readonly IConfiguration _configuration;

    public WeatherController(IConfiguration configuration)
    {
        _configuration = configuration;
    }

    [Route("weather")]
    public IActionResult GetWeather()
    {
        // 1. Using indexer with colon ":" for nested JSON keys:
        string? apiKey = _configuration["WeatherApi:ApiKey"];

        // 2. Using GetValue<T> for automatic type conversion:
        int timeout = _configuration.GetValue<int>("WeatherApi:TimeoutSeconds", 15);

        return Content($"Key: {apiKey}, Timeout: {timeout}s");
    }
}
```

---

## 14.3 The Options Pattern (`IOptions<T>`) ⭐ (Best Practice)

### 🧒 Why?
Instead of manually typing `"WeatherApi:BaseUrl"` strings in every controller, bind the JSON section directly to a strongly typed C# class!

```csharp
// 1. Strongly typed options class
public class WeatherApiOptions
{
    public string? BaseUrl { get; set; }
    public string? ApiKey { get; set; }
    public int TimeoutSeconds { get; set; }
}

// 2. Program.cs - Bind section to class
builder.Services.Configure<WeatherApiOptions>(
    builder.Configuration.GetSection("WeatherApi")
);

// 3. Controller - Inject IOptions<T>
public class WeatherController : Controller
{
    private readonly WeatherApiOptions _options;

    public WeatherController(IOptions<WeatherApiOptions> options)
    {
        _options = options.Value;
    }

    public IActionResult Index()
    {
        return Content($"Calling: {_options.BaseUrl} with key: {_options.ApiKey}");
    }
}
```

### 🔄 Options Lifetime Variations
- **`IOptions<T>`**: Singleton lifetime. Does not reload if `appsettings.json` changes while app is running.
- **`IOptionsSnapshot<T>`**: Scoped lifetime. Reloads configuration values on every new HTTP request!
- **`IOptionsMonitor<T>`**: Singleton lifetime that provides real-time change notifications via `CurrentValue`.

---

## 14.4 User Secrets Manager 🔒

### 🧒 The Danger of Git
If you commit your real database passwords or payment gateway keys into `appsettings.json` and push to GitHub, hackers can steal your credentials!

**Secret Manager** stores sensitive keys in a local JSON file in your Windows user profile folder, **outside the project directory**, so it can never accidentally be committed to Git!

```bash
# Initialize secrets in your project folder:
dotnet user-secrets init

# Save a secret key:
dotnet user-secrets set "PaymentApi:SecretKey" "sk_test_9988776655"

# List secrets:
dotnet user-secrets list
```

---

## 14.5 Consuming REST APIs with `IHttpClientFactory`

### 🧒 The Socket Exhaustion Bug
Calling `new HttpClient()` every request exhausts OS network sockets!
Always use **`IHttpClientFactory`** which pools and manages underlying HTTP connections efficiently.

### 💻 Code

```csharp
// Program.cs
builder.Services.AddHttpClient();

// In Controller
public class NewsController : Controller
{
    private readonly IHttpClientFactory _httpClientFactory;

    public NewsController(IHttpClientFactory httpClientFactory)
    {
        _httpClientFactory = httpClientFactory;
    }

    [Route("latest-news")]
    public async Task<IActionResult> GetNews()
    {
        HttpClient client = _httpClientFactory.CreateClient();
        
        HttpResponseMessage response = await client.GetAsync("https://api.example.com/news");

        if (response.IsSuccessStatusCode)
        {
            string json = await response.Content.ReadAsStringAsync();
            return Content(json, "application/json");
        }

        return StatusCode((int)response.StatusCode, "Failed to load external API");
    }
}
```

---

### 🎯 Interview Questions & Answers

1. **How do you access nested configuration values in `appsettings.json`?**
   *Answer:* Use the colon delimiter, e.g. `_configuration["Section:SubKey"]`. In environment variables, use double underscores (`Section__SubKey`).
2. **What is the Options Pattern in ASP.NET Core?**
   *Answer:* A pattern that maps configuration sections to strongly typed POCO classes, registered via `builder.Services.Configure<T>()` and injected via `IOptions<T>`.
3. **What is the difference between `IOptions<T>` and `IOptionsSnapshot<T>`?**
   *Answer:* `IOptions<T>` is read once at startup (singleton), while `IOptionsSnapshot<T>` is evaluated per request (scoped) and reflects updates to configuration files without restarting the app.
4. **Why should you use `IHttpClientFactory` instead of `new HttpClient()`?**
   *Answer:* Instantiating `HttpClient` directly causes OS socket exhaustion under high load. `IHttpClientFactory` manages message handler and socket lifetimes safely.
