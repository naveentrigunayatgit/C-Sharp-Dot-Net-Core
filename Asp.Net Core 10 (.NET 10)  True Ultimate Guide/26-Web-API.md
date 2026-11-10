# 2️⃣6️⃣ ASP.NET Core Web API

---

## 26.1 What is a Web API?

### 🧒 Simple Explanation
In standard ASP.NET Core MVC, controllers return **HTML views** for web browsers.
A **Web API (RESTful API)** does **not** return HTML!
It returns **pure structured data** (usually **JSON**).
This allows **any client in the world** to use your backend:
- 📱 Mobile apps (iOS / Android / Flutter)
- ⚛️ Single Page Apps (React / Angular / Vue)
- 🖥️ Desktop apps
- 🤖 IoT devices and third-party microservices!

```mermaid
flowchart TD
    API["🌐 ASP.NET Core Web API<br/>(Returns JSON Data)"]
    API <--> React["⚛️ React Web App"]
    API <--> Angular["🅰️ Angular Web App"]
    API <--> Mobile["📱 iOS & Android Apps"]
    API <--> Service["🔌 External Microservices"]
```

---

## 26.2 `ControllerBase` vs `Controller` & `[ApiController]`

| Feature | `Controller` | `ControllerBase` |
|---------|--------------|------------------|
| **Base Class** | Inherits `ControllerBase` | Root controller class |
| **View Support** | Includes `View()`, `ViewBag`, `ViewData` | No View support (lightweight!) |
| **Best Used For** | MVC web pages | **Web API Controllers** |

### 🎯 Superpowers of the `[ApiController]` Attribute:
1. **Automatic Model Validation:** If `!ModelState.IsValid`, it automatically returns an HTTP 400 Bad Request with standardized error details before your code even runs!
2. **Automatic Binding Source Inference:** `[FromBody]` is automatically assumed for complex types, `[FromRoute]` for route parameters.
3. **Standardized ProblemDetails:** Errors conform to the RFC 7807 specification.

---

## 26.3 Building RESTful CRUD Endpoints

```csharp
[ApiController]
[Route("api/[controller]")] // Route: /api/cities
public class CitiesController : ControllerBase
{
    private readonly ApplicationDbContext _context;

    public CitiesController(ApplicationDbContext context)
    {
        _context = context;
    }

    // GET: api/cities
    [HttpGet]
    public async Task<ActionResult<IEnumerable<City>>> GetCities()
    {
        return await _context.Cities.ToListAsync();
    }

    // GET: api/cities/5
    [HttpGet("{id}")]
    public async Task<ActionResult<City>> GetCity(int id)
    {
        var city = await _context.Cities.FindAsync(id);
        if (city == null) return NotFound(); // HTTP 404
        return city; // HTTP 200 with JSON
    }

    // POST: api/cities
    [HttpPost]
    public async Task<ActionResult<City>> PostCity(City city)
    {
        _context.Cities.Add(city);
        await _context.SaveChangesAsync();
        // Returns HTTP 201 Created with Location header:
        return CreatedAtAction(nameof(GetCity), new { id = city.CityId }, city);
    }

    // PUT: api/cities/5
    [HttpPut("{id}")]
    public async Task<IActionResult> PutCity(int id, City city)
    {
        if (id != city.CityId) return BadRequest(); // HTTP 400

        _context.Entry(city).State = EntityState.Modified;
        await _context.SaveChangesAsync();
        return NoContent(); // HTTP 204
    }

    // DELETE: api/cities/5
    [HttpDelete("{id}")]
    public async Task<IActionResult> DeleteCity(int id)
    {
        var city = await _context.Cities.FindAsync(id);
        if (city == null) return NotFound();

        _context.Cities.Remove(city);
        await _context.SaveChangesAsync();
        return NoContent(); // HTTP 204
    }
}
```

---

## 26.4 `IActionResult` vs `ActionResult<T>`

In Web APIs, prefer **`ActionResult<T>`**!
- Allows returning typed C# objects directly (`return city;`).
- Allows returning HTTP status codes (`return NotFound();`).
- **Enables Swagger / OpenAPI to automatically document the return type schema!**

---

### 🎯 Interview Questions & Answers

1. **Why should Web API controllers inherit from `ControllerBase` instead of `Controller`?**
   *Answer:* `ControllerBase` provides all necessary controller mechanics (HTTP responses, user claims, model state) without the overhead of Razor View rendering features found in `Controller`.
2. **What does the `[ApiController]` attribute do?**
   *Answer:* It enables API-specific behaviors: automatic 400 responses for invalid models, automatic binding source inference, multipart form request inference, and RFC 7807 ProblemDetails error responses.
3. **What is `ProblemDetails`?**
   *Answer:* A standardized machine-readable HTTP error response format defined by RFC 7807 containing `type`, `title`, `status`, `detail`, and `instance`.
