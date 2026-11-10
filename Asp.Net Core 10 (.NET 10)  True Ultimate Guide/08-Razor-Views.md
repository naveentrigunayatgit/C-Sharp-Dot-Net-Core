# 8️⃣ Razor Views

---

## 8.1 MVC Architecture Pattern

### 🧒 Simple Explanation
MVC stands for **Model-View-Controller**. It splits your application into 3 clean, dedicated jobs:

```mermaid
flowchart TD
    User["🧑 Client / Browser"] -->|"1. Sends Request (e.g. /products)"| C["🎮 Controller"]
    C -->|"2. Fetches / Updates data"| M["📦 Model (Data & Logic)"]
    M -->|"3. Returns data"| C
    C -->|"4. Passes Model to View"| V["🖼️ View (HTML template)"]
    V -->|"5. Renders complete HTML"| User
```

| Component | Role | Analogy (Restaurant) 🍽️ |
|-----------|------|------------------------|
| **Model** | Data structures, business rules, database access | The Kitchen pantry & ingredients 🥩🥦 |
| **View** | The visual user interface (HTML + Razor) | The Plated Dish served to the table 🍲 |
| **Controller** | Coordinates everything; receives orders, asks model for data, picks view | The Waiter taking the order 🧑‍🍳 |

---

## 8.2 What is a Razor View?

### 🧒 Simple Explanation
A Razor View is a file ending in **`.cshtml`** (C# + HTML).
It lets you write clean standard HTML and sprinkle **C# code inside it** using the magic **`@`** symbol!

### 📂 View Folder Convention
ASP.NET Core expects views to follow this strict folder structure:
- `Views/{ControllerName}/{ActionName}.cshtml`
- Example: `HomeController.Index()` looks for `Views/Home/Index.cshtml`.
- If not found in `Views/Home`, it checks `Views/Shared/Index.cshtml`.

### 💻 Code

```csharp
// Controllers/HomeController.cs
public class HomeController : Controller
{
    [Route("home")]
    public IActionResult Index()
    {
        return View(); // Searches for Views/Home/Index.cshtml
    }

    [Route("about")]
    public IActionResult About()
    {
        return View("AboutUs"); // Explicit view name: Views/Home/AboutUs.cshtml
    }
}
```

```html
<!-- Views/Home/Index.cshtml -->
<!DOCTYPE html>
<html>
<head>
    <title>Home Page</title>
</head>
<body>
    <h1>Welcome to our Store!</h1>
    <p>Today is @DateTime.Now.ToLongDateString()</p>
</body>
</html>
```

---

## 8.3 Razor Syntax: Code Blocks vs Expressions

### 1. Razor Expressions (Inline output)
Prefix with `@` to evaluate C# and render the output directly into HTML:
```html
<p>Hello, @userName</p>
<p>Result: @(2 + 3)</p>
```

### 2. Razor Code Blocks (Execution block)
Enclose statements in `@{ ... }`:
```html
@{
    string appName = "Employee Portal";
    int currentYear = DateTime.Now.Year;
}

<h2>Welcome to @appName (@currentYear)</h2>
```

---

## 8.4 Conditionals and Loops in Razor

Razor seamlessly switches between C# statements and HTML tags:

```html
@{
    List<string> fruits = new List<string>() { "Apple", "Banana", "Orange" };
    int score = 85;
}

<!-- IF-ELSE -->
@if (score >= 90)
{
    <span class="badge bg-success">Grade A</span>
}
else if (score >= 80)
{
    <span class="badge bg-primary">Grade B</span>
}
else
{
    <span class="badge bg-danger">Grade C</span>
}

<!-- FOREACH LOOP -->
<ul>
@foreach (string fruit in fruits)
{
    <li>Fruit: @fruit</li>
}
</ul>
```

---

## 8.5 Razor Literal Text: `@:` and `<text>`

If you are inside a C# block and want to print plain text without wrapping it in an HTML tag:

```html
@{
    bool isSubscribed = true;
}

@if (isSubscribed)
{
    @:Thank you for subscribing to our newsletter!
}

<!-- Or using the <text> pseudo-tag for multi-line text: -->
@if (isSubscribed)
{
    <text>
        Line 1: Account active.<br/>
        Line 2: Enjoy premium features.
    </text>
}
```

---

## 8.6 `Html.Raw` (Rendering Unescaped HTML)

By default, Razor **HTML-encodes** all output to prevent **Cross-Site Scripting (XSS)** attacks!
If a string contains `<b>Hello</b>`, Razor prints `&lt;b&gt;Hello&lt;/b&gt;`.
To render real HTML tags directly:

```html
@{
    string htmlContent = "<strong>Notice: System upgrade tonight!</strong>";
}

<!-- Default (Safe): prints literal tags -->
<div>@htmlContent</div>

<!-- Unescaped: renders bold notice -->
<div>@Html.Raw(htmlContent)</div>
```

---

## 8.7 Passing Data from Controller to View: ViewData vs ViewBag

### 1. `ViewData` (Dictionary style)
- `ViewData` is an `IViewDataDictionary` (key-value collection).
- Stored as `object` ➡️ **Requires explicit casting** when reading complex types!

```csharp
// Controller
ViewData["Title"] = "Customer Profile";
ViewData["TotalOrders"] = 5;
```
```html
<!-- View -->
<h2>@ViewData["Title"]</h2>
<p>Total Orders: @((int)ViewData["TotalOrders"]! + 1)</p>
```

### 2. `ViewBag` (Dynamic wrapper)
- A dynamic wrapper around `ViewData`.
- **No explicit type casting needed**!
- Behind the scenes, `ViewBag` and `ViewData` share the exact same dictionary.

```csharp
// Controller
ViewBag.PageTitle = "Order Summary";
ViewBag.Discount = 15;
```
```html
<!-- View -->
<h2>@ViewBag.PageTitle</h2>
<p>Discount: @ViewBag.Discount%</p>
```

---

## 8.8 Strongly Typed Views (`@model`) ⭐ (Best Practice)

### 🧒 Simple Explanation
`ViewData` and `ViewBag` are prone to spelling errors (e.g. `ViewBag.Name` vs `ViewBag.name`). You won't get any compile-time error if you make a typo!
A **Strongly Typed View** binds the view directly to a specific C# Model class.
- You declare the model at the top using lowercase **`@model`**.
- You access the data in HTML using uppercase **`@Model`**.
- You get **IntelliSense auto-completion** and **compile-time type checking**!

### 💻 Code

```csharp
// Models/Product.cs
public class Product
{
    public int ProductId { get; set; }
    public string ProductName { get; set; } = "";
    public double Price { get; set; }
}

// Controllers/ProductsController.cs
public class ProductsController : Controller
{
    [Route("products/details")]
    public IActionResult Details()
    {
        Product laptop = new Product()
        {
            ProductId = 101,
            ProductName = "Dell XPS 15",
            Price = 1499.99
        };

        // Pass model object as parameter to View(...)
        return View(laptop);
    }
}
```

```html
<!-- Views/Products/Details.cshtml -->
@model Product

<h2>Product Details</h2>
<div>
    <p><strong>ID:</strong> @Model.ProductId</p>
    <p><strong>Name:</strong> @Model.ProductName</p>
    <p><strong>Price:</strong> $@Model.Price.ToString("F2")</p>
</div>
```

---

## 8.9 `_ViewImports.cshtml` and Shared Views

### 1. `_ViewImports.cshtml`
In every view, having to type `@using MyProject.Models` repeatedly is tedious.
Place a file named **`_ViewImports.cshtml`** in the `Views` root folder.
Every namespace and tag helper added here is **automatically imported into all views**!

```html
<!-- Views/_ViewImports.cshtml -->
@using MyProject.Models
@using MyProject.Controllers
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

### 2. Shared Views (`Views/Shared`)
If an action returns `View("Error")`, ASP.NET Core checks:
1. `Views/{CurrentController}/Error.cshtml`
2. If not found ➡️ `Views/Shared/Error.cshtml`
Place global common views (navigation, footers, error pages) in `Views/Shared`.

---

### 📝 Summary
- MVC separates concerns: **Model** (data/logic), **View** (UI), **Controller** (coordinator).
- Views use `.cshtml` and follow folder structure `Views/{Controller}/{Action}.cshtml`.
- Razor uses `@` for expressions and `@{ ... }` for code blocks.
- `ViewData` is dictionary-based (requires casting); `ViewBag` is dynamic.
- **Strongly Typed Views** (`@model Type`) provide IntelliSense and compile-time safety via `@Model`.
- `_ViewImports.cshtml` provides shared `@using` directives across all views.
- `Views/Shared` holds views accessible by any controller.

---

### 🎯 Interview Questions & Answers

1. **What is Razor syntax?**
   *Answer:* A markup syntax that allows embedding C# code directly into HTML using the `@` character.
2. **What is the difference between `ViewData` and `ViewBag`?**
   *Answer:* `ViewData` is a dictionary of objects requiring explicit type casting. `ViewBag` is a dynamic property wrapper around `ViewData` that resolves types at runtime without casting.
3. **What is a Strongly Typed View?**
   *Answer:* A view that defines its expected model type using `@model ModelClass`, enabling compile-time error checking and IntelliSense via the `@Model` property.
4. **How does ASP.NET Core find a view if no path is specified in `return View()`?**
   *Answer:* It looks in `Views/{ControllerName}/{ActionName}.cshtml`. If not found, it falls back to `Views/Shared/{ActionName}.cshtml`.
5. **What is the purpose of `_ViewImports.cshtml`?**
   *Answer:* It defines global directives (such as `@using` namespaces and tag helpers) that automatically apply to all Razor views in the folder hierarchy.
