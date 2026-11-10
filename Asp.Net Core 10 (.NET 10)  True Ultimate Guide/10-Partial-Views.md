# 🔟 Partial Views

---

## 10.1 What is a Partial View?

### 🧒 Simple Explanation
Imagine you have a card component that displays a product (product photo, title, price, "Add to Cart" button).
You need to show this card:
- On the **Home page** (Featured Products)
- On the **Search Results page**
- On the **Wishlist page**
- In the **Recommended Products carousel**

If you write the same card HTML in all 4 views, modifying the card design requires updating 4 files!
A **Partial View** is a **reusable mini-view** (sub-template) that can be embedded inside other views.

```
Main View (Products.cshtml)
┌──────────────────────────────────────┐
│  Search Filters                      │
│                                      │
│  [ Partial: _ProductCard (Book #1) ] │
│  [ Partial: _ProductCard (Book #2) ] │
│  [ Partial: _ProductCard (Book #3) ] │
│                                      │
│  Pagination                          │
└──────────────────────────────────────┘
```

> 💡 **Naming Convention:** Partial view file names begin with an underscore `_` (e.g. `_ProductCard.cshtml`) to distinguish them from full views.

---

## 10.2 Creating & Rendering a Partial View

### 1. The Partial View File
`Views/Shared/_ProductCard.cshtml`:

```html
@model Product

<div class="card my-2 shadow-sm" style="width: 18rem;">
    <div class="card-body">
        <h5 class="card-title">@Model.ProductName</h5>
        <h6 class="card-subtitle mb-2 text-muted">$@Model.Price.ToString("F2")</h6>
        <p class="card-text">Category: @Model.Category</p>
        <button class="btn btn-primary btn-sm">Add to Cart</button>
    </div>
</div>
```

---

## 10.3 Ways to Render a Partial View

### Method 1: `<partial>` Tag Helper ⭐ (Recommended modern syntax)
Asynchronous, clean HTML-like syntax:

```html
<!-- Rendering a single model object -->
<partial name="_ProductCard" model="featuredProduct" />

<!-- Inside a foreach loop -->
@foreach (var product in Model.Products)
{
    <partial name="_ProductCard" model="product" />
}
```

### Method 2: `@await Html.PartialAsync(...)`
Older C# helper syntax:
```html
@await Html.PartialAsync("_ProductCard", product)
```

---

## 10.4 `PartialViewResult` (Returning Partials from Controllers)

### 🧒 Real-World Use Case (AJAX updates)
In modern web apps, clicking "Load More" shouldn't refresh the whole page!
Instead, JavaScript sends an AJAX request, the Controller returns **just the HTML of the partial view**, and JavaScript inserts it directly into the DOM!

### 💻 Code

```csharp
public class ProductsController : Controller
{
    [Route("products/load-card/{id}")]
    public IActionResult LoadProductCard(int id)
    {
        Product product = _productService.GetProductById(id);
        
        // Returns only the HTML of _ProductCard.cshtml (no layout, no header, no footer!)
        return PartialView("_ProductCard", product);
    }
}
```

---

### 📝 Summary
- **Partial Views** are reusable view snippets that render within parent views.
- Naming convention: prefixed with `_` (e.g., `_ProductCard.cshtml`).
- Stored in `Views/{Controller}` (controller-specific) or `Views/Shared` (app-wide).
- Render using modern `<partial name="..." model="..." />` tag helper.
- Controllers can return `PartialViewResult` via `return PartialView(...)` for AJAX requests.

---

### 🎯 Interview Questions & Answers

1. **What is a Partial View in ASP.NET Core?**
   *Answer:* A reusable Razor `.cshtml` file rendered inside another view, without running its own `_ViewStart` or master layout.
2. **What is the recommended way to render a partial view in modern ASP.NET Core?**
   *Answer:* Using the `<partial name="_ViewName" model="ModelData" />` tag helper, which renders asynchronously and provides cleaner markup.
3. **When would a Controller return `PartialView()`?**
   *Answer:* In AJAX / dynamic updates where the client-side JavaScript requests only an HTML snippet to update part of an existing page without a full reload.
