# 🔗 Section 8: Synchronous Microservice Communication using HttpClient

> **🔰 Beginner Tip:** Imagine the Orders Service is a waiter at a restaurant 🍽️. When a customer places an order with a `UserID` and `ProductID`, the waiter walks directly over to the Reception (Users Service) and Kitchen (Products Service), asks for details, **waits** for the answer, and writes the receipt! That's **Synchronous Communication**.

---

## 📌 8.1 Microservice Communication Patterns (Theory)

### 🎬 Animated Explanation: Why Do Microservices Talk?

```
🛒 Orders Service ONLY owns the Orders Database!
   • It has UserID ("abc-123")    → ❌ Doesn't know User's Name or Email!
   • It has ProductID ("xyz-789") → ❌ Doesn't know Product Name or Price!

How does Orders Service validate IDs and get full details?
   👉 It talks to Users Service & Products Service!
```

```mermaid
flowchart LR
    Client["🖥️ Client / Angular UI"] -->|1. Place Order| Orders["🛒 Orders Service"]
    Orders -->|2. HTTP GET /api/users/{id}| Users["👤 Users Service"]
    Users -->|3. UserDTO Response| Orders
    Orders -->|4. HTTP GET /api/products/{id}| Products["📦 Products Service"]
    Products -->|5. ProductDTO Response| Orders
    Orders -->|6. Complete OrderResponse| Client
```

### 🔄 Synchronous vs Asynchronous Communication

| Feature | 📞 Synchronous (Brokerless) | 📬 Asynchronous (Brokered) |
|---------|----------------------------|----------------------------|
| **Analogy** | Phone Call (wait on the line) | Text Message / Email (fire & forget) |
| **How it works** | Client service calls Server service directly & waits | Producer sends message to a Queue; Consumer reads it later |
| **Mediator?** | ❌ None (Direct HTTP / gRPC) | ✅ Message Broker (RabbitMQ, Kafka, Azure Service Bus) |
| **Response expected?** | ✅ Yes, immediately | ❌ No (Fire and Forget) |
| **Best For** | Fetching data needed right now (e.g., validating `UserID`) | Notifications, background updates (e.g., sending invoice email) |

> **⚠️ Common Mistake:** Using `async`/`await` in C# with `HttpClient` is STILL **Synchronous Microservice Communication**! Why? Because the Orders Service cannot finish its work until the HTTP response comes back from the Users Service.

---

## 📌 8.2 Exposing Endpoints in Target Services

### 🎬 Step 1: Create `GetUserByUserID` in Users Microservice

Before Orders Service can ask for user info, Users Service needs an endpoint!

```
Request:  GET /api/users/{userID}
Response: 200 OK → UserDTO (UserID, Email, PersonName, Gender)
          404 Not Found (if user doesn't exist)
```

```csharp
// 1️⃣ Users Microservice: Core/DTO/UserDTO.cs
public record UserDTO(Guid UserID, string? Email, string? PersonName, string? Gender);

// 2️⃣ Users Microservice: Infrastructure/Repositories/UsersRepository.cs
public async Task<ApplicationUser?> GetUserByUserID(Guid? userID)
{
    var query = "SELECT * FROM public.\"Users\" WHERE \"UserID\" = @UserID";
    return await _dbContext.DbConnection
        .QueryFirstOrDefaultAsync<ApplicationUser>(query, new { UserID = userID });
}

// 3️⃣ Users Microservice: API/Controllers/UsersController.cs
[Route("api/[controller]")]
[ApiController]
public class UsersController : ControllerBase
{
    private readonly IUsersService _usersService;

    [HttpGet("{userID:guid}")] // GET /api/users/{userID}
    public async Task<IActionResult> GetUserByUserID(Guid userID)
    {
        if (userID == Guid.Empty) return BadRequest("Invalid User ID");
        
        UserDTO? user = await _usersService.GetUserByUserID(userID);
        if (user == null) return NotFound();
        
        return Ok(user);
    }
}
```

### 🎬 Step 2: Create `GetProductByProductID` in Products Microservice

```
Request:  GET /api/products/search/product-id/{productID}
Response: 200 OK → ProductResponse (ProductID, ProductName, Category, UnitPrice, QuantityInStock)
```

---

## 📌 8.3 Custom Typed `HttpClient` Service in Orders Microservice

### 🎬 How Typed `HttpClient` Works

```
┌────────────────────────────────────────────────────────────────┐
│                     🛒 ORDERS MICROSERVICE                      │
│                                                                │
│  ┌───────────────┐       ┌─────────────────────────┐           │
│  │ OrdersService │──────►│ UsersMicroserviceClient │           │
│  │ (BLL)         │       │ (Typed HttpClient)      │           │
│  └───────────────┘       └────────────┬────────────┘           │
└───────────────────────────────────────┼────────────────────────┘
                                        │ HTTP GET
                                        ▼
                           ┌─────────────────────────┐
                           │ 👤 USERS MICROSERVICE   │
                           │ http://users-service:8080│
                           └─────────────────────────┘
```

### 📝 Implementing `UsersMicroserviceClient`

```csharp
// Orders Microservice: BusinessLogicLayer/HttpClients/UsersMicroserviceClient.cs
public class UsersMicroserviceClient
{
    private readonly HttpClient _httpClient;

    public UsersMicroserviceClient(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }

    public async Task<UserDTO?> GetUserByUserID(Guid userID)
    {
        // 1️⃣ Send GET request to Users Microservice
        HttpResponseMessage response = await _httpClient
            .GetAsync($"/api/users/{userID}");

        // 2️⃣ Handle status codes
        if (!response.IsSuccessStatusCode)
        {
            if (response.StatusCode == System.Net.HttpStatusCode.NotFound)
                return null;
            else if (response.StatusCode == System.Net.HttpStatusCode.BadRequest)
                throw new HttpRequestException("Bad Request", null, System.Net.HttpStatusCode.BadRequest);
            else
                throw new HttpRequestException($"Http request failed with status code {response.StatusCode}");
        }

        // 3️⃣ Deserialize JSON response into UserDTO
        return await response.Content.ReadFromJsonAsync<UserDTO>();
    }
}
```

### 📝 Registering `HttpClient` in `Program.cs`

```csharp
// Orders Microservice: Program.cs
builder.Services.AddHttpClient<UsersMicroserviceClient>(client =>
{
    // Base address read from environment variables / appsettings.json
    client.BaseAddress = new Uri($"http://{builder.Configuration["UsersMicroserviceName"]}:{builder.Configuration["UsersMicroservicePort"]}");
});

builder.Services.AddHttpClient<ProductsMicroserviceClient>(client =>
{
    client.BaseAddress = new Uri($"http://{builder.Configuration["ProductsMicroserviceName"]}:{builder.Configuration["ProductsMicroservicePort"]}");
});
```

---

## 📌 8.4 Validating & Enriching Orders Data

### 🎬 Animated Flow: Creating & Fetching an Order

```
SCENARIO 1: Validating Order Creation (POST /api/orders)
────────────────────────────────────────────────────────
1. Client sends OrderAddRequest (UserID + List of ProductIDs)
2. OrdersService calls UsersMicroserviceClient.GetUserByUserID(userID)
   └── ❌ Null? Throw ArgumentException("Invalid User ID")!
3. Loop through each OrderItem:
   └── Call ProductsMicroserviceClient.GetProductByProductID(item.ProductID)
   └── ❌ Null? Throw ArgumentException("Invalid Product ID")!
4. ✅ Both valid! Save Order to MongoDB.

SCENARIO 2: Enriching Order Details (GET /api/orders)
────────────────────────────────────────────────────────
1. Fetch Orders from MongoDB (only has IDs, no names!)
2. For each Order:
   ├── Call Products Service → Fill ProductName & Category
   └── Call Users Service    → Fill UserPersonName & Email
3. Return rich OrderResponse to Client! 🎉
```

---

## 📌 8.5 Docker Compose in Visual Studio & Multi-Service Debugging

### 🎬 Debugging Multiple Containers Together

```
Visual Studio Docker Compose Orchestration (.dcproj):
┌─────────────────────────────────────────────────────────┐
│  🟢 Hit F5 in Visual Studio                             │
│     ├── 🐳 Starts users-microservice container          │
│     ├── 🐳 Starts products-microservice container       │
│     ├── 🐳 Starts orders-microservice container         │
│     ├── 🐘 Starts postgres-db container                 │
│     ├── 🐬 Starts mysql-db container                    │
│     └── 🍃 Starts mongodb container                     │
│                                                         │
│  🔍 Set Breakpoints across services and step through!   │
└─────────────────────────────────────────────────────────┘
```

### 📝 Key Takeaways
- [ ] **Synchronous communication** = direct HTTP/gRPC calls where caller waits for a response
- [ ] **Asynchronous communication** = message broker (RabbitMQ/Service Bus) where caller doesn't wait
- [ ] Use **Typed `HttpClient`** (`AddHttpClient<T>`) to encapsulate inter-service HTTP calls cleanly
- [ ] Orders Microservice validates `UserID` and `ProductID` by calling Users and Products services
- [ ] Orders Microservice enriches `OrderResponse` with `UserPersonName`, `Email`, `ProductName`, and `Category`
- [ ] Use environment variables in `docker-compose.yml` to configure service hostnames and ports dynamically

> 🚀 **Next:** What happens when the Users or Products service is DOWN? Let's make our microservices resilient with **Fault Tolerance & Polly**!
