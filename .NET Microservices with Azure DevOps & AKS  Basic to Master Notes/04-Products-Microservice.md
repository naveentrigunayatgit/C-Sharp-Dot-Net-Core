# 📦 Section 4: Products Microservice

> **🔰 Beginner Tip:** This service uses a DIFFERENT architecture (Layered) and DIFFERENT database (MySQL) from Users service — demonstrating microservice autonomy!

---

## 📌 4.1 Architecture Overview

### 🎬 Products Service vs Users Service — Different by Design!

```
👤 Users Microservice            📦 Products Microservice
┌────────────────────┐           ┌────────────────────┐
│ Clean Architecture │           │ Layered Architecture│
│ PostgreSQL         │           │ MySQL               │
│ Dapper ORM         │           │ Entity Framework    │
│ Web API Controllers│           │ Minimal API         │
│ Port: 7186         │           │ Port: different     │
└────────────────────┘           └────────────────────┘

This is the AUTONOMY principle in action! 🎯
Each service picks its own tech stack.
```

### 🎬 Layered Architecture

```
┌──────────────────────────────────────┐
│  🖥️ API Layer                        │
│  (ProductService.API)                │
│  • Minimal API endpoints             │
│  • Exception handling middleware     │
│  References: BusinessLogicLayer ✅   │
├──────────────────────────────────────┤
│  🧠 Business Logic Layer            │
│  (eCommerce.Products.BLL)           │
│  • Services (ProductsService)       │
│  • Validators, Mappers, DTOs        │
│  References: DataAccessLayer ✅      │
├──────────────────────────────────────┤
│  💾 Data Access Layer                │
│  (eCommerce.Products.DAL)           │
│  • DbContext, Repositories           │
│  • Entity models                     │
│  References: NONE                    │
└──────────────────────────────────────┘
```

---

## 📌 4.2 MySQL Database Setup

### 🎬 Why MySQL for Products Service?

```
Service      Database     Why?
─────────────────────────────────────
Users     → PostgreSQL → Open source, great JSON support
Products  → MySQL      → Most popular, widely used
Orders    → MongoDB    → NoSQL for flexible documents

→ Real world: each service can pick its OWN database! 
```

### 📝 Setup Steps
```
1️⃣ Download MySQL from mysql.com → Install
2️⃣ Set root password
3️⃣ Create database: "ecommerce_products"
4️⃣ Connection String:
```

```json
{
  "ConnectionStrings": {
    "MySQLConnection": "Server=localhost;Port=3306;Database=ecommerce_products;User=root;Password=yourpassword"
  }
}
```

---

## 📌 4.3 Entity Framework Core with MySQL

### 🎬 Products DbContext

```csharp
// DataAccessLayer/ApplicationDbContext.cs
public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options) { }

    public DbSet<Product> Products { get; set; }
}

// DataAccessLayer/Entities/Product.cs
public class Product
{
    public Guid ProductID { get; set; }
    public string? ProductName { get; set; }
    public string? Category { get; set; }
    public double? UnitPrice { get; set; }
    public int? QuantityInStock { get; set; }
}
```

### NuGet Packages for MySQL + EF Core

```
📦 Pomelo.EntityFrameworkCore.MySql     → MySQL provider
📦 Microsoft.EntityFrameworkCore        → EF Core
📦 Microsoft.EntityFrameworkCore.Tools  → Migrations
```

---

## 📌 4.4 Products Repository

### 🎬 CRUD Operations with EF Core

```csharp
// DataAccessLayer/Repositories/ProductsRepository.cs
internal class ProductsRepository : IProductsRepository
{
    private readonly ApplicationDbContext _dbContext;

    public async Task<List<Product>> GetProducts()
    {
        return await _dbContext.Products.ToListAsync();
    }

    public async Task<Product?> GetProductByID(Guid productID)
    {
        return await _dbContext.Products.FirstOrDefaultAsync(
            p => p.ProductID == productID);
    }

    public async Task<Product?> AddProduct(Product product)
    {
        _dbContext.Products.Add(product);
        await _dbContext.SaveChangesAsync();
        return product;
    }

    public async Task<Product?> UpdateProduct(Product product)
    {
        var existing = await _dbContext.Products.FindAsync(product.ProductID);
        if (existing == null) return null;
        
        existing.ProductName = product.ProductName;
        existing.Category = product.Category;
        existing.UnitPrice = product.UnitPrice;
        existing.QuantityInStock = product.QuantityInStock;
        
        await _dbContext.SaveChangesAsync();
        return existing;
    }

    public async Task<bool> DeleteProduct(Guid productID)
    {
        var product = await _dbContext.Products.FindAsync(productID);
        if (product == null) return false;
        
        _dbContext.Products.Remove(product);
        await _dbContext.SaveChangesAsync();
        return true;
    }
}
```

---

## 📌 4.5 Minimal API Endpoints

### 🎬 Web API Controllers vs Minimal API

```
WEB API CONTROLLERS:                   MINIMAL API:
┌────────────────────────────┐        ┌────────────────────────────┐
│ [ApiController]            │        │ app.MapGet("/api/products",│
│ [Route("api/products")]    │        │   async (service) => {     │
│ public class ProductsCtrl  │        │     return await service   │
│ {                          │        │       .GetProducts();      │
│   [HttpGet]                │        │ });                        │
│   public async Task<...>   │        │                            │
│     GetProducts() { }      │        │ Less ceremony! ⚡          │
│ }                          │        │ Great for microservices!   │
│ More structure 🏗️           │        └────────────────────────────┘
└────────────────────────────┘
```

### 📝 Minimal API Endpoints

```csharp
// Program.cs - Minimal API style
var app = builder.Build();

// GET all products
app.MapGet("/api/products", async (IProductsService service) =>
{
    var products = await service.GetProducts();
    return Results.Ok(products);
});

// GET product by ID
app.MapGet("/api/products/{id:guid}", async (Guid id, IProductsService service) =>
{
    var product = await service.GetProductByID(id);
    if (product == null) return Results.NotFound();
    return Results.Ok(product);
});

// POST create product
app.MapPost("/api/products", async (ProductAddRequest request, 
    IProductsService service, IValidator<ProductAddRequest> validator) =>
{
    // Manual validation for Minimal API!
    var result = await validator.ValidateAsync(request);
    if (!result.IsValid)
        return Results.ValidationProblem(result.ToDictionary());
    
    var product = await service.AddProduct(request);
    return Results.Created($"/api/products/{product?.ProductID}", product);
});

// PUT update product
app.MapPut("/api/products/{id:guid}", async (Guid id, 
    ProductUpdateRequest request, IProductsService service) =>
{
    var product = await service.UpdateProduct(request);
    if (product == null) return Results.NotFound();
    return Results.Ok(product);
});

// DELETE product
app.MapDelete("/api/products/{id:guid}", async (Guid id, 
    IProductsService service) =>
{
    var success = await service.DeleteProduct(id);
    if (!success) return Results.NotFound();
    return Results.Ok(success);
});
```

> **⚠️ Important:** FluentValidation auto-validation only works with Web API Controllers! With Minimal API, you must validate MANUALLY.

---

## 📌 4.6 Swagger (API Documentation)

### 🎬 What is Swagger?

```
Swagger = Interactive API documentation 📄

┌──────────────────────────────────────┐
│  Swagger UI (auto-generated!)        │
│  ──────────────────────────────────  │
│  GET    /api/products        [Try!]  │
│  GET    /api/products/{id}   [Try!]  │
│  POST   /api/products        [Try!]  │
│  PUT    /api/products/{id}   [Try!]  │
│  DELETE /api/products/{id}   [Try!]  │
│                                      │
│  → Test endpoints directly in        │
│    the browser! No Postman needed!   │
└──────────────────────────────────────┘
```

```csharp
// Program.cs - Enable Swagger
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// After building app:
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}
```

### 📝 Key Takeaways
- [ ] Products Service uses Layered Architecture (not Clean Architecture)
- [ ] MySQL database with Entity Framework Core (not PostgreSQL + Dapper)
- [ ] Minimal API = less boilerplate, great for microservices
- [ ] FluentValidation needs manual checking in Minimal API
- [ ] Swagger auto-generates interactive API docs
- [ ] Each microservice is AUTONOMOUS — different tech stacks allowed!

> 🚀 **Next:** Docker — containerizing our microservices!
