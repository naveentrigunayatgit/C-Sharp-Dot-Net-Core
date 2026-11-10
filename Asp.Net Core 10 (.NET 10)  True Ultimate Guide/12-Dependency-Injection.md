# 1️⃣2️⃣ Dependency Injection (DI)

---

## 12.1 The Problem: Tight Coupling ⛓️

### 🧒 Simple Explanation
Suppose you build a car:
- Inside the `Car` class, you write: `_engine = new PetrolEngine();`
What if the customer wants a `DieselEngine` or an `ElectricEngine`?
You have to open up the `Car` code and rewrite it!
This is called **Tight Coupling** — the high-level class directly controls how its dependencies are created. It makes unit testing impossible and modifying code risky!

```
❌ Tight Coupling (Bad):
   [ Car ] ──creates directly──► new PetrolEngine()

✅ Loose Coupling (Good):
   [ Car ] ──accepts any engine implementing──► IEngine interface
```

---

## 12.2 DIP, IoC, and Dependency Injection Explained

```mermaid
flowchart TD
    DIP["Principle: Dependency Inversion (DIP)<br/>High-level modules should depend on abstractions (interfaces), not concrete classes."]
    DIP --> IoC["Pattern: Inversion of Control (IoC)<br/>Don't create your dependencies; let an external framework create and pass them to you."]
    IoC --> DI["Implementation: Dependency Injection (DI)<br/>The IoC Container automatically creates the instance and injects it via Constructor."]
```

### 💉 Constructor Injection (Standard Pattern)

```csharp
// 1. Abstraction
public interface ICitiesService
{
    List<string> GetCities();
}

// 2. Concrete Implementation
public class CitiesService : ICitiesService
{
    public List<string> GetCities()
    {
        return new List<string>() { "London", "Tokyo", "New York", "Paris" };
    }
}

// 3. Dependent Consumer (Controller)
public class CitiesController : Controller
{
    private readonly ICitiesService _citiesService;

    // Dependency is injected here!
    public CitiesController(ICitiesService citiesService)
    {
        _citiesService = citiesService;
    }

    [Route("cities")]
    public IActionResult Index()
    {
        var cities = _citiesService.GetCities();
        return View(cities);
    }
}
```

---

## 12.3 Registering Services in `Program.cs`

In modern ASP.NET Core, the **IoC Container** is built into `WebApplicationBuilder.Services`:

```csharp
var builder = WebApplication.CreateBuilder(args);

// Register service with its interface:
builder.Services.AddScoped<ICitiesService, CitiesService>();

var app = builder.Build();
```

---

## 12.4 Service Lifetimes: Transient, Scoped, Singleton ⏳

ASP.NET Core provides **3 service lifetimes**. Understanding the difference is a classic interview favorite!

| Lifetime | Method | When is a new instance created? | Best Used For |
|----------|--------|---------------------------------|---------------|
| **Transient** | `AddTransient<I, C>()` | **Every single time** it is requested (new instance each time injected). | Lightweight, stateless services. |
| **Scoped** | `AddScoped<I, C>()` | **Once per HTTP request**. Shared across everything during that one request. | Database Contexts (`DbContext`), Repositories. |
| **Singleton** | `AddSingleton<I, C>()` | **Once when app starts**. The exact same instance is shared across all users and all requests forever! | In-memory caching, application configuration. |

### 🎬 Animation – Service Lifetimes Compared

```
Request 1 (User A):
  Transient:  Instance #1, Instance #2 (created every injection)
  Scoped:     Instance #1 (shared across all classes in Request 1)
  Singleton:  Instance #1 (created once at startup)

Request 2 (User B):
  Transient:  Instance #3, Instance #4
  Scoped:     Instance #2 (new instance for Request 2!)
  Singleton:  Instance #1 (still the same original instance!)
```

---

## 12.5 Method Injection (`[FromServices]`) & View Injection (`@inject`)

### 1. Method Injection
If only **one action method** in the controller needs a heavy service, inject it into that method instead of the constructor:
```csharp
[Route("cities/report")]
public IActionResult GenerateReport([FromServices] IReportGenerator reportGen)
{
    byte[] pdf = reportGen.CreatePdf();
    return File(pdf, "application/pdf");
}
```

### 2. View Injection
Inject services directly into Razor views using `@inject`:
```html
@inject ICitiesService CitiesService

<ul>
@foreach (var city in CitiesService.GetCities())
{
    <li>@city</li>
}
</ul>
```

---

## 12.6 Best Practices & "Captive Dependencies" ⚠️

> 🚨 **Danger (Captive Dependency):**
> NEVER inject a **Scoped service** into a **Singleton service**!
> Because the Singleton lives forever, it will "hold captive" the Scoped service, keeping it alive across all requests and leaking state/memory!

---

### 🎯 Interview Questions & Answers

1. **What is Dependency Injection?**
   *Answer:* A software design technique where an object's dependencies are supplied by an external framework (the IoC container) rather than created directly by the object itself.
2. **What are the 3 service lifetimes in ASP.NET Core?**
   *Answer:* Transient (new instance every injection), Scoped (one instance per HTTP request), and Singleton (single instance for application lifetime).
3. **What lifetime should Entity Framework `DbContext` use?**
   *Answer:* Scoped. Each HTTP request should have its own isolated database transaction and connection.
4. **What is a Captive Dependency?**
   *Answer:* When a service with a longer lifetime (like Singleton) depends on a service with a shorter lifetime (like Scoped), causing the shorter-lived service to survive beyond its intended scope.
