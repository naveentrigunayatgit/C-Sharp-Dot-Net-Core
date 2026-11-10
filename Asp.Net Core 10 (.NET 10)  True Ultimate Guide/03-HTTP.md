# 3️⃣ HTTP – How Browser and Server Talk

---

## 3.1 Introduction to HTTP

### 🧒 Simple Explanation
**HTTP = HyperText Transfer Protocol** → a **set of rules** for how browsers ask and servers answer.

It's like a **question & answer** game:
- 🙋 Browser asks a **question** → **Request**
- 🧑‍🏫 Server gives an **answer** → **Response**

- **HTTPS** = HTTP + **SSL** security layer 🔒
- Invented by **Tim Berners-Lee** (1990s), standardized by **IETF**.

### 🎬 Animation

```mermaid
sequenceDiagram
    participant B as Browser
    participant K as Kestrel
    participant C as App Code
    B->>K: HTTP Request (GET /)
    K->>C: Forward request
    C-->>K: "Hello World!"
    K-->>B: HTTP Response
```

### 🔍 See it yourself (Chrome DevTools)
1. Run the app.
2. Press **Ctrl + Shift + I** → **Network** tab.
3. (Optional) Settings ⚙️ → uncheck **Show overview** for more space.
4. **Refresh** → click the `localhost` request → see URL, method, status code, request & response headers.

---

## 3.2 HTTP Response

### 📜 Response message format

```
HTTP/1.1 200 OK                         ← Start line (version, status code, description)
Date: Mon, 01 Jan 2030 10:00:00 GMT     ← Response headers (key: value)
Server: Kestrel
Content-Type: text/plain; charset=utf-8
                                        ← Empty line (separator)
Hello World!                            ← Response body (actual content)
```

| Part | Meaning |
|------|---------|
| **Start line** | HTTP version (1.1 / 2 / 3) + **status code** + **status description** |
| **Headers** | Key-value pairs, one per line, `Key: Value` |
| **Empty line** | Separates headers from body |
| **Body** | The real content: text, HTML, JSON, an image… |

### 🎬 Animation – Building a response

```
Frame 1: 📝 HTTP/1.1 200 OK
Frame 2: 📝 HTTP/1.1 200 OK
         🏷️ Content-Type: text/plain
         🏷️ Date: ...
Frame 3: 📝 HTTP/1.1 200 OK
         🏷️ Content-Type: text/plain
         🏷️ Date: ...
         ⬜ (empty line)
         📦 Hello World!
Frame 4: 🚀 Sent to browser!
```

> 🔍 DevTools → Response Headers → **View source** shows the raw message.

---

## 3.3 HTTP Status Codes

### 🚦 Status code = a signal from server to browser

| Code | Description | Meaning (simple) | Example |
|------|-------------|------------------|---------|
| **101** | Switching Protocols | Changing protocol | HTTP → WebSocket/HTTPS |
| **200** | OK ✅ | Success (default) | Page loaded fine |
| **302** | Found ↪️ | Redirect to another URL | `/view-courses` → `/courses-view` |
| **304** | Not Modified 🗃️ | Use your cached copy | Image already in browser cache |
| **400** | Bad Request ❌ | Request data is wrong/missing | Course ID not supplied |
| **401** | Unauthorized 🔐 | Wrong login/credentials | Wrong password / OTP |
| **404** | Not Found 🔍 | URL doesn't exist | `/abcxyz` |
| **500** | Internal Server Error 💥 | Exception in server code | Bug in code |

> 🧠 Trick: **1xx** info, **2xx** success, **3xx** redirect, **4xx** client mistake, **5xx** server mistake.

### 💻 Setting status code in code
`MapGet` can only **return a value**. To **write code**, use `app.Run` (more in the Middleware section).

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.Run(async (HttpContext context) =>
{
    if (1 == 1)                                   // dummy condition
        context.Response.StatusCode = 200;        // OK
    else
        context.Response.StatusCode = 400;        // Bad Request

    await context.Response.WriteAsync("Hello World!"); // writes the body
});

app.Run();
```

- `HttpContext` → created automatically for every request.
- `context.Response.StatusCode` → set the code; **description is added automatically** by Kestrel.
- `context.Response.WriteAsync(...)` → write to the response body.

### ⏳ async / await (simple)
- Methods ending in `Async` take time ⇒ put **`await`** before them → "wait till finished before the next line".
- If you use `await` anywhere in a function, mark the function **`async`**.

### 🎬 Animation

```
Frame 1: Browser ──GET /──► Server
Frame 2: Code: StatusCode = 400
Frame 3: Code: WriteAsync("Hello World!")
Frame 4: Browser ◄── "HTTP/1.1 400 Bad Request" + "Hello World!"
         DevTools shows: 🔴 400
```

---

## 3.4 HTTP Response Headers

### 🧒 Simple Explanation
Key-value info **from server to browser** about the response: what type it is, how to cache it, etc. Normally the user doesn't see them.

### 💻 Adding headers

```csharp
app.Run(async (HttpContext context) =>
{
    context.Response.Headers["MyKey"] = "my value";      // custom header
    context.Response.Headers["Server"] = "My server";    // rename server (Kestrel still runs!)
    context.Response.Headers["Content-Type"] = "text/html"; // tell browser: this is HTML

    await context.Response.WriteAsync("<h1>Hello</h1>");
    await context.Response.WriteAsync("<h2>World</h2>");
});
```

- `Response.Headers` is an `IHeaderDictionary` (a dictionary → add/remove/clear).
- Keys: no spaces. Values: can have spaces.

### 📋 Common response headers

| Header | Meaning | Example |
|--------|---------|---------|
| `Date` | When the response was created | `Mon, 01 Jan 2030 ...` |
| `Server` | Server software name | `Kestrel` |
| `Content-Type` | **MIME type** of body | `text/plain`, `text/html`, `application/json`, `application/xml` |
| `Content-Length` | Body size in bytes (set automatically) | `12` |
| `Cache-Control` | Caching rules | `no-cache`, `max-age=60` |
| `Set-Cookie` | Store a cookie in the browser | (later section) |
| `Access-Control-Allow-Origin` | CORS | (later section) |
| `Location` | Redirect target URL | (with 302) |

### 🎬 Animation – Why Content-Type matters

```
Without Content-Type:  Body "<h1>Hello</h1>"  → browser shows:  <h1>Hello</h1>   (plain text 😕)
With text/html:        Body "<h1>Hello</h1>"  → browser shows:  𝗛𝗲𝗹𝗹𝗼            (big heading 😃)
```

```
Cache-Control: max-age=60
  t=0s   Browser ──► Server   (download 📥)
  t=30s  Browser uses cache 🗃️ (no download)
  t=61s  Browser ──► Server   (download again 📥)
```

---

## 3.5 HTTP Request

### 📜 Request message format

```
GET /hello HTTP/1.1                 ← Start line (method, URL path, version)
Host: localhost:6734                ← Request headers
User-Agent: Mozilla/5.0 ...
Accept: text/html
                                    ← Empty line
(request body – empty for GET)      ← Request body
```

| Part | Meaning |
|------|---------|
| **Method** | Type of request: `GET`, `POST`, `PUT`, `PATCH`, `DELETE` |
| **URL** | Path after the port, e.g. `/`, `/courses`, `/support` |
| **Version** | HTTP/1.1 by default |
| **Headers** | Browser → server info |
| **Body** | Data sent to server (**GET has no body; POST has a body**) |

> Request = browser ➡️ server. Response = server ➡️ browser. They are opposite directions.

### 💻 Reading the request in code

```csharp
app.Run(async (HttpContext context) =>
{
    string path   = context.Request.Path;    // e.g. "/hello"
    string method = context.Request.Method;  // e.g. "GET"

    context.Response.Headers["Content-Type"] = "text/html";
    await context.Response.WriteAsync($"<p>{path}</p>");
    await context.Response.WriteAsync($"<p>{method}</p>");
});
```

### 🎬 Animation

```
Frame 1: You type  http://localhost:6734/other-path  ⌨️
Frame 2: Browser builds:  GET /other-path HTTP/1.1
Frame 3: Kestrel → ASP.NET Core creates HttpContext 📦
         context.Request.Path   = "/other-path"
         context.Request.Method = "GET"
Frame 4: Response body:  /other-path  GET
```

---

## 3.6 Query String

### 🧒 Simple Explanation
A way to **send small values** from browser to server **inside the URL**.

```
http://localhost:5000/dashboard?id=1&name=Scott
                     └──path──┘ └──query string──┘
```
- `?` separates the **path** from the **query string**
- `key=value` pairs
- `&` separates pairs
- ❌ No spaces

- **GET** → query string is in the **URL**.
- **POST** → the same kind of data goes into the **request body**.

### 💻 Code

```csharp
app.Run(async (HttpContext context) =>
{
    context.Response.Headers["Content-Type"] = "text/html";

    if (context.Request.Method == "GET")
    {
        if (context.Request.Query.ContainsKey("id"))   // ✅ always check first!
        {
            string id = context.Request.Query["id"];
            await context.Response.WriteAsync($"<p>{id}</p>");
        }
    }
});
```

- `Request.Query` → `IQueryCollection` (dictionary-like).

### 🎬 Animation

```
Frame 1: URL → /?id=1&name=Scott
Frame 2: ASP.NET Core splits it:
         ┌──────┬────────┐
         │ id   │ 1      │
         │ name │ Scott  │
         └──────┴────────┘
Frame 3: Query.ContainsKey("id") → true ✅
Frame 4: Response → 1
```

🌍 **Real-world:** `/course?id=5` → server fetches course #5 from the database and shows it.
(Another way to send values is **routing** – see Routing section.)

---

## 3.7 HTTP Request Headers

### 🧒 Simple Explanation
Key-value info **from browser to server**: "here's what I am, what I'm sending, and what I want back."

### 📋 Common request headers

| Header | Meaning |
|--------|---------|
| `Accept` | Response type browser wants (`text/html`) – server *should* respect it |
| `Accept-Language` | Language wanted (`en-US`) |
| `Content-Type` | Type of the **request body** (`application/x-www-form-urlencoded`, `application/json`, `multipart/form-data`) – mainly POST |
| `Content-Length` | Size of request body |
| `Date` | Date of request |
| `Host` | Server domain name |
| `User-Agent` | Browser + OS details (e.g. `Mozilla/5.0 (Windows NT 10.0) ... Chrome/97`) |
| `Cookie` | Cookies sent to server |

### 💻 Code

```csharp
app.Run(async (HttpContext context) =>
{
    context.Response.Headers["Content-Type"] = "text/html";

    if (context.Request.Headers.ContainsKey("User-Agent"))   // header names are case-insensitive
    {
        string userAgent = context.Request.Headers["User-Agent"];
        await context.Response.WriteAsync($"<p>{userAgent}</p>");
    }
});
```

### 🎬 Animation – Server reads User-Agent

```
Chrome  ──User-Agent: ...Chrome/97...──►  Server: "Hi Chrome! Here's an extra button 🔘"
Firefox ──User-Agent: ...Firefox/96...─►  Server: "Hi Firefox! Normal page 📄"
```

> ❓ Can I add my own request headers in the browser? Not easily → use **Postman**.

---

## 3.8 Postman

### 🧒 Simple Explanation
**Postman** = a tool that lets **you** act as the browser with **full control**:
- Send **GET, POST, PUT, DELETE** requests
- Add **custom headers**
- Send **body** data (form data, JSON, XML, raw text)
- See response status, headers, body

### 🪜 Steps
1. Download from **postman.com** → install (sign-in optional).
2. Click **+** for a new tab.
3. Run your app, copy the URL (e.g. `http://localhost:6734`).
4. Paste in Postman → **Send**.
5. **Headers** tab → add `authorization` = `101` → **Send**.

### 💻 Read the custom header

```csharp
app.Run(async (HttpContext context) =>
{
    if (context.Request.Headers.ContainsKey("authorization"))
    {
        string auth = context.Request.Headers["authorization"];
        await context.Response.WriteAsync($"<p>{auth}</p>");
    }
});
```
Result in Postman: **200 OK**, body `101` ✅

### 🎬 Animation

```
Frame 1: 📮 Postman: GET http://localhost:6734
         Headers: authorization = 101
Frame 2: ──────────► Server reads Request.Headers["authorization"]
Frame 3: ◄────────── 200 OK, body: 101
```

---

## 3.9 GET vs POST – Part 1

### 📋 Main request methods
`GET`, `POST`, `PUT`, `PATCH`, `DELETE` (last three mostly in Web API).

### 🧒 The difference is the INTENTION

| | GET 📥 | POST 📤 |
|--|--------|---------|
| Intention | **Retrieve** data from server | **Send** data to server (to save/insert) |
| Request body | **Empty** | **Has data** |
| Where values go | URL query string | Request body |
| Example | Open a page, Google search, view course by ID | Registration form, login form |
| Browser address bar | ✅ Yes | ❌ Needs a form/Postman |

> Rule of thumb: **Open a page → GET. Submit a form → POST.**

### 🎬 Animation

```
GET:   Browser ──"give me course id=1"──► Server
       Browser ◄── title, reviews, lectures 📚 ── Server
       (Small info sent, BIG info received → intention: RETRIEVE)

POST:  Browser ──"name, email, password, phone" 📝──► Server ──► 💾 Database
       Browser ◄── "Registration successful ✅" ── Server
       (BIG info sent → intention: SEND/SAVE)
```

### Body types for POST
- **form-data**
- **x-www-form-urlencoded** (query-string style: `firstName=Scott&age=20`)
- **raw**: JSON, XML, text

In Postman: choose **POST** → **Body** → **raw** → type `hello` → Send.

---

## 3.10 GET vs POST – Part 2 (Reading the Request Body)

### 🧒 Simple Explanation
`Request.Body` is a **Stream** (like reading a file), not a string. Use **`StreamReader`** to read it.

### 💻 Read the body as text

```csharp
using Microsoft.AspNetCore.WebUtilities;    // QueryHelpers
using Microsoft.Extensions.Primitives;      // StringValues

app.Run(async (HttpContext context) =>
{
    // 1. Read the body stream into a string
    StreamReader reader = new StreamReader(context.Request.Body);
    string body = await reader.ReadToEndAsync();   // e.g. "firstName=Scott&age=20&age=30"

    // 2. Parse query-string text into a dictionary
    Dictionary<string, StringValues> queryDict = QueryHelpers.ParseQuery(body);

    // 3. Read a value
    if (queryDict.ContainsKey("firstName"))
    {
        string firstName = queryDict["firstName"][0];   // first value
        await context.Response.WriteAsync(firstName);   // "Scott"
    }
});
```

### ❓ Why `StringValues` and not `string`?
The same key can appear **more than once**: `age=20&age=30`.
- `string` → holds 1 value
- `StringValues` → holds **many** values (`["20", "30"]`)

```csharp
foreach (var age in queryDict["age"])
{
    await context.Response.WriteAsync(age + "\n");  // 20, 30
}
```

### 🎬 Animation

```
Frame 1: 📮 Postman POST  body(raw): firstName=Scott&age=20&age=30
Frame 2: 🌊 Request.Body (Stream)  ~~~~~~~~~~~~~
Frame 3: 📖 StreamReader.ReadToEndAsync() → "firstName=Scott&age=20&age=30"
Frame 4: 🔧 QueryHelpers.ParseQuery()
         ┌───────────┬──────────────┐
         │ firstName │ ["Scott"]    │
         │ age       │ ["20","30"]  │
         └───────────┴──────────────┘
Frame 5: queryDict["firstName"][0] → "Scott" ✅
```

> ⚠️ This is the **raw/manual way** (good for interviews & understanding). In real projects you'll use **Model Binding** (later section) which does all this automatically.

> 🐞 Debug tip: Chrome sends **2 requests** at start (page + `favicon.ico`) – press Continue twice when using breakpoints.

### 📝 Summary
- HTTP = request/response rules. Request & response both have **start line, headers, empty line, body**.
- Status codes: 200 OK, 302 redirect, 304 cache, 400 bad, 401 unauthorized, 404 not found, 500 error.
- `context.Request` → `Path`, `Method`, `Query`, `Headers`, `Body`.
- `context.Response` → `StatusCode`, `Headers`, `WriteAsync()`.
- GET = retrieve (no body). POST = send (has body).
- Postman = full control over requests.
