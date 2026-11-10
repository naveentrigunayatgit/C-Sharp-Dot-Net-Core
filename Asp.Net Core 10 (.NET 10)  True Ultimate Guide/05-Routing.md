# 5️⃣ Routing

---

## 5.1 Introduction to Routing

### 🧒 Simple Explanation
**Routing** = matching an incoming request (**HTTP method + URL**) to the right **endpoint** (piece of code) and running it.

Think of a **post office sorter** 📮: letters (requests) are sorted by address (URL) into the right box (endpoint).

| URL | Endpoint |
|-----|----------|
| `/home` | Home page code |
| `/about` | About page code |
| `/contact` | Contact page code |

> **Endpoint** = a middleware that runs because routing matched it.

### 🆕 Modern ASP.NET Core (.NET 6+)
- Old way: `app.UseRouting()` + `app.UseEndpoints(...)`.
- New way: **routing is enabled automatically**. Define endpoints directly on `app` with **`Map*` methods**: `Map`, `MapGet`, `MapPost`, `MapControllers`, `MapFallback`…

### 🎬 Animation

```
📨 GET /about
   │
   ▼  🔎 Routing looks at its list
   ├── /home    ❌
   ├── /about   ✅  ──► run About endpoint
   └── /contact (not checked)
   ▼
📬 "About page"
```

---

## 5.2 `Map`, `MapGet`, `MapPost`, `MapFallback`

### 💻 Code

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapGet("map1", async (HttpContext context) =>      // only GET /map1
{
    await context.Response.WriteAsync("In GET Map 1");
});

app.MapPost("map2", async (HttpContext context) =>     // only POST /map2
{
    await context.Response.WriteAsync("In POST Map 2");
});

app.MapFallback(async context =>                       // anything else
{
    await context.Response.WriteAsync($"No route matched at {context.Request.Path}");
});

app.Run();
```

| Method | Matches |
|--------|---------|
| `app.Map("url", ...)` | Any HTTP method (GET, POST, PUT, DELETE…) |
| `app.MapGet("url", ...)` | Only **GET** |
| `app.MapPost("url", ...)` | Only **POST** |
| `app.MapFallback(...)` | When **nothing else matches** (avoid empty 404) |

> The leading `/` in the URL template is optional: `"map1"` = `"/map1"`.

### 🎬 Animation – Test with browser & Postman

| Request | Result |
|---------|--------|
| GET `/map1` | `In GET Map 1` ✅ |
| POST `/map1` | Fallback ↩️ (MapGet only accepts GET) |
| GET `/map2` | Fallback ↩️ (MapPost only accepts POST) |
| POST `/map2` | `In POST Map 2` ✅ |
| GET `/` | Fallback ↩️ `No route matched at /` |

```mermaid
flowchart TD
    R["Incoming request"] --> A{"GET /map1 ?"}
    A -- Yes --> E1["In GET Map 1"]
    A -- No --> B{"POST /map2 ?"}
    B -- Yes --> E2["In POST Map 2"]
    B -- No --> F["MapFallback: No route matched"]
```

### ⚠️ Important rules
1. **Endpoints are terminal** – once matched & run, pipeline ends there.
2. The endpoint middleware is placed **at the end of the pipeline by the framework**. Any `app.Use(...)` middleware **always runs before** endpoints – even if written after `Map*` in code.
3. Need logic after handling? Put it **inside the route handler**.
4. **Registration order of `MapGet`/`MapPost` doesn't matter** – routes are matched by path + method, not by order.

---

## 5.3 Route Parameters (foundation for next topics)

### 🧒 Simple Explanation
Part of the URL can be a **variable** in `{curly braces}`.

```csharp
app.Map("files/{filename}.{extension}", async context =>
{
    string? fileName  = Convert.ToString(context.Request.RouteValues["filename"]);
    string? extension = Convert.ToString(context.Request.RouteValues["extension"]);
    await context.Response.WriteAsync($"In files - {fileName} - {extension}");
});

app.Map("employee/profile/{EmployeeName}", async context =>
{
    string? name = Convert.ToString(context.Request.RouteValues["employeename"]);
    await context.Response.WriteAsync($"In Employee profile - {name}");
});
```

- `/files/sample.txt` → `In files - sample - txt`
- `/employee/profile/john` → `In Employee profile - john`
- Values are in **`context.Request.RouteValues`** (returns `object` → convert it yourself).

### 🎬 Animation

```
Template:  employee / profile / {EmployeeName}
URL:       employee / profile /  john
                                  └──► RouteValues["employeename"] = "john"
```

---

## 5.4 Default Parameters

### 🧒 Problem
`/employee/profile` (no name) → does **not match** → goes to fallback.

### ✅ Solution: give a default value with `=`
Like default arguments in C# methods. Must be a **fixed** value.

```csharp
app.Map("employee/profile/{EmployeeName=scott}", async context =>
{
    string? name = Convert.ToString(context.Request.RouteValues["employeename"]);
    await context.Response.WriteAsync($"In Employee profile - {name}");
});

// Eg: products/details/1
app.Map("products/details/{id=1}", async context =>
{
    int id = Convert.ToInt32(context.Request.RouteValues["id"]);
    await context.Response.WriteAsync($"Products details - {id}");
});
```

| URL | Output |
|-----|--------|
| `/employee/profile` | `scott` (default) |
| `/employee/profile/smith` | `smith` (supplied value wins) |
| `/products/details/3` | `3` |
| `/products/details` | `1` (default) |

### 🎬 Animation

```
URL: /products/details        → {id=1}  → id empty? 🤔 → use default 1️⃣
URL: /products/details/30     → {id=1}  → id = 30 ✅ (default ignored)
```

---

## 5.5 Optional Parameters

### 🧒 Simple Explanation
Instead of a default, you want **null** when no value is given → add **`?`** after the parameter name.
(Writing `{id=null}` does **not** work.)

```csharp
app.Map("products/details/{id?}", async context =>
{
    if (context.Request.RouteValues.ContainsKey("id"))
    {
        int id = Convert.ToInt32(context.Request.RouteValues["id"]);
        await context.Response.WriteAsync($"Products details - {id}");
    }
    else
    {
        await context.Response.WriteAsync("Products details - id is not supplied");
    }
});
```

| URL | Output |
|-----|--------|
| `/products/details/5` | `Products details - 5` |
| `/products/details` | `Products details - id is not supplied` |

> 💡 `Convert.ToInt32(null)` returns **0** – that's why we check `ContainsKey` first.

### 🎬 Animation

```
/products/details/5  → RouteValues: { id: "5" }  → ContainsKey ✅ → "5"
/products/details    → RouteValues: { }          → ContainsKey ❌ → "id is not supplied"
```

### 🔍 Default vs Optional

| | Default `{id=1}` | Optional `{id?}` |
|--|------|------|
| Value missing → | uses `1` | `null` (key absent) |
| Use when | There's a sensible default | You want to detect "not supplied" |

---

## 5.6 Route Constraints

### 🧒 Simple Explanation
By default a parameter accepts **anything** (`abc`, `123`, `true`…). A **constraint** is a **rule** that the value must follow. If the rule fails → route **doesn't match** → next route / fallback.

Syntax: `{parameterName:constraint}` (no spaces). Several: `{name:c1:c2}`. Default value goes **last**: `{name:alpha=scott}`.

### 🎬 Animation – The bouncer 🕴️

```
Route: products/details/{id:int}

/products/details/10   → 🕴️ "int? yes"  → ✅ enter endpoint
/products/details/abc  → 🕴️ "int? NO"   → ❌ go to fallback
```

```mermaid
flowchart LR
    U["URL value"] --> C{"Matches constraint?"}
    C -- Yes --> E["Run endpoint"]
    C -- No --> N["Try next route / Fallback"]
```

### 📋 Constraint table

| Constraint | Example | Accepts | Rejects |
|-----------|---------|---------|---------|
| `int` | `{id:int}` | `123`, `-5` | `abc` |
| `bool` | `{active:bool}` | `true`, `FALSE` | `yes` |
| `datetime` | `{date:datetime}` | `2030-06-01`, `06-01-2030` | `2030-20-01` |
| `decimal` | `{price:decimal}` | `49.99` | `abc` |
| `long` | `{id:long}` | `123456789012` | `abc` |
| `guid` | `{id:guid}` | `3f2504e0-4f89-11d3-9a0c-0305e82c3301` | `123` |
| `minlength(n)` | `{name:minlength(3)}` | `john` | `ab` |
| `maxlength(n)` | `{name:maxlength(7)}` | `john` | `johnathan` |
| `length(min,max)` | `{name:length(4,7)}` | `smith` | `ab`, `johnathan` |
| `length(n)` | `{tin:length(9)}` | exactly 9 chars | others |
| `min(n)` | `{id:min(1)}` | `5` | `-1` |
| `max(n)` | `{id:max(1000)}` | `500` | `1001` |
| `range(min,max)` | `{id:range(1,1000)}` | `1`–`1000` | `-1`, `1001` |
| `alpha` | `{name:alpha}` | `john` | `john1` |
| `regex(...)` | `{month:regex(^(apr\|jul\|oct\|jan)$)}` | `apr` | `nov` |

### 💻 Part 1 – `int` and `datetime`

```csharp
app.Map("products/details/{id:int}", async context =>
{
    int id = Convert.ToInt32(context.Request.RouteValues["id"]);
    await context.Response.WriteAsync($"Products details - {id}");
});

// Eg: daily-digest-report/2030-06-01
app.Map("daily-digest-report/{reportdate:datetime}", async context =>
{
    DateTime reportDate = Convert.ToDateTime(context.Request.RouteValues["reportdate"]);
    await context.Response.WriteAsync($"In daily-digest-report - {reportDate.ToShortDateString()}");
});
```
- `/daily-digest-report/2030-06-01` ✅ | `/daily-digest-report/2030-20-01` ❌ (month 20 doesn't exist)

### 💻 Part 2 – `guid`
**GUID** = Globally Unique Identifier → 128-bit hexadecimal, almost always unique (often used as IDs in real projects).

```csharp
// Eg: cities/cityid
app.Map("cities/{cityid:guid}", async context =>
{
    Guid cityId = Guid.Parse(Convert.ToString(context.Request.RouteValues["cityid"])!);
    await context.Response.WriteAsync($"City information - {cityId}");
});
```
> Generate a GUID: Visual Studio → **Tools → Create GUID** → Registry format → copy → **remove the `{ }`**. Upper or lower case both work.

### 💻 Part 3 – length, range, alpha, regex

```csharp
app.Map("employee/profile/{EmployeeName:length(4,7):alpha=harsha}", async context =>
{
    string? name = Convert.ToString(context.Request.RouteValues["employeename"]);
    await context.Response.WriteAsync($"In Employee profile - {name}");
});

app.Map("products/details/{id:int:range(1,1000)?}", async context => { /* ... */ });

// Eg: sales-report/2030/apr
app.Map("sales-report/{year:int:min(1900)}/{month:regex(^(apr|jul|oct|jan)$)}", async context =>
{
    int year = Convert.ToInt32(context.Request.RouteValues["year"]);
    string? month = Convert.ToString(context.Request.RouteValues["month"]);
    await context.Response.WriteAsync($"sales report - {year} - {month}");
});
```

### 🔤 Regex quick help
- `^` = start, `$` = end, `|` = OR
- `^(apr|jul|oct|jan)$` → only one of these four words

> 🔗 Use **hyphens** in URLs (`sales-report`) instead of capital letters → good for **SEO**.

### ⚠️ Best practice (Microsoft docs)
**Don't use constraints for input validation.** Better: accept the value, then check it in code and return a helpful response (e.g. **400 Bad Request**).

```csharp
app.Map("sales-report/{year:int:min(1900)}/{month}", async context =>
{
    int year = Convert.ToInt32(context.Request.RouteValues["year"]);
    string? month = Convert.ToString(context.Request.RouteValues["month"]);

    if (month == "apr" || month == "jul" || month == "oct" || month == "jan")
    {
        await context.Response.WriteAsync($"sales report - {year} - {month}");
    }
    else
    {
        context.Response.StatusCode = 400;
        await context.Response.WriteAsync($"{month} is not allowed for sales report");
    }
});
```

### 🎬 Animation – Constraint vs validation in code

```
With regex constraint:    /sales-report/2040/nov → 🤷 "No route matched"   (unclear)
With validation in code:  /sales-report/2040/nov → 400 "nov is not allowed" (clear ✅)
```

---

## 5.7 Custom Route Constraint Class

### 🧒 Simple Explanation
What if you need a constraint that is used in many routes (e.g. checking specific month names), or you need custom logic that regular expressions can't handle?
Instead of repeating complex regexes, create a **Custom Route Constraint Class**!

### 🪜 Steps to Create a Custom Constraint
1. Create a class implementing **`IRouteConstraint`**.
2. Implement the **`Match`** method (returns `true` if valid, `false` otherwise).
3. Register the constraint in `Program.cs` via `builder.Services.AddRouting(...)` with a short key (e.g., `months`).
4. Use it in route templates like `{month:months}`!

### 💻 Code

```csharp
// CustomConstraints/MonthsCustomConstraint.cs
using System.Text.RegularExpressions;

namespace RoutingExample.CustomConstraints
{
    public class MonthsCustomConstraint : IRouteConstraint
    {
        public bool Match(HttpContext? httpContext, IRouter? route, string routeKey, 
            RouteValueDictionary values, RouteDirection routeDirection)
        {
            // 1. Check whether value for route parameter exists
            if (!values.ContainsKey(routeKey))
            {
                return false; // not matched
            }

            // 2. Read the value
            Regex regex = new Regex("^(apr|jul|oct|jan)$", RegexOptions.IgnoreCase);
            string? monthValue = Convert.ToString(values[routeKey]);

            if (monthValue == null)
                return false;

            // 3. Match against pattern
            if (regex.IsMatch(monthValue))
            {
                return true; // matched ✅
            }
            return false; // rejected ❌
        }
    }
}
```

```csharp
// Program.cs
using RoutingExample.CustomConstraints;

var builder = WebApplication.CreateBuilder(args);

// Register custom constraint key
builder.Services.AddRouting(options =>
{
    options.ConstraintMap.Add("months", typeof(MonthsCustomConstraint));
});

var app = builder.Build();

// Use custom constraint in route template
app.Map("sales-report/{year:int:min(1900)}/{month:months}", async context =>
{
    int year = Convert.ToInt32(context.Request.RouteValues["year"]);
    string? month = Convert.ToString(context.Request.RouteValues["month"]);
    await context.Response.WriteAsync($"sales report - {year} - {month}");
});

app.Run();
```

### 🎬 Animation – Custom Constraint Execution

```
Incoming Request: GET /sales-report/2026/apr
       │
       ▼
Routing engine checks route template: {month:months}
       │
       ▼
Calls MonthsCustomConstraint.Match(...)
values["month"] = "apr"
regex.IsMatch("apr") → Returns TRUE ✅
       │
       ▼
Endpoint Handler executes! 🚀
Response: "sales report - 2026 - apr"
```

---

## 5.8 EndPoint Selection Order (Precedence Rules)

### 🧒 Simple Explanation
What happens if an incoming URL matches **more than one** route?
Which route wins?
It is **NOT** based on which route you wrote first! ASP.NET Core compares the candidates using **4 strict Precedence Rules**:

| Rule # | Rule | Example Comparison | Winner |
|--------|------|--------------------|--------|
| **1** | **More segments** beats fewer segments | `products/tools/drills` vs `products/tools` | `products/tools/drills` (3 segments) |
| **2** | **Literal text** beats a parameter | `employee/profile` vs `employee/{name}` for URL `employee/profile` | `employee/profile` (Literal wins) |
| **3** | **Constrained parameter** beats unconstrained parameter | `products/{id:int}` vs `products/{id}` for URL `products/10` | `products/{id:int}` (Constraint wins) |
| **4** | **Specific parameter** beats Catch-All (`{*path}`) | `files/{filename}` vs `files/{*filepath}` | `files/{filename}` (Normal parameter wins) |

### 🎬 Animation – Literal vs Parameter

```
Incoming URL: GET /employee/profile

Route A: app.Map("employee/profile", ...)       ← Literal text 'profile'
Route B: app.Map("employee/{actionName}", ...)   ← Parameter variable

Precedence Decision:
Rule 2 applies: Literal text has higher weight than a generic parameter!
Winner 🏆: Route A executes!
```

---

## 5.9 WebRoot and UseStaticFiles

### 🧒 Simple Explanation
A website isn't just C# code; it needs **static files** like:
- Images (`.png`, `.jpg`, `.svg`)
- Stylesheets (`.css`)
- Scripts (`.js`)
- Documents (`.pdf`, `.txt`)

By default, ASP.NET Core **blocks** direct access to files for security. To serve static files directly to the browser, you must enable **`app.UseStaticFiles()`**!

### 📂 The `wwwroot` Folder
- The default web root folder is named **`wwwroot`**.
- Visual Studio displays a special globe/web icon next to it.
- Files inside `wwwroot` are served relative to the root URL `/`.
  - File: `wwwroot/sample.txt` ➡️ URL: `http://localhost:5000/sample.txt`
  - File: `wwwroot/images/logo.png` ➡️ URL: `http://localhost:5000/images/logo.png`

### 💻 Code

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

// 1. Enable static files middleware (must be before endpoint mapping)
app.UseStaticFiles();

app.UseRouting();

// 2. Endpoints
app.MapGet("/", async context =>
{
    await context.Response.WriteAsync("Hello World!");
});

app.Run();
```

### 📁 Custom Static File Folders (e.g. `mywebroot`)
If you want to serve files from a folder other than `wwwroot`:

```csharp
using Microsoft.Extensions.FileProviders;

app.UseStaticFiles(new StaticFileOptions()
{
    FileProvider = new PhysicalFileProvider(
        Path.Combine(builder.Environment.ContentRootPath, "mycustomfiles")
    ),
    RequestPath = "/content" // URL prefix: http://localhost:5000/content/doc.pdf
});
```

### 🎬 Animation – How `UseStaticFiles` handles requests

```mermaid
sequenceDiagram
    participant B as Browser
    participant SF as UseStaticFiles Middleware
    participant EP as Endpoint / Routing
    B->>SF: GET /logo.png
    alt File exists in wwwroot
        SF-->>B: Returns logo.png (image/png) & Short-circuits 🛑
    else File does not exist
        SF->>EP: Passes request forward via next(context) ➡️
        EP-->>B: Executes matching route or 404
    end
```

---

### 📝 Summary
- Routing = match **method + URL** → run **endpoint**. Auto-enabled in modern .NET.
- Endpoints defined with `Map`, `MapGet`, `MapPost`, `MapFallback`.
- Parameters `{name}` → read via `context.Request.RouteValues["name"]`.
- Default values `{id=1}`, optional values `{id?}` (resolves to null if omitted).
- Constraints: `int`, `datetime`, `guid`, `length(min,max)`, `range(min,max)`, `alpha`, `regex(...)`.
- Custom constraints implement `IRouteConstraint` and register via `builder.Services.AddRouting(...)`.
- Endpoint selection follows 4 precedence rules (segments > literal > constraint > catch-all).
- `app.UseStaticFiles()` serves static files from `wwwroot` without executing server code.

---

### 🎯 Interview Questions & Answers

1. **What is routing in ASP.NET Core?**
   *Answer:* Routing is the process of matching an incoming HTTP request (URL and HTTP Method) to an executable endpoint/handler.
2. **What is the difference between `{id=1}` and `{id?}` in route parameters?**
   *Answer:* `{id=1}` assigns a default value of `1` when the parameter is missing. `{id?}` marks the parameter as optional, resulting in `null` if omitted.
3. **Can you apply multiple constraints to a single route parameter?**
   *Answer:* Yes, separate them with colons, e.g. `{id:int:range(1,1000)}`.
4. **How do you create a custom route constraint?**
   *Answer:* Create a class implementing `IRouteConstraint`, code the `Match(...)` method, and register it in `builder.Services.AddRouting(options => options.ConstraintMap.Add(...))`.
5. **If URL `/employee/profile` matches both `employee/profile` (literal) and `employee/{action}` (parameter), which runs?**
   *Answer:* The literal route runs because literal segments have higher precedence than parameter segments.
6. **Why do we need `app.UseStaticFiles()`?**
   *Answer:* For security, ASP.NET Core does not serve physical files from disk by default. `app.UseStaticFiles()` enables serving public assets from `wwwroot`.
