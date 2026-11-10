# 1️⃣1️⃣ View Components

---

## 11.1 What is a View Component?

### 🧒 Simple Explanation
Suppose you have a **Shopping Cart Summary Widget** 🛒 showing the current item count and cart total.
This widget must appear in the navigation bar on **every single page** (Home, Catalog, Contact, Account, Blog).

If you use a Partial View:
- The parent Controller of **every page** would have to fetch the cart data from the database and pass it down to the view! That pollutes every controller with cart logic! 😫

A **View Component** is like a **self-contained mini-controller with its own view**:
- It can inject its own services and fetch its own data from the database.
- It is completely independent of the parent controller!
- It does **not** handle HTTP requests directly (no action filters, no routing). It is rendered inside a view.

```mermaid
flowchart TD
    ParentView["📄 Any View (e.g. Products.cshtml)"] --> VC["🧩 View Component (CartSummaryViewComponent)"]
    VC --> Service["🔌 Injects ICartService & Fetches Database Data"]
    VC --> View["🖼️ Renders Views/Shared/Components/CartSummary/Default.cshtml"]
    View --> ParentView
```

---

## 11.2 Creating a View Component

### 🪜 Steps
1. Create a class in a folder named `ViewComponents`.
2. Class name should end with `ViewComponent` (e.g. `CartSummaryViewComponent`) and inherit from **`Microsoft.AspNetCore.Mvc.ViewComponent`**.
3. Implement the **`InvokeAsync(...)`** method (can be async or sync `Invoke`).
4. Return `View(data)` from `InvokeAsync`.
5. Place the view in:
   `Views/Shared/Components/{ComponentName}/Default.cshtml` (where `{ComponentName}` is the class name without `ViewComponent`).

### 💻 Code

```csharp
// ViewComponents/CartSummaryViewComponent.cs
using Microsoft.AspNetCore.Mvc;

namespace MyStore.ViewComponents
{
    public class CartSummaryViewComponent : ViewComponent
    {
        private readonly ICartService _cartService;

        // View components support Dependency Injection via constructor!
        public CartSummaryViewComponent(ICartService cartService)
        {
            _cartService = cartService;
        }

        public async Task<IViewComponentResult> InvokeAsync(string theme = "light")
        {
            CartModel cart = await _cartService.GetCurrentUserCartAsync();
            ViewBag.Theme = theme;
            return View(cart); // Renders Default.cshtml
        }
    }
}
```

```html
<!-- Views/Shared/Components/CartSummary/Default.cshtml -->
@model CartModel

<div class="cart-box badge bg-@ViewBag.Theme text-dark p-2">
    <span>🛒 Items: <strong>@Model.TotalItems</strong></span> |
    <span>Total: <strong>$@Model.TotalPrice.ToString("F2")</strong></span>
</div>
```

---

## 11.3 Invoking View Components

### Method 1: Modern Tag Helper Syntax ⭐
First ensure `_ViewImports.cshtml` has `@addTagHelper *, YourProjectNamespace`.
Then use the `<vc:...>` prefix:

```html
<!-- Parameter names match InvokeAsync parameters -->
<vc:cart-summary theme="warning" />
```

### Method 2: C# Helper Method
```html
@await Component.InvokeAsync("CartSummary", new { theme = "warning" })
```

---

## 11.4 Returning View Components from Controllers (`ViewComponentResult`)

For dynamic AJAX reloads:
```csharp
[Route("cart-summary")]
public IActionResult GetCartSummary()
{
    // Returns rendered HTML of the View Component
    return ViewComponent("CartSummary", new { theme = "warning" });
}
```

---

## 11.5 Partial Views vs View Components

| Feature | Partial View | View Component |
|---------|--------------|----------------|
| **Data Source** | Receives data only from the parent view | Can fetch its own data independently via DI |
| **Logic** | View only (no dedicated C# class) | Dedicated C# class + Razor template |
| **Parent Controller Impact** | Controller must prepare its data | Zero controller impact |
| **Use cases** | Reusable card layouts, form fields | Dynamic widgets, sidebars, cart counters, menus |

---

### 🎯 Interview Questions & Answers

1. **What is a View Component in ASP.NET Core?**
   *Answer:* A reusable, self-contained UI element consisting of a C# class and a Razor view, capable of injecting services and fetching its own data independently of the parent controller.
2. **Where does ASP.NET Core search for View Component templates?**
   *Answer:* In `Views/{Controller}/Components/{ComponentName}/Default.cshtml` and `Views/Shared/Components/{ComponentName}/Default.cshtml`.
3. **Can a View Component receive parameters?**
   *Answer:* Yes, parameters passed in `<vc:component-name param1="val" />` or `Component.InvokeAsync("Name", new { param1 = "val" })` are passed directly into the `InvokeAsync(...)` method.
