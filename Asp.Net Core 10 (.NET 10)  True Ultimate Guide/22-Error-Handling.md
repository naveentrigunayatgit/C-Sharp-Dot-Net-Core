# 2️⃣2️⃣ Error Handling

---

## 22.1 Developer Exception Page vs Production Errors

- **In Development:** Show the detailed **Developer Exception Page** with full stack traces, line numbers, and request cookies to help developers debug.
- **In Production:** Never show stack traces! It looks unprofessional and leaks sensitive server path and database schema details to hackers! 🚨 Show a friendly, generic error page instead.

```csharp
// Program.cs
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
else
{
    // Catches unhandled server 500 exceptions:
    app.UseExceptionHandler("/Error");
    
    // Catches 404, 400, 403 HTTP status code errors:
    app.UseStatusCodePagesWithReExecute("/error/{0}");
}
```

---

## 22.2 Catching Status Codes: `UseStatusCodePagesWithReExecute`

If a user visits a non-existent URL like `/random-page`:
- By default, the browser gets an empty, ugly browser 404 screen.
- `app.UseStatusCodePagesWithReExecute("/error/{0}")` re-executes the request pipeline internally to `/error/404`, keeping the URL in the browser's address bar unchanged and rendering your custom styled 404 error view!

```csharp
// ErrorController.cs
public class ErrorController : Controller
{
    [Route("error/{statusCode}")]
    public IActionResult HttpStatusCodeHandler(int statusCode)
    {
        ViewBag.StatusCode = statusCode;
        switch (statusCode)
        {
            case 404:
                ViewBag.ErrorMessage = "Sorry, the page you requested could not be found.";
                break;
            case 500:
                ViewBag.ErrorMessage = "An internal server error occurred. Our engineers are notified.";
                break;
        }
        return View("CustomError");
    }
}
```

---

### 🎯 Interview Questions & Answers

1. **Why must `UseExceptionHandler` be placed first in the middleware pipeline?**
   *Answer:* Middleware executes like an onion (calling `next()`). To catch exceptions thrown by any downstream middleware or controller, `UseExceptionHandler` must wrap the entire chain.
2. **What is the difference between `UseStatusCodePagesWithRedirects` and `UseStatusCodePagesWithReExecute`?**
   *Answer:* `WithRedirects` sends an HTTP 302 redirect, changing the browser's URL to `/error/404` (bad for SEO and user context). `WithReExecute` re-runs the pipeline internally without changing the client URL or creating an extra HTTP roundtrip.
