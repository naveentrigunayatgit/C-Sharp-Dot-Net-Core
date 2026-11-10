# 9️⃣ Layout Views

---

## 9.1 What is a Layout View?

### 🧒 Simple Explanation
Imagine creating a website with 50 pages.
Every page needs the **same Header**, the **same Navigation Bar**, the **same Footer**, and the **same CSS stylesheets**.
Would you copy-paste the header and footer HTML into all 50 files?
No way! If you want to change the company logo or copyright year, you'd have to edit all 50 files! 😱

A **Layout View** (conventionally named **`_Layout.cshtml`**) is a master template that defines the common page structure. Individual child views only provide their own unique page content, which gets inserted into the layout!

```mermaid
flowchart TD
    subgraph Master ["Master Layout (_Layout.cshtml)"]
        H["🔝 Common Header & Navbar"]
        RB["⚡ @RenderBody() (Placeholder)"]
        F["🔻 Common Footer & Copyright"]
    end

    V1["📄 Products.cshtml"] -->|"Injected into"| RB
    V2["📄 ContactUs.cshtml"] -->|"Injected into"| RB
```

---

## 9.2 Creating a Layout View & `@RenderBody()`

### 🪜 Steps
1. Create `_Layout.cshtml` in the **`Views/Shared`** folder.
2. In the layout file, write standard HTML (`<!DOCTYPE html>`, `<head>`, `<nav>`, `<footer>`).
3. Inside the `<main>` container, call **`@RenderBody()`**.
   - `@RenderBody()` is the designated placeholder where the child view's content is rendered!

### 💻 Code

```html
<!-- Views/Shared/_Layout.cshtml -->
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>@ViewData["Title"] - My ASP.NET App</title>
    <link rel="stylesheet" href="~/css/site.css" />
</head>
<body>
    <header>
        <nav class="navbar">
            <a href="/">Home</a> |
            <a href="/products">Products</a> |
            <a href="/about">About Us</a>
        </nav>
    </header>

    <main class="container">
        <!-- Child view content appears right here: -->
        @RenderBody()
    </main>

    <footer>
        <p>&copy; @DateTime.Now.Year - My Company. All rights reserved.</p>
    </footer>
</body>
</html>
```

---

## 9.3 `_ViewStart.cshtml` (Global Layout Assignment)

### 🧒 Simple Explanation
Instead of writing `@{ Layout = "_Layout"; }` at the top of every single view, ASP.NET Core has a magic file called **`_ViewStart.cshtml`** in the `Views` root folder.
Code inside `_ViewStart.cshtml` **runs automatically before any view executes**!

```html
<!-- Views/_ViewStart.cshtml -->
@{
    Layout = "_Layout";
}
```

Now, every view in your app uses `_Layout.cshtml` automatically without having to specify it!
If a specific view wants **no layout** (e.g. an email template or popup window):
```html
@{
    Layout = null; // Overrides _ViewStart!
}
```

---

## 9.4 Layout Sections (`@RenderSection`)

### 🧒 Simple Explanation
What if only **one specific page** needs an extra script (like Google Maps SDK or a Chart library), but other pages do not?
You can define **Sections** in your Layout using **`@RenderSection("SectionName", required: false)`**!

### 💻 Code

```html
<!-- In Views/Shared/_Layout.cshtml -->
<body>
    <main>@RenderBody()</main>

    <script src="~/js/global.js"></script>
    
    <!-- Optional placeholder for page-specific scripts -->
    @RenderSection("Scripts", required: false)
</body>
```

```html
<!-- In Views/Home/Contact.cshtml -->
@{
    ViewData["Title"] = "Contact Us";
}

<h1>Contact Us</h1>
<div id="map"></div>

<!-- Child view populates the section: -->
@section Scripts {
    <script src="https://maps.googleapis.com/maps/api/js"></script>
    <script>
        initMap();
    </script>
}
```

---

## 9.5 Nested Layout Views

You can nest layouts inside other layouts!
- **Level 1 (Root Layout):** `_Layout.cshtml` (Header, Footer, HTML shell).
- **Level 2 (Admin Sub-Layout):** `_AdminLayout.cshtml` (Admin sidebar with Dashboard links) using `_Layout.cshtml` as its master.
- **Level 3 (Admin Page):** `ManageUsers.cshtml` using `_AdminLayout.cshtml`.

```
[ Root Layout: Header + Footer ]
       └── [ Admin Layout: Sidebar + Table container ]
                 └── [ View: User List table ]
```

---

### 📝 Summary
- **Layout Views** (`_Layout.cshtml`) centralize site-wide UI templates.
- **`@RenderBody()`** specifies where the child view renders.
- **`_ViewStart.cshtml`** applies default layout rules globally to all views.
- **`@RenderSection`** allows child views to inject custom scripts/styles into specific layout slots.
- Sections can be mandatory (`required: true`) or optional (`required: false`).

---

### 🎯 Interview Questions & Answers

1. **What is a Layout View in ASP.NET Core?**
   *Answer:* A master `.cshtml` template containing common markup (headers, footers, stylesheets) that wraps around individual action views.
2. **What does `@RenderBody()` do?**
   *Answer:* It marks the exact location in the layout where the child view's content should be injected.
3. **What is the purpose of `_ViewStart.cshtml`?**
   *Answer:* It runs before every view is rendered, typically used to set the default `Layout` property for all views.
4. **How do you pass optional JavaScript files from a view to a layout?**
   *Answer:* Use `@section SectionName { ... }` in the view, and render it in the layout with `@RenderSection("SectionName", required: false)`.
