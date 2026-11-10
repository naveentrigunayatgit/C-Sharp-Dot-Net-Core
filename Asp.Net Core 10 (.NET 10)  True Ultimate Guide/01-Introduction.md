# 1️⃣ Introduction to ASP.NET Core

---

## 1.1 What is ASP.NET Core?

### 🧒 Simple Explanation
ASP.NET Core is a **toolbox from Microsoft** that you use to build:
- 🌐 **Websites / Web applications** (small, medium, or huge)
- 🔌 **REST API services** – a "back-end" that gives **data** to websites and mobile apps

Think of it like a **restaurant kitchen** 🍳:
- The **customer** (browser / mobile app) places an order (request).
- The **kitchen** (ASP.NET Core app) cooks it.
- The **waiter** brings back the food (response).

### ⭐ Key Features

| Feature | What it means (simple) |
|---------|------------------------|
| **Cross-platform** | Runs on **Windows, Linux, macOS** |
| **High-performance** | Very fast – handles lots of requests |
| **Open-source** | Code is free on GitHub → frequent updates |
| **Cloud-ready** | Works great with **Microsoft Azure** out of the box |
| **Built-in Dependency Injection** | Objects are created and given to you automatically (later section) |
| **Modular & Unit testable** | Use only what you need, easy to test |

### 🖥️ Where does it run? (Hosting)
After you finish building the app, you **host** it (install it on a server) so it can receive requests.

- **Developer machine** → usually Windows or Mac
- **Server machine** → usually Linux
- **Kestrel** → the default **application server** (built in)
- **Reverse proxies** → IIS, Nginx, Apache (sit in front of Kestrel)
- **Docker** → a container that can run Windows or Linux

### 🎬 Animation – Where your app lives

```
Frame 1:  👨‍💻 You write code on Windows/Mac
              [ MyApp ]

Frame 2:  📦 You publish it
              [ MyApp ] ───────► 🚚

Frame 3:  🐧 It lands on a Linux server
              🖥️ Server: [ Nginx ] → [ Kestrel ] → [ MyApp ]

Frame 4:  🌍 Users all over the world send requests
              🧑 📱 💻 ───► 🖥️ Server ───► "Hello World!"
```

---

## 1.2 The 4 Flavors of ASP.NET Core

```mermaid
flowchart TD
    A["ASP.NET Core"] --> B["ASP.NET Core MVC<br/>Model + View + Controller<br/>Full web pages"]
    A --> C["ASP.NET Core Web API<br/>Model + Controller, no View<br/>Returns only DATA (JSON)"]
    A --> D["Razor Pages<br/>Simple page-focused apps"]
    A --> E["Blazor<br/>C# on server AND browser"]
```

| Flavor | Use it when... | Example |
|--------|----------------|---------|
| **MVC** | You want full HTML pages from the server | An online shop website |
| **Web API** | You want only **data** (JSON). Front-end made in React, Angular, Xamarin, Ionic | Backend for a mobile app |
| **Razor Pages** | Simple pages, page-by-page | A small contact-us site |
| **Blazor** | Team wants **only C#**, no JavaScript | Internal company dashboard |

> ⚠️ **ASP.NET Core MVC ≠ ASP.NET MVC**. The old "ASP.NET MVC" was part of the old .NET Framework. Don't mix them up!

🔥 **Most used in real projects: MVC and Web API** (this course focuses on those two).

### 🎬 Animation – MVC vs Web API

```
MVC:
  Browser ──"GET /products"──► Controller ──► Model (data) ──► View (HTML)
  Browser ◄────────── full HTML page 🖼️ ─────────────────────────┘

Web API:
  React/Mobile ──"GET /api/products"──► Controller ──► Model (data)
  React/Mobile ◄────── JSON only { "id":1, "name":"Pen" } 📄 ──┘
  (React/Mobile draws the screen by itself)
```

### 📚 Prerequisites
- **C#** with OOP: classes, inheritance, interfaces
- **HTML, CSS, JavaScript** – intermediate level
- Everything else is learned along the way 🙂

---

## 1.3 WebForms vs ASP.NET MVC vs ASP.NET Core

### 🕰️ Timeline

```mermaid
flowchart LR
    A["2002<br/>ASP.NET Web Forms"] --> B["2009<br/>ASP.NET MVC"] --> C["2016<br/>ASP.NET Core"]
```

### 🧒 The story in simple words

**1. Web Forms (2002) – "The heavy backpack" 🎒**
- Tried to make the web **stateful** (remember everything).
- Stored page state in a hidden thing called **ViewState**.
- ViewState had to travel **browser → server → browser on EVERY request**.
- Bigger app ⇒ bigger ViewState ⇒ **slower**.
- Also ran a heavy **page life cycle** (many server events) for each request.
- Hard to **unit test**.

**2. ASP.NET MVC (2009) – "Cleaner, but still tied to Windows" 🪟**
- Used **Model-View-Controller** → clean separation → easy to unit test.
- BUT it was built on old components like **`System.Web`** → partly slow.
- **Not cross-platform** → basically Windows only.

**3. ASP.NET Core (2016) – "Light, fast, runs anywhere" 🚀**
- Built **from scratch**, on top of **.NET Core** (cross-platform).
- Design goals: **performance, cloud-friendly, cross-platform**.

### 🎬 Animation – The ViewState problem

```
Web Forms request #1:  Browser ──[ data + ViewState 🎒(10 KB) ]──► Server
Web Forms request #2:  Browser ──[ data + ViewState 🎒🎒(50 KB) ]──► Server
Web Forms request #3:  Browser ──[ data + ViewState 🎒🎒🎒(200 KB) ]──► Server  🐢 slow!

ASP.NET Core request:  Browser ──[ only data ✉️ ]──► Server  ⚡ fast!
```

### 📊 Comparison Table

| Point | Web Forms | ASP.NET MVC | ASP.NET Core |
|-------|-----------|-------------|--------------|
| Year | 2002 | 2009 | 2016 |
| Performance | 🐢 Slow (ViewState, page life cycle) | 😐 Partly slow (`System.Web`) | ⚡ Fast |
| Platform | Windows only | Windows only | Windows, Linux, Mac |
| Cloud friendly | ❌ No | ⚠️ Not 100% | ✅ First-class (Azure) |
| Open source | ❌ No | ✅ Yes | ✅ Yes (more popular) |
| Pattern | Event-driven (button click → server event) | MVC | MVC |
| Dependency Injection | ❌ | Optional add-on | ✅ Built-in |
| Unit testing | Hard | Easy | Very easy + modular |
| Future | ❌ Not for new work | ⚠️ May be dropped | ✅ **The future** |

### 📝 Summary
- ASP.NET Core = **cross-platform, fast, open-source** framework for web apps & APIs.
- 4 parts: **MVC, Web API, Razor Pages, Blazor**.
- It fixes Web Forms' **ViewState slowness** and MVC's **Windows-only** limitation.
- **ASP.NET Core is the future** of .NET web development.
