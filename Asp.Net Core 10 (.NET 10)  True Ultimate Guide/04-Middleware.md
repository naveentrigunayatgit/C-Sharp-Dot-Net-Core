# 4️⃣ Middleware

---

## 4.1 Introduction to Middleware

### 🧒 Simple Explanation
**Middleware** = a small piece of code that sits in the **request pipeline** and handles requests/responses.

Imagine an **airport security line** ✈️:
1. 🎫 Ticket check
2. 🛂 Passport check
3. 🧳 Bag scan
4. 🚪 Boarding gate

Each counter does **ONE job** (Single Responsibility Principle) and then sends you to the next one. Any counter can **stop you** (short-circuit).

### 🎬 Animation – Request going through pipeline

```
Request 📨
   │
   ▼
┌────────────────────┐
│ M1: HTTPS redirect │ ──► next
└────────────────────┘
   ▼
┌────────────────────┐
│ M2: Static files   │ ──► next
└────────────────────┘
   ▼
┌────────────────────┐
│ M3: Authentication │ ──► next
└────────────────────┘
   ▼
┌────────────────────┐
│ M4: Authorization  │ ──► done
└────────────────────┘
   ▼
Response 📬 back to browser
```

### 🔑 Key points
- Middlewares run **in the order they are added**.
- Pipeline starts **empty**; you add middlewares one by one.
- Remove one without breaking others.
- Two ways to create:
  1. **Request delegate** → lambda / anonymous method (simple tasks)
  2. **Middleware class** (bigger tasks)
- A middleware that **doesn't call the next one** = **terminal / short-circuiting middleware**.

---

## 4.2 `app.Run()`

### 💻 Code

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Run(async (HttpContext context) =>
{
    await context.Response.WriteAsync("Hello");
});

app.Run(async (HttpContext context) =>        // ❌ This NEVER runs!
{
    await context.Response.WriteAsync("Hello again");
});

app.Run();
```

Output: **`Hello`** only.

### 🧒 Why?
`app.Run(...)` creates a **terminal (short-circuiting) middleware** – it **never forwards** the request to the next middleware. It has no `next` parameter.

> The lambda runs **only when a request arrives**, not at startup.

### 🎬 Animation

```
Frame 1: 📨 Request → [ Run #1: "Hello" ] 🛑 STOP
Frame 2:                [ Run #2: "Hello again" ]  😴 never reached
Frame 3: 📬 Response: "Hello"
```

---

## 4.3 Middleware Chain – `app.Use()`

### 🧒 Simple Explanation
`app.Use(...)` gets **two** parameters:
- `context` → the `HttpContext`
- `next` → a `RequestDelegate` representing **the next middleware**

Call `await next(context);` to pass the request forward. **Calling it is optional.**

### 💻 Code

```csharp
// Middleware 1
app.Use(async (HttpContext context, RequestDelegate next) =>
{
    await context.Response.WriteAsync("Hello ");
    await next(context);                         // ➡️ go to Middleware 2
});

// Middleware 2
app.Use(async (context, next) =>
{
    await context.Response.WriteAsync("Hello again ");
    await next(context);                         // ➡️ go to Middleware 3
});

// Middleware 3 (terminal)
app.Run(async (HttpContext context) =>
{
    await context.Response.WriteAsync("Hello again again");
});
```

Output: `Hello Hello again Hello again again`

### 🎬 Animation – Going in and coming back (like Russian dolls 🪆)

```mermaid
sequenceDiagram
    participant B as Browser
    participant M1 as Middleware 1
    participant M2 as Middleware 2
    participant M3 as Middleware 3 (Run)
    B->>M1: Request
    Note over M1: before code
    M1->>M2: next(context)
    Note over M2: before code
    M2->>M3: next(context)
    Note over M3: terminal - no next
    M3-->>M2: return
    Note over M2: after code
    M2-->>M1: return
    Note over M1: after code
    M1-->>B: Final combined response
```

```
Frame 1: M1 ▶ before code
Frame 2: M1 ─next─► M2 ▶ before code
Frame 3: M2 ─next─► M3 ▶ runs (end of the line)
Frame 4: M3 ◄─ back to M2 ▶ after code
Frame 5: M2 ◄─ back to M1 ▶ after code
Frame 6: 📬 Response sent: 1 → 2 → 3 → 2 → 1
```

### 🛑 Short-circuit example
If Middleware 2 **does not call** `next(context)`, Middleware 3 **never runs**.
Real example: a request for `sample.jpg` is found by the static-files middleware → just return the file, no need to go further.

```csharp
app.Use(async (context, next) =>
{
    if (someCondition)
        await next(context);     // forward only sometimes
});
```

### 🔍 `Run` vs `Use`

| | `app.Run` | `app.Use` |
|--|-----------|-----------|
| Parameters | `HttpContext` | `HttpContext`, `RequestDelegate next` |
| Calls next? | ❌ Never | ✅ Optional |
| Type | Always terminal | Can be pass-through or terminal |

---

## 4.4 Custom Middleware Class (`IMiddleware`)

### 🧒 Why?
If a middleware has **lots of code**, don't stuff it into `Program.cs`. Move it into its **own class/file** → cleaner & reusable.

### 💻 Step 1 – Create the class
`CustomMiddleware/MyCustomMiddleware.cs`

```csharp
namespace MiddlewareExample.CustomMiddleware
{
    public class MyCustomMiddleware : IMiddleware
    {
        public async Task InvokeAsync(HttpContext context, RequestDelegate next)
        {
            await context.Response.WriteAsync("My Custom Middleware - Starts\n");  // before logic
            await next(context);                                                 // call next
            await context.Response.WriteAsync("My Custom Middleware - Ends\n");    // after logic
        }
    }
}
```
> Tip: Right-click `IMiddleware` → **Quick Actions → Implement interface** to generate `InvokeAsync`.

### 💻 Step 2 – Register it as a service & add to pipeline (`Program.cs`)

```csharp
using MiddlewareExample.CustomMiddleware;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddTransient<MyCustomMiddleware>();   // 👈 register as service (DI - later section)
var app = builder.Build();

// Middleware 1
app.Use(async (context, next) =>
{
    await context.Response.WriteAsync("From Middleware 1\n");
    await next(context);
});

// Middleware 2 (our class)
app.UseMiddleware<MyCustomMiddleware>();               // 👈 add class to pipeline

// Middleware 3
app.Run(async context =>
{
    await context.Response.WriteAsync("From Middleware 3\n");
});

app.Run();
```

### Output
```
From Middleware 1
My Custom Middleware - Starts
From Middleware 3
My Custom Middleware - Ends
```

### 🎬 Animation

```
📨 ─► [M1] ─► [MyCustomMiddleware: Starts] ─► [M3]
                                               │
📬 ◄─ [M1] ◄─ [MyCustomMiddleware: Ends]   ◄───┘
```

> 📌 The **same HttpContext object** travels through all middlewares.
> 📌 **Order of adding matters**, not the class name.

---

## 4.5 Custom Middleware Extension Method

### 🧒 Why?
`app.UseMiddleware<MyCustomMiddleware>();` is a bit long. Make a nice short method like the built-in ones (`UseRouting`, `UseAuthentication`, `UseCors`…).

### 🧠 What's an extension method?
A **static method in a static class** with `this` on the first parameter → it looks like it's "injected" into an existing type.

`app` is `WebApplication`, which implements **`IApplicationBuilder`** → so we extend `IApplicationBuilder`.

### 💻 Code (same file as the middleware)

```csharp
public static class CustomMiddlewareExtension
{
    public static IApplicationBuilder UseMyCustomMiddleware(this IApplicationBuilder app)
    {
        return app.UseMiddleware<MyCustomMiddleware>();
    }
}
```

Now in `Program.cs`:

```csharp
app.UseMyCustomMiddleware();   // ✨ clean!
```

### 🎬 Animation

```
Before:  app.UseMiddleware<MyCustomMiddleware>();   😐 long
                     │
                     ▼  wrap it in an extension method
After:   app.UseMyCustomMiddleware();               😃 short & readable
```

> Convention: start the name with **`Use`**. Not compulsory, but standard practice.

---

## 4.6 Custom Conventional Middleware Class (⭐ preferred)

### 🧒 Simple Explanation
No `IMiddleware` interface. Instead follow a **convention**:
- Receive `next` in the **constructor**
- Receive `context` in **`Invoke`/`InvokeAsync`**
- **No** need for `AddTransient` registration

> Visual Studio: Right-click folder → **Add → New Item → Middleware Class** → it auto-creates the class **and** the extension method!

### 💻 Example – Print full name from query string

```csharp
namespace MiddlewareExample.CustomMiddleware
{
    public class HelloCustomMiddleware
    {
        private readonly RequestDelegate _next;

        public HelloCustomMiddleware(RequestDelegate next)   // 👈 next comes via constructor
        {
            _next = next;
        }

        public async Task Invoke(HttpContext httpContext)      // 👈 only context here
        {
            // before logic
            if (httpContext.Request.Query.ContainsKey("firstname") &&
                httpContext.Request.Query.ContainsKey("lastname"))
            {
                string fullName = httpContext.Request.Query["firstname"] + " " +
                                  httpContext.Request.Query["lastname"];
                await httpContext.Response.WriteAsync(fullName);
            }

            await _next(httpContext);   // call next middleware

            // after logic
        }
    }

    // Auto-generated extension method
    public static class HelloCustomMiddlewareExtensions
    {
        public static IApplicationBuilder UseHelloCustomMiddleware(this IApplicationBuilder builder)
        {
            return builder.UseMiddleware<HelloCustomMiddleware>();
        }
    }
}
```

`Program.cs`:
```csharp
app.UseHelloCustomMiddleware();
```

Test: `http://localhost:5000/?firstname=John&lastname=Resig` → `John Resig`

### 🎬 Animation

```
Frame 1: URL ?firstname=John&lastname=Resig
Frame 2: M1 → next
Frame 3: HelloCustomMiddleware: both keys found ✅ → fullName = "John Resig"
Frame 4: WriteAsync("John Resig") → _next → M3
Frame 5: 📬 Browser shows: John Resig ...
```

### 🔍 IMiddleware vs Conventional

| | `IMiddleware` (older style) | Conventional (preferred, .NET 6+) |
|--|------|------|
| Interface | ✅ `IMiddleware` | ❌ none |
| `next` received in | `InvokeAsync(context, next)` | **Constructor** |
| `context` received in | `InvokeAsync` | `Invoke` / `InvokeAsync` |
| Register with `AddTransient` | ✅ Required | ❌ Not needed |
| Execution flow | Same | Same |

---

## 4.7 The Right Order of Middleware

Microsoft recommends this order (wrong order = weird bugs, e.g. HTTPS not enforced):

```mermaid
flowchart TD
    A["1. UseExceptionHandler"] --> B["2. UseHsts"]
    B --> C["3. UseHttpsRedirection"]
    C --> D["4. UseStaticFiles"]
    D --> E["5. UseRouting"]
    E --> F["6. UseCors"]
    F --> G["7. UseAuthentication"]
    G --> H["8. UseAuthorization"]
    H --> I["9. Custom middlewares"]
    I --> J["10. MapControllers / Endpoints"]
```

```csharp
app.UseExceptionHandler("/Error");
app.UseHsts();
app.UseHttpsRedirection();
app.UseStaticFiles();
app.UseRouting();
app.UseCors();
app.UseAuthentication();
app.UseAuthorization();
// app.UseMyCustomMiddleware();
app.MapControllers();
```

| Middleware | Job (simple) |
|-----------|--------------|
| Exception handler | Catch errors nicely |
| HSTS | Tell browser "always use HTTPS" |
| HTTPS redirection | HTTP → HTTPS |
| Static files | Serve `.jpg`, `.css`, `.js` files |
| Routing | Find which endpoint matches the URL |
| CORS | Allow other websites to call you |
| Authentication | "Who are you?" 🪪 |
| Authorization | "Are you allowed?" 🔑 |
| Custom | Your own logic |
| Endpoints | Run controller / handler |

> 🧠 Memory trick: **E**very **H**appy **H**orse **S**tands **R**eady, **C**alm, **A**lert, **A**ctive → **C**ustom → **E**ndpoints.

---

## 4.8 `UseWhen` – Conditional Branch

### 🧒 Simple Explanation
Run a **branch of middlewares only if a condition is true**. After the branch, it **rejoins the main pipeline**.

### 💻 Code

```csharp
app.UseWhen(
    context => context.Request.Query.ContainsKey("username"),   // 1️⃣ condition
    app =>                                                      // 2️⃣ branch
    {
        app.Use(async (context, next) =>
        {
            await context.Response.WriteAsync("Hello from Middleware branch\n");
            await next(context);
        });
    });

app.Run(async context =>
{
    await context.Response.WriteAsync("Hello from middleware at main chain");
});
```

### 🎬 Animation

```mermaid
flowchart TD
    R["Request"] --> Q{"Query has 'username'?"}
    Q -- Yes --> BR["Branch middleware:<br/>Hello from Middleware branch"]
    BR --> MAIN["Main chain:<br/>Hello from middleware at main chain"]
    Q -- No --> MAIN
    MAIN --> RES["Response"]
```

| URL | Output |
|-----|--------|
| `/` | `Hello from middleware at main chain` |
| `/?username=Harsha` | `Hello from Middleware branch` + `Hello from middleware at main chain` |

🌍 **Real use:** run extra middlewares only if an auth token header is present.

### 📝 Summary
- Middleware = pipeline steps, run **in order**.
- `Run` → terminal. `Use` → can call `next`.
- Code flows **1 → 2 → 3 → 2 → 1**.
- Big logic → custom class (`IMiddleware` or **conventional** ⭐).
- Wrap with `UseXxx()` extension methods.
- Follow Microsoft's **recommended order**.
- `UseWhen` → conditional branch that rejoins main pipeline.
