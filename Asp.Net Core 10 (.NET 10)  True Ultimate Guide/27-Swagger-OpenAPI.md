# 2️⃣7️⃣ Swagger / OpenAPI & API Versioning

---

## 27.1 What is OpenAPI and Swagger?

### 🧒 Simple Explanation
When you build a Web API, frontend developers (React, Angular, iOS) need to know:
- What endpoints exist?
- What parameters are required?
- What does the JSON response look like?
Writing Word documents or Postman collections manually is slow and quickly goes out of date.

**OpenAPI** is a standard machine-readable specification for REST APIs.
**Swagger** is a tool that reads your C# code and automatically generates an **interactive web page** (`/swagger`) where developers can explore endpoints and click **"Try it out"** to test live API calls in the browser! 🎉

```csharp
// Program.cs
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();   // Serves the raw OpenAPI JSON specification
    app.UseSwaggerUI(); // Serves the interactive Swagger web dashboard
}
```

---

## 27.2 Content Negotiation (Accept Headers)

### 🧒 JSON vs XML
By default, ASP.NET Core outputs JSON.
What if a legacy enterprise client specifically requests **XML** via `Accept: application/xml`?

Enable XML Output Formatter in `Program.cs`:
```csharp
builder.Services.AddControllers(options =>
{
    options.RespectBrowserAcceptHeader = true; // Respect client's Accept header!
})
.AddXmlSerializerFormatters();
```

---

## 27.3 API Versioning

### 🧒 Why?
When your API is live in production with 10,000 mobile app users, you can't just delete or rename fields in Version 1, or older mobile app versions will crash! 💥
You create **Version 2** while keeping **Version 1** operational side-by-side.

### 🪜 Setup using `Asp.Versioning.Mvc`
```csharp
// Program.cs
builder.Services.AddApiVersioning(options =>
{
    options.DefaultApiVersion = new ApiVersion(1, 0);
    options.AssumeDefaultVersionWhenUnspecified = true;
    options.ReportApiVersions = true; // Adds 'api-supported-versions' header
});
```

### 3 Ways to Request Versions:
1. **URL Path Versioning (Most Popular):**
   ```csharp
   [ApiVersion("1.0")]
   [Route("api/v{version:apiVersion}/cities")]
   public class CitiesV1Controller : ControllerBase { }
   ```
   Client calls: `GET /api/v1/cities`

2. **Query String Versioning:**
   Client calls: `GET /api/cities?api-version=2.0`

3. **HTTP Header Versioning:**
   Client sends: `X-Api-Version: 2.0`

---

### 🎯 Interview Questions & Answers

1. **What is Content Negotiation in Web API?**
   *Answer:* The process where the server selects the appropriate response format (e.g. JSON or XML) based on the client's HTTP `Accept` header.
2. **What are the common strategies for API versioning?**
   *Answer:* URI Path versioning (`/api/v1/`), Query String versioning (`?api-version=1.0`), and Custom HTTP Header versioning (`X-Version: 1.0`).
