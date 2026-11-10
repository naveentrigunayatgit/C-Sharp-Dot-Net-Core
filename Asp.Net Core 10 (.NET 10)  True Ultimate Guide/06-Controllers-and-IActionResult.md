# 6️⃣ Controllers & IActionResult

---

## 6.1 What is a Controller?

### 🧒 Simple Explanation
Earlier, we wrote endpoints one by one using `app.MapGet()` in `Program.cs`. But imagine an application with **500 URLs**! Putting all 500 in one file would be a nightmare 🤯.

A **Controller** is a C# class that **groups related actions together** under one roof.

Think of a **Hospital Department** 🏥:
- **Cardiology Department (Controller)**:
  - Check BP (Action 1)
  - ECG Test (Action 2)
  - Heart Surgery (Action 3)
- **Dental Department (Controller)**:
  - Clean Teeth (Action 1)
  - Root Canal (Action 2)

Each method inside a Controller is called an **Action Method** (or just **Action**). Each action handles a specific URL request!

### 🎬 Animation – Routing to a Controller Action

```
Incoming Request: GET /home/about
       │
       ▼
Routing engine finds matching Controller:
       [ HomeController ]
       │
       ▼
Finds matching Action Method:
       public IActionResult About()
       │
       ▼
Action executes and returns Action Result 📦
       │
       ▼
Browser receives response! 📬
```

```mermaid
flowchart LR
    Browser["🌐 Browser"] --> Router["🗺️ Routing"]
    Router --> HC["HomeController"]
    Router --> AC["AccountController"]
    HC --> H1["Index()"]
    HC --> H2["About()"]
    AC --> A1["Register()"]
    AC --> A2["Login()"]
```

---

## 6.2 Creating Controllers

### 🪜 Steps to Create a Controller
1. In your project, create a folder named **`Controllers`** (convention).
2. Right-click `Controllers` → **Add → Controller...** → Choose **MVC Controller - Empty**.
3. Name it **`HomeController.cs`** (Must end with the word `Controller`!).
4. The class inherits from **`Microsoft.AspNetCore.Mvc.Controller`**.
5. Enable controller support in `Program.cs`:
   - `builder.Services.AddControllers();` (registers controller services in DI).
   - `app.MapControllers();` (reads controller routes and maps them).

### 💻 Code

```csharp
// Controllers/HomeController.cs
using Microsoft.AspNetCore.Mvc;

namespace ControllersExample.Controllers
{
    public class HomeController : Controller
    {
        [Route("home")]
        [Route("/")]
        public string Index()
        {
            return "Hello from HomeController -> Index()";
        }

        [Route("about")]
        public string About()
        {
            return "Hello from HomeController -> About()";
        }
    }
}
```

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// 1. Add controller services
builder.Services.AddControllers();

var app = builder.Build();

app.UseStaticFiles();
app.UseRouting();

// 2. Map controller action routes
app.MapControllers();

app.Run();
```

---

## 6.3 Multiple Action Methods & Route Attributes

### 🧒 Simple Explanation
A controller can have multiple action methods. Each method can have one or more `[Route("...")]` attributes.
If a method has multiple `[Route]` attributes, **visiting any of those URLs** will execute that method!

### 💻 Code

```csharp
public class HomeController : Controller
{
    [Route("home/contact-us")]
    [Route("contact")]
    public string Contact()
    {
        return "Call us at +1-800-123-4567";
    }
}
```

Visiting either `http://localhost:5000/contact` or `http://localhost:5000/home/contact-us` produces the same output.

---

## 6.4 Takeouts About Controllers

| Rule | Explanation |
|------|-------------|
| **Suffix** | Controller class name should end with `Controller` (e.g. `HomeController`). |
| **Inheritance** | Inherits from `Microsoft.AspNetCore.Mvc.Controller` (gives helper methods like `Content()`, `Json()`, `File()`, `Redirect()`). |
| **Public Methods** | Action methods must be `public`. Private or protected methods are **not** action methods. |
| **NonAction Attribute** | If you have a public helper method that should NOT be accessible via URL, mark it with `[NonAction]`. |

```csharp
[NonAction]
public int CalculateDiscount(int price)
{
    return price * 10 / 100;
}
```

---

## 6.5 ContentResult

### 🧒 Simple Explanation
Instead of returning a raw `string` (which defaults to plain text), `ContentResult` allows you to specify both the **content body** and the exact **MIME Content-Type** (like `text/html`, `text/plain`, `application/xml`).

### 💻 Code

```csharp
// Explicit creation
[Route("say-hello")]
public ContentResult SayHello()
{
    return new ContentResult()
    {
        Content = "<h1>Welcome to ASP.NET Core!</h1>",
        ContentType = "text/html"
    };
}

// Controller helper shortcut: Content(...)
[Route("say-hello-shortcut")]
public ContentResult SayHelloShortcut()
{
    return Content("<h1>Welcome to ASP.NET Core!</h1>", "text/html");
}
```

---

## 6.6 JsonResult

### 🧒 Simple Explanation
When building APIs or dynamic web pages, you want to return structured data in **JSON** format (JavaScript Object Notation).
`JsonResult` automatically **serializes C# objects** into JSON strings and sets `Content-Type: application/json`.

### 💻 Code

```csharp
// Models/Person.cs
public class Person
{
    public Guid Id { get; set; }
    public string FirstName { get; set; } = "";
    public string LastName { get; set; } = "";
    public int Age { get; set; }
}

// In HomeController.cs
[Route("person")]
public JsonResult GetPerson()
{
    Person person = new Person()
    {
        Id = Guid.NewGuid(),
        FirstName = "James",
        LastName = "Smith",
        Age = 32
    };

    // Helper shortcut provided by Controller base class:
    return Json(person);
}
```

### 🎬 Animation – Serialization

```
C# Object:
  Person { Id = ..., FirstName = "James", Age = 32 }
         │
         ▼  Json(person) serializes to string:
JSON Response:
  {
    "id": "e4b5...",
    "firstName": "James",
    "lastName": "Smith",
    "age": 32
  }
Headers: Content-Type: application/json; charset=utf-8
```

---

## 6.7 File Results

### 🧒 Simple Explanation
Want users to download a PDF, an image, or an invoice? Use **File Results**!
ASP.NET Core has 3 main ways to send files:

| Result Type | Method Helper | Reads file from... | Example |
|-------------|---------------|-------------------|---------|
| `VirtualFileResult` | `File("~/path", contentType)` | Inside `wwwroot` | `File("~/sample.pdf", "application/pdf")` |
| `PhysicalFileResult` | `PhysicalFile(@"C:\...", contentType)` | Anywhere on disk | `PhysicalFile(@"C:\storage\doc.pdf", "application/pdf")` |
| `FileContentResult` | `File(byte[], contentType)` | In-memory byte array | Dynamic report/invoice generation |

### 💻 Code

```csharp
// 1. Serving from wwwroot
[Route("download-sample")]
public VirtualFileResult DownloadSample()
{
    return File("~/sample.pdf", "application/pdf");
}

// 2. Serving from outside wwwroot (Physical path)
[Route("download-physical")]
public PhysicalFileResult DownloadPhysical()
{
    return PhysicalFile(@"C:\AspNetCore\files\report.pdf", "application/pdf");
}

// 3. Serving dynamic byte array
[Route("download-bytes")]
public FileContentResult DownloadBytes()
{
    byte[] bytes = System.IO.File.ReadAllBytes(@"C:\AspNetCore\files\report.pdf");
    return File(bytes, "application/pdf");
}
```

---

## 6.8 IActionResult

### 🧒 Simple Explanation (⭐ Most Important Concept)
What if your action method needs to return:
- A `ContentResult` if the user is valid, **BUT**
- A `StatusCodeResult` (404 / 400) if the book ID is not found, **OR**
- A `RedirectResult` if not logged in?

You cannot declare the return type as `ContentResult` because C# doesn't allow returning a `NotFoundResult` if the signature says `ContentResult`!

**Solution:** All action results implement the **`IActionResult` interface**. By declaring the return type as `IActionResult`, you can return **ANY** type of action result!

### 🏛️ The Hierarchy

```mermaid
classDiagram
    class IActionResult {
        <<interface>>
        +ExecuteResultAsync(context)
    }
    IActionResult <|-- ContentResult
    IActionResult <|-- JsonResult
    IActionResult <|-- ViewResult
    IActionResult <|-- StatusCodeResult
    IActionResult <|-- RedirectResult
    IActionResult <|-- FileResult
```

### 💻 Code

```csharp
[Route("book")]
public IActionResult GetBook()
{
    // 1. Check whether book id is supplied
    if (!Request.Query.ContainsKey("bookid"))
    {
        return BadRequest("Book id is not supplied"); // 400
    }

    // 2. Validate book id
    int bookId = Convert.ToInt32(Request.Query["bookid"]);
    if (bookId <= 0)
    {
        return BadRequest("Book id cannot be zero or negative"); // 400
    }
    if (bookId > 1000)
    {
        return NotFound("Book id cannot be greater than 1000"); // 404
    }

    // 3. Success
    return Content($"Book ID: {bookId} - 'The ASP.NET Core Ultimate Guide'", "text/plain"); // 200
}
```

### 🎬 Animation – Conditional Action Results

```
GET /book?bookid=-5 ──► Action Method checks bookId <= 0 ──► returns BadRequest() (HTTP 400) ❌
GET /book?bookid=9999 ─► Action Method checks bookId > 1000 ─► returns NotFound() (HTTP 404) 🔍
GET /book?bookid=10 ───► Action Method checks valid ────────► returns Content() (HTTP 200) ✅
```

---

## 6.9 Status Code Results

ASP.NET Core provides clean helper methods to send HTTP status codes:

| Method Helper | Status Code | Name |
|---------------|-------------|------|
| `Ok()` or `Ok(data)` | 200 | OK |
| `Created("url", data)` | 201 | Created |
| `NoContent()` | 204 | No Content |
| `BadRequest("msg")` | 400 | Bad Request |
| `Unauthorized()` | 401 | Unauthorized |
| `Forbid()` | 403 | Forbidden |
| `NotFound("msg")` | 404 | Not Found |
| `StatusCode(500, "msg")` | 500 | Internal Server Error |

---

## 6.10 Redirect Results

### 🧒 Simple Explanation
Redirection tells the browser: "Hey, the page you're looking for is at another URL! Go there instead."

- **Temporary Redirect (HTTP 302)**: The page moved temporarily (e.g., login redirect). Browser will still check the old URL next time.
- **Permanent Redirect (HTTP 301)**: The page moved permanently. Browser caches the new URL directly for future requests (good for SEO).

### 4 Main Redirect Helpers

| Helper | Type | Where it redirects |
|--------|------|--------------------|
| `Redirect("url")` | 302 Temporary | Any URL (internal or external) |
| `RedirectPermanent("url")` | 301 Permanent | Any URL |
| `LocalRedirect("/local/path")` | 302 Temporary | Internal URLs only (prevents Open Redirect attacks!) |
| `RedirectToAction("Action", "Controller", routeValues)` | 302 Temporary | Directly to another Controller Action by name |

### 💻 Code

```csharp
public class StoreController : Controller
{
    // Redirecting to an external site
    [Route("external-store")]
    public IActionResult ExternalStore()
    {
        return Redirect("https://www.google.com");
    }

    // Safe local redirect
    [Route("old-catalog")]
    public IActionResult OldCatalog()
    {
        return LocalRedirect("/store/products");
    }

    // Redirect to another controller action
    [Route("buy")]
    public IActionResult Buy()
    {
        // Redirects to BooksController.Details(bookId: 5)
        return RedirectToAction("Details", "Books", new { id = 5 });
    }
}
```

### 🎬 Animation – RedirectToAction Flow

```
Frame 1: Browser ──GET /store/buy──► StoreController.Buy()
Frame 2: Buy() executes: return RedirectToAction("Details", "Books", new { id = 5 });
Frame 3: Browser ◄── HTTP 302 Found, Location: /books/details/5 ── Server
Frame 4: Browser automatically makes request:
         Browser ──GET /books/details/5──► BooksController.Details(id: 5)
Frame 5: Browser ◄── HTTP 200 OK (Book Details page) ── Server
```

---

### 📝 Summary
- **Controller** groups related action methods. Inherits from `Controller`.
- `AddControllers()` and `MapControllers()` register and map routes in `Program.cs`.
- Action methods use `[Route("...")]` to define URL endpoints.
- `ContentResult` returns text/HTML with a custom MIME type.
- `JsonResult` serializes C# objects to JSON (`application/json`).
- `FileResult` sends files from `wwwroot`, physical drive, or byte arrays.
- **`IActionResult`** allows returning different result types from the same method conditionally.
- Redirect methods: `Redirect()`, `LocalRedirect()`, and `RedirectToAction()`.

---

### 🎯 Interview Questions & Answers

1. **What is an action method?**
   *Answer:* A public method inside a controller that handles incoming HTTP requests and returns an action result (or data).
2. **What is the difference between `Controller` and `ControllerBase`?**
   *Answer:* `ControllerBase` contains core controller features for APIs (HTTP responses, model state, etc.). `Controller` inherits from `ControllerBase` and adds support for Razor Views (`View()`, `ViewBag`, etc.).
3. **Why should action methods return `IActionResult`?**
   *Answer:* `IActionResult` allows returning multiple distinct result types (like `ContentResult`, `NotFoundResult`, `JsonResult`) from different execution branches within the same action.
4. **Why use `LocalRedirect()` instead of `Redirect()`?**
   *Answer:* `LocalRedirect()` ensures the destination URL is strictly local to the current application, protecting against **Open Redirect Vulnerabilities** where attackers trick users into malicious external websites.
5. **How does `RedirectToAction()` work?**
   *Answer:* It generates an HTTP 302 Found response directing the browser to issue a new GET request to the target action method and controller URL.
