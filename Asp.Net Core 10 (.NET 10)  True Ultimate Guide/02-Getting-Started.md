# 2️⃣ Getting Started

---

## 2.1 Setup Environment

### 🧰 Software you need

| Software | Why? | When to install |
|----------|------|-----------------|
| **Visual Studio** (Community 2022 is free) | The IDE to write & run code | Now |
| **SQL Server** | Database | Later (database section) |
| **Postman** | Send test requests | Later (HTTP section) |

### 🪜 Steps to install Visual Studio
1. Go to **visualstudio.microsoft.com** → download **Community 2022**.
2. Run `VisualStudioSetup.exe` → click **Yes** → **Continue**.
3. In **Workloads**, tick ✅ **ASP.NET and web development** (this is enough!).
   - Optional: **.NET desktop development** (console / Windows apps).
4. *Individual Components* → optional older runtimes. **.NET Framework** pieces are **not needed** for this course.
5. Click **Install**.
6. Open from **Start menu → Visual Studio 2022**.
7. **Sign in** with a Microsoft account (create one free at outlook.com if needed) – needed to activate the Community edition.

> 💡 To add/remove features later: Start menu → **Visual Studio Installer → Modify**.

---

## 2.2 Create Your First ASP.NET Core App

### 🪜 Steps
1. **File → New → Project**
2. Language: **C#**, Project type: **Web**
3. Choose **ASP.NET Core Empty** ✅
   - Why empty? The other templates create lots of files (controllers, views…) that confuse beginners. With Empty, **you write every line yourself** and understand it.
4. Name: `MyFirstApp` (no spaces). Location: e.g. `C:\AspNetCore`.
5. Uncheck **Configure for HTTPS** and **Docker** (learned later).
6. Click **Create**.

### 📂 What you get
Only one important C# file: **`Program.cs`** → the **entry point** (execution starts here).

```csharp
var builder = WebApplication.CreateBuilder(args); // 1. Create the builder
var app = builder.Build();                         // 2. Build the app

app.MapGet("/", () => "Hello World!");            // 3. When "/" is requested → reply "Hello World!"

app.Run();                                         // 4. Start the server (Kestrel)
```

### 🧒 Line by line (simple)

| Line | Meaning |
|------|---------|
| `WebApplication.CreateBuilder(args)` | Creates a **WebApplicationBuilder**. It loads **configuration** (e.g. connection strings), **environment** (Development/Production) and default **services**. |
| `builder.Build()` | Builds and gives you a **WebApplication** object (`app`). Use `app` to add **middleware** and endpoints. |
| `app.MapGet("/", ...)` | "If someone visits `http://localhost:port/`, send back `Hello World!`" |
| `app.Run()` | **Starts the server**. Without it nothing works! |

> 📌 **Top-level statements (C# 9+):** You don't need `static void Main()`. The compiler creates it for you behind the scenes.

### 🎬 Animation – What happens when you press F5

```
Frame 1: ▶️ You press F5 (Start Debugging)
Frame 2: 🏗️ CreateBuilder()  → loads config, environment, services
Frame 3: 🔨 Build()          → app object is ready
Frame 4: 🗺️ MapGet("/")      → "I'll answer requests to /"
Frame 5: 🚀 Run()            → Kestrel server starts (black terminal window appears)
Frame 6: 🌐 Browser opens http://localhost:5042/
Frame 7: 📨 Browser ──GET /──► Kestrel ──► your code
Frame 8: 📬 Browser ◄── "Hello World!" ✅
```

```mermaid
sequenceDiagram
    participant Dev as You (F5)
    participant K as Kestrel Server
    participant B as Browser
    participant C as Your Code
    Dev->>K: app.Run() starts server
    K->>B: Browser opens localhost:port
    B->>K: GET /
    K->>C: Forward request
    C-->>K: "Hello World!"
    K-->>B: Response "Hello World!"
```

> 💡 Zoom in the browser with **Ctrl +**.

---

## 2.3 Kestrel and Other Servers

### 🧒 Simple Explanation
Your app needs a **server** – a program that **listens** for requests and **sends** responses.

**Kestrel** = the **default, built-in, cross-platform HTTP server** of ASP.NET Core. 🦅

- During **development** → Kestrel works as the **development server**.
- In **production** → Kestrel works as the **application server**, and a **reverse proxy server** (IIS / Nginx / Apache) sits **in front** of it.

### ❓ Why a reverse proxy?
Kestrel **can** take requests from the internet, but it doesn't support advanced features like:
- ⚖️ Load balancing
- 🔁 URL rewriting
- 🔐 Authentication
- 🗃️ Caching

The reverse proxy handles those, then passes the request to Kestrel.

> 🏢 Analogy: **Reverse proxy = security guard / receptionist** at the building entrance. **Kestrel = the employee** who actually does the work.

### 🎬 Animation 1 – Only Kestrel

```
Frame 1: 🧑 Client ──request──► 🦅 Kestrel
Frame 2: 🦅 Kestrel packs the request into an HttpContext object 📦
Frame 3: 📦 HttpContext ──► 💻 Application Code
Frame 4: 💻 Code processes and writes the response
Frame 5: 🦅 Kestrel ──response──► 🧑 Client
```

### 🎬 Animation 2 – With Reverse Proxy (real production)

```mermaid
sequenceDiagram
    participant Client as Client (Internet)
    participant RP as Reverse Proxy (IIS/Nginx/Apache)
    participant K as Kestrel
    participant App as Application Code
    Client->>RP: HTTP Request
    Note over RP: Load balancing, URL rewrite,<br/>auth, caching
    RP->>K: Forward request
    K->>App: HttpContext (request body, headers, cookies, session)
    App-->>K: Response
    K-->>RP: Response
    RP-->>Client: Response
```

### 📦 What is HttpContext?
An object created **for every request** that holds everything about it: request (body, headers, cookies, session…) and the response you're building.

### 🧪 IIS Express
- A **lightweight IIS** for developers – it **simulates** a reverse proxy during development.
- Optional to use.
- IIS & IIS Express → **Windows only**. Nginx & Apache → mainly **Linux** (also Windows).

### 🔬 Experiment from the lecture
- Run the app → a **terminal window** opens → **that is Kestrel** running.
- Close that window → Kestrel stops → refresh the browser → ❌ **"This site can't be reached"**.
- ➡️ **Kestrel must be running** to receive requests.

```
Kestrel ON  🟢 : Browser ──► localhost:5042 ──► "Hello World!" ✅
Kestrel OFF 🔴 : Browser ──► localhost:5042 ──► ❌ Site can't be reached
```

---

## 2.4 launchSettings.json

### 📍 Where is it?
`Solution Explorer → Properties → launchSettings.json`

### 🧒 Simple Explanation
It decides **how your app starts** when you click ▶️ Run in Visual Studio:
- Which **server** (Kestrel or IIS Express)
- Which **port**
- Whether the **browser opens**
- Which **environment** (Development / Staging / Production)

A **profile** = a named group of these settings. The profile names appear in the **Run button dropdown** in the toolbar.

### 💻 Example

```json
{
  "iisSettings": {
    "windowsAuthentication": false,
    "anonymousAuthentication": true,
    "iisExpress": {
      "applicationUrl": "http://localhost:36920",
      "sslPort": 0
    }
  },
  "profiles": {
    "Kestrel": {                              // 👈 profile name (you can rename it)
      "commandName": "Project",               // 👈 "Project" = use Kestrel
      "dotnetRunMessages": true,              // show dotnet CLI messages in terminal
      "launchBrowser": true,                  // auto-open the browser
      "applicationUrl": "http://localhost:5166", // 👈 the URL + port
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"  // 👈 environment
      }
    },
    "IIS Express": {
      "commandName": "IISExpress",            // 👈 "IISExpress" = use IIS Express
      "launchBrowser": true,
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
    }
  }
}
```
> (Comments added for learning; real JSON files don't allow comments in strict mode.)

### 🔑 Settings explained

| Setting | Meaning |
|---------|---------|
| `commandName: "Project"` | Run with **Kestrel** |
| `commandName: "IISExpress"` | Run with **IIS Express** (→ forwards to Kestrel) |
| `dotnetRunMessages` | Show messages from `dotnet` CLI commands in the Kestrel terminal |
| `launchBrowser` | `true` → browser opens automatically |
| `applicationUrl` | `http://` + `localhost` (your own machine) + `:port` |
| `environmentVariables` | Global values, e.g. `ASPNETCORE_ENVIRONMENT` = Development / Staging / Production |
| `iisSettings` | Extra IIS Express settings: Windows authentication, port, SSL port |

### 🔢 About Port Numbers
- A **port** = an identification number for your app on the machine (like a **flat number** in a building 🏢 – the building is `localhost`).
- Randomly generated when the project is created; **you can change it**.
- Use a number **greater than 1024 and less than 65536** (ports below 1024 are reserved).

### 🎬 Animation – Choosing a profile

```
Toolbar: [ ▶ Kestrel ▾ ]
                │
     ┌──────────┴───────────┐
     ▼                      ▼
 ▶ Kestrel             ▶ IIS Express
 Browser ─► Kestrel    Browser ─► IIS Express ─► Kestrel
 localhost:5166        localhost:36920
```

### ✅ IIS / IIS Express extras (not in Kestrel)
HTTP access logs, port sharing, Windows authentication, process activation, configuration API.
(But in real life, Linux + Nginx is very popular and provides similar features.)

### 📝 Summary
- `Program.cs` → entry point; `CreateBuilder` → `Build` → `Map...` → `Run`.
- **Kestrel** = default server. **Reverse proxy** (IIS/Nginx/Apache) in front for production.
- **launchSettings.json** → profile name, server, port, browser, environment.
- In this course we mostly use **Kestrel**.
