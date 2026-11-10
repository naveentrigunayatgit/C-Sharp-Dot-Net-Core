# 3️⃣0️⃣ Minimal APIs

---

## 30.1 What are Minimal APIs?

### 🧒 Simple Explanation
In standard ASP.NET Core Web API, building an endpoint requires creating a folder, a controller class, inheriting from `ControllerBase`, adding `[ApiController]`, `[Route]`, constructor injection, etc.
That's 30 lines of boilerplate code just to return "Hello World"! 😫

**Minimal APIs** allow you to create high-performance REST endpoints with **just 3 to 4 lines of code** directly in `Program.cs`!
They are faster, have less memory overhead, and are ideal for microservices and cloud-native applications! 🚀

---

## 30.2 Basic Minimal API Syntax

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

var app = builder.Build();

// GET
app.MapGet("/api/products", () =>
{
    return Results.Ok(new[] { "Laptop", "Mouse", "Keyboard" });
});

// GET with route parameter
app.MapGet("/api/products/{id:int}", (int id) =>
{
    if (id <= 0) return Results.BadRequest("Invalid product ID");
    return Results.Ok(new { ProductId = id, Name = "Monitor", Price = 250 });
});

// POST with JSON body binding
app.MapPost("/api/products", (Product product) =>
{
    return Results.Created($"/api/products/{product.Id}", product);
});

app.Run();
```

---

## 30.3 Grouping Routes with `MapGroup`

Avoid repeating `/api/v1/products` on every endpoint by using route groups:

```csharp
var productsGroup = app.MapGroup("/api/products")
                       .RequireAuthorization(); // Applies security to all grouped routes!

productsGroup.MapGet("/", GetAllProducts);
productsGroup.MapGet("/{id:int}", GetProductById);
productsGroup.MapPost("/", CreateProduct);
```

---

## 30.4 Minimal API Endpoint Filters

Just as Controllers have Action Filters, Minimal APIs have **Endpoint Filters**:

```csharp
app.MapGet("/api/secure-data", () => Results.Ok("Secret Data"))
   .AddEndpointFilter(async (EndpointFilterInvocationContext context, EndpointFilterDelegate next) =>
   {
       // BEFORE logic
       Console.WriteLine("Endpoint Filter executing...");

       var result = await next(context);

       // AFTER logic
       return result;
   });
```

---

### 🎯 Interview Questions & Answers

1. **What are Minimal APIs in ASP.NET Core?**
   *Answer:* A streamlined, lightweight approach to building HTTP APIs without the ceremony and overhead of controller classes, introduced in .NET 6.
2. **What is `TypedResults` in Minimal APIs?**
   *Answer:* A type-safe alternative to `Results` that provides compile-time checking of returned types and automatically documents OpenAPI/Swagger response metadata without extra attributes.
3. **Can you apply Dependency Injection in Minimal APIs?**
   *Answer:* Yes, services registered in DI can be added directly as parameters in the endpoint lambda expression (e.g. `(int id, IPersonsService service) => { ... }`).
