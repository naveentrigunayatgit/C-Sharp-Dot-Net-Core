# 🛒 Section 7: Orders Microservice

> **🔰 Beginner Tip:** The Orders service uses MongoDB (NoSQL) — a completely different database type from PostgreSQL and MySQL! This shows true microservice autonomy.

---

## 📌 7.1 NoSQL Databases Introduction

### 🎬 SQL vs NoSQL — When to Use What?

```
SQL (Relational)                    NoSQL (Document-based)
┌─────────────────────┐            ┌──────────────────────┐
│ Tables with rows    │            │ Collections with     │
│ & columns           │            │ Documents (JSON)     │
│                     │            │                      │
│ ┌──┬──────┬─────┐  │            │ {                    │
│ │ID│ Name │Price│  │            │   "id": "abc123",    │
│ ├──┼──────┼─────┤  │            │   "name": "Laptop",  │
│ │1 │Laptop│999  │  │            │   "items": [         │
│ │2 │Phone │599  │  │            │     { "qty": 2 }     │
│ └──┴──────┴─────┘  │            │   ]                  │
│                     │            │ }                    │
│ Fixed schema 📏     │            │ Flexible schema 🔄   │
│ ACID transactions   │            │ High scalability     │
│ Complex joins       │            │ Fast reads/writes    │
└─────────────────────┘            └──────────────────────┘
```

| Feature | SQL (PostgreSQL/MySQL) | NoSQL (MongoDB) |
|---------|----------------------|-----------------|
| **Structure** | Tables, rows, columns | Collections, documents (JSON) |
| **Schema** | Fixed (must define upfront) | Flexible (can vary per document) |
| **Relationships** | JOINs between tables | Embedded documents / references |
| **Scalability** | Vertical (bigger server) | Horizontal (more servers) |
| **Best For** | Complex queries, transactions | Flexible data, high throughput |

### 🎬 Why MongoDB for Orders?

```
ORDER DATA is COMPLEX and NESTED:

{
  "orderId": "abc-123",
  "userId": "user-456",
  "orderDate": "2024-01-15",
  "totalBill": 1599.98,
  "orderItems": [              ← Nested array!
    {
      "productId": "prod-789",
      "productName": "Laptop",
      "unitPrice": 999.99,
      "quantity": 1
    },
    {
      "productId": "prod-012",
      "productName": "Mouse",
      "unitPrice": 29.99,
      "quantity": 2
    }
  ]
}

→ MongoDB stores this NATURALLY as a document!
→ No need for complex JOINs across order_items table!
```

---

## 📌 7.2 MongoDB Setup with Docker

```yaml
# docker-compose.yml - Add MongoDB
mongodb:
  image: mongo:7.0
  container_name: mongodb
  ports:
    - "27017:27017"
  environment:
    MONGO_INITDB_ROOT_USERNAME: admin
    MONGO_INITDB_ROOT_PASSWORD: password
  volumes:
    - mongo-data:/data/db
  networks:
    - microservices-network
```

---

## 📌 7.3 Order Entities

### 🎬 Entity Models for MongoDB

```csharp
// DataAccessLayer/Entities/Order.cs
public class Order
{
    [BsonId]  // MongoDB's primary key attribute
    [BsonRepresentation(BsonType.ObjectId)]
    public string? _id { get; set; }
    
    public Guid OrderID { get; set; }
    public Guid UserID { get; set; }
    public DateTime OrderDate { get; set; }
    public double TotalBill { get; set; }
    
    // Embedded documents (nested objects!)
    public List<OrderItem> OrderItems { get; set; } = new();
}

// DataAccessLayer/Entities/OrderItem.cs
public class OrderItem
{
    public Guid ProductID { get; set; }
    public string? ProductName { get; set; }
    public double UnitPrice { get; set; }
    public int Quantity { get; set; }
    public double TotalPrice { get; set; }
}
```

> 💡 In MongoDB, `OrderItems` is an **embedded array** inside the Order document — no separate table needed!

---

## 📌 7.4 Orders Repository (MongoDB)

### 🎬 MongoDB vs SQL Repository Pattern

```
SQL Repository:                 MongoDB Repository:
─────────────────              ─────────────────
DbContext + SQL queries         MongoClient + Collections
_context.Users.Add(user)        _collection.InsertOneAsync(order)
_context.SaveChanges()          (auto-saved!)
```

```csharp
// DataAccessLayer/Repositories/OrdersRepository.cs
internal class OrdersRepository : IOrdersRepository
{
    private readonly IMongoCollection<Order> _orders;

    public OrdersRepository(IConfiguration config)
    {
        var client = new MongoClient(config.GetConnectionString("MongoDB"));
        var database = client.GetDatabase("ecommerce_orders");
        _orders = database.GetCollection<Order>("orders");
    }

    public async Task<Order?> AddOrder(Order order)
    {
        order.OrderID = Guid.NewGuid();
        order.OrderDate = DateTime.UtcNow;
        await _orders.InsertOneAsync(order);  // No SaveChanges needed!
        return order;
    }

    public async Task<List<Order>> GetOrders()
    {
        return await _orders.Find(_ => true).ToListAsync();
    }

    public async Task<Order?> GetOrderByID(Guid orderID)
    {
        return await _orders.Find(o => o.OrderID == orderID)
            .FirstOrDefaultAsync();
    }

    public async Task<List<Order>> GetOrdersByUserID(Guid userID)
    {
        return await _orders.Find(o => o.UserID == userID)
            .ToListAsync();
    }

    public async Task<Order?> UpdateOrder(Order order)
    {
        var filter = Builders<Order>.Filter
            .Eq(o => o.OrderID, order.OrderID);
        await _orders.ReplaceOneAsync(filter, order);
        return order;
    }

    public async Task<bool> DeleteOrder(Guid orderID)
    {
        var result = await _orders.DeleteOneAsync(
            o => o.OrderID == orderID);
        return result.DeletedCount > 0;
    }
}
```

---

## 📌 7.5 Orders DTOs & Service

### 🎬 Request/Response Flow

```
Client Request                    Service Logic                    Database
┌──────────────┐    ┌──────────────────────┐    ┌──────────────┐
│ OrderAddReq  │───→│ OrdersService        │───→│ MongoDB      │
│ {            │    │                      │    │              │
│  userID,     │    │ 1. Validate input    │    │ Insert order │
│  items: [...]│    │ 2. Calculate totals  │    │ document     │
│ }            │    │ 3. Create Order      │    │              │
└──────────────┘    │ 4. Save to DB        │    └──────────────┘
                    │ 5. Return response   │
                    └──────────────────────┘
                              │
                    ┌──────────────────┐
                    │ OrderResponse    │
                    │ {                │
                    │  orderID,        │
                    │  totalBill,      │
                    │  items: [...]    │
                    │ }                │
                    └──────────────────┘
```

---

## 📌 7.6 Minimal API Endpoints for Orders

```csharp
// GET all orders
app.MapGet("/api/orders", async (IOrdersService service) =>
    Results.Ok(await service.GetOrders()));

// GET order by ID
app.MapGet("/api/orders/{id:guid}", async (Guid id, IOrdersService service) =>
{
    var order = await service.GetOrderByID(id);
    return order != null ? Results.Ok(order) : Results.NotFound();
});

// GET orders by user ID
app.MapGet("/api/orders/user/{userId:guid}", 
    async (Guid userId, IOrdersService service) =>
    Results.Ok(await service.GetOrdersByUserID(userId)));

// POST create order
app.MapPost("/api/orders", async (OrderAddRequest request,
    IOrdersService service) =>
{
    var order = await service.AddOrder(request);
    return Results.Created($"/api/orders/{order?.OrderID}", order);
});

// PUT update order
app.MapPut("/api/orders/{id:guid}", async (Guid id,
    OrderUpdateRequest request, IOrdersService service) =>
{
    var order = await service.UpdateOrder(request);
    return order != null ? Results.Ok(order) : Results.NotFound();
});

// DELETE order
app.MapDelete("/api/orders/{id:guid}", async (Guid id,
    IOrdersService service) =>
{
    var success = await service.DeleteOrder(id);
    return success ? Results.Ok(success) : Results.NotFound();
});
```

---

## 📌 7.7 Complete Microservices Overview

### 🎬 Three Services Running Together

```
┌──────────────────────────────────────────────────────┐
│               E-COMMERCE SYSTEM                       │
│                                                      │
│  ┌──────────────┐  ┌──────────────┐  ┌────────────┐ │
│  │ 👤 Users     │  │ 📦 Products  │  │ 🛒 Orders  │ │
│  │ Port: 8081   │  │ Port: 8082   │  │ Port: 8083 │ │
│  │ .NET Core    │  │ .NET Core    │  │ .NET Core  │ │
│  │ Clean Arch   │  │ Layered Arch │  │ Layered    │ │
│  │ Dapper       │  │ EF Core      │  │ MongoDB    │ │
│  │ Web API Ctrl │  │ Minimal API  │  │ Minimal API│ │
│  └──────┬───────┘  └──────┬───────┘  └─────┬──────┘ │
│         │                  │                │        │
│  ┌──────┴───────┐  ┌──────┴───────┐  ┌─────┴──────┐ │
│  │ 🐘PostgreSQL │  │ 🐬 MySQL    │  │ 🍃MongoDB  │ │
│  │ Port: 5432   │  │ Port: 3306   │  │ Port:27017 │ │
│  └──────────────┘  └──────────────┘  └────────────┘ │
└──────────────────────────────────────────────────────┘

→ Each service: own architecture, own database, own technology!
→ This is REAL microservices! 🎯
```

### 📝 Key Takeaways
- [ ] MongoDB stores data as flexible JSON documents (NoSQL)
- [ ] Orders with nested items fit naturally in MongoDB
- [ ] No SaveChanges() needed — MongoDB operations are immediate
- [ ] Each microservice uses its ideal database technology
- [ ] 3 services × 3 databases = true autonomy!

> 🚀 **Next:** Microservice Communication using HttpClient!
