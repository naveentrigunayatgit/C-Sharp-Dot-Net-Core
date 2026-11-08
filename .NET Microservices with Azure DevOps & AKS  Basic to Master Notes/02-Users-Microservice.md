# 👤 Section 2: Users Microservice (Practical)

> **🔰 Beginner Tip:** This is where we START CODING! We're building a Users Service that handles registration and login using Clean Architecture.

---

## 📌 2.1 Section Introduction

### 🎯 What We're Building

```
👤 Users Microservice
├── 📍 POST /api/auth/register  → Create new user account
├── 📍 POST /api/auth/login     → Login with email & password
├── 🏗️ Clean Architecture       → Core + Infrastructure + API layers
├── 🗄️ PostgreSQL Database      → Store user data
├── 🔧 Dapper ORM               → Database access (lightweight)
└── 📦 Technologies: AutoMapper, FluentValidation, Git
```

### 🛠️ Tech Stack for This Service

| Technology | Purpose |
|-----------|---------|
| ASP.NET Core | Web API framework |
| C# | Programming language |
| PostgreSQL | Database |
| Dapper | ORM (Object-Relational Mapping) |
| AutoMapper | Object-to-object mapping |
| FluentValidation | Input validation |

---

## 📌 2.2 Clean Architecture

### 🎬 Animated Explanation

```mermaid
graph TD
    subgraph "🧅 Clean Architecture (Onion)"
        API["🖥️ API Layer<br>(Controllers, Middleware)<br>eCommerce.API"]
        INF["⚙️ Infrastructure Layer<br>(Repositories, DbContext)<br>eCommerce.Infrastructure"]
        CORE["💎 Core Layer<br>(Services, Entities, DTOs)<br>eCommerce.Core"]
    end
    
    API --> CORE
    API --> INF
    INF --> CORE
```

```
KEY RULE: Dependencies point INWARD toward Core! ⬇️

┌──────────────────────────────────────────────┐
│  🖥️ API (UI Layer)                           │
│  • Controllers (endpoints)                    │
│  • Middleware (exception handling)            │
│  • Program.cs (startup)                       │
│  ─────────────────────────────────────────── │
│  References: Core ✅ + Infrastructure ✅      │
├──────────────────────────────────────────────┤
│  ⚙️ Infrastructure Layer                     │
│  • Repositories (database operations)        │
│  • DbContext (database connection)           │
│  ─────────────────────────────────────────── │
│  References: Core ✅                          │
├──────────────────────────────────────────────┤
│  💎 Core Layer (CENTER - independent!)       │
│  • Entities (ApplicationUser)                │
│  • DTOs (LoginRequest, RegisterRequest)      │
│  • Service Contracts (IUsersService)         │
│  • Services (UsersService - business logic)  │
│  • Repository Contracts (IUsersRepository)   │
│  ─────────────────────────────────────────── │
│  References: NONE (it's the center!) 🎯      │
└──────────────────────────────────────────────┘
```

### 🎬 Step-by-Step: Creating the Solution

```
1️⃣ Create ASP.NET Core Empty project → eCommerce.API
   ✅ Enable HTTPS
   ✅ Enable Docker (Linux)
   
2️⃣ Add Class Library → eCommerce.Infrastructure
   📦 Contains: Repositories, DbContext
   
3️⃣ Add Class Library → eCommerce.Core
   📦 Contains: Entities, DTOs, Services, Contracts

4️⃣ Set References:
   API        → references Infrastructure ✅ + Core ✅
   Infrastructure → references Core ✅
   Core       → references NOTHING (independent!) 🎯
```

### 💉 Dependency Injection Setup

```csharp
// Infrastructure/DependencyInjection.cs
namespace eCommerce.Infrastructure;
public static class DependencyInjection
{
    public static IServiceCollection AddInfrastructure(
        this IServiceCollection services)
    {
        // Add infrastructure services here
        return services;
    }
}

// Core/DependencyInjection.cs  
namespace eCommerce.Core;
public static class DependencyInjection
{
    public static IServiceCollection AddCore(
        this IServiceCollection services)
    {
        // Add core services here
        return services;
    }
}

// Program.cs
builder.Services.AddInfrastructure();  // Infrastructure services
builder.Services.AddCore();            // Core services
builder.Services.AddControllers();     // Web API controllers
```

> 💡 **Why Extension Methods?** Instead of cramming all service registrations into Program.cs, each layer manages its own services. Clean and organized!

---

## 📌 2.3 Exception Handling Middleware

### 🎬 How Middleware Works

```
REQUEST comes in:
    ⬇️
┌──────────────────────────────┐
│ 🛡️ Exception Handling        │ ← CATCHES all exceptions!
│    Middleware                 │
├──────────────────────────────┤
│ 🔐 Authentication            │
├──────────────────────────────┤
│ 🔑 Authorization             │
├──────────────────────────────┤
│ 🎯 Controller Action         │ ← If exception here...
└──────────────────────────────┘
    ⬇️
RESPONSE goes out

💥 If ANY exception occurs in the pipeline:
   → Middleware catches it
   → Logs the error details
   → Returns JSON error response (500 status code)
```

### 📝 Key Code Pattern

```csharp
// Middlewares/ExceptionHandlingMiddleware.cs
public async Task Invoke(HttpContext context)
{
    try
    {
        await _next(context);  // Call next middleware
    }
    catch (Exception ex)
    {
        // 1️⃣ Log the exception
        _logger.LogError("{Type}: {Message}", 
            ex.GetType().ToString(), ex.Message);
        
        // 2️⃣ Set status code 500
        context.Response.StatusCode = 500;
        
        // 3️⃣ Return error details as JSON
        await context.Response.WriteAsJsonAsync(new {
            Message = ex.Message,
            ExceptionType = ex.GetType().ToString()
        });
    }
}

// Program.cs - Add to pipeline
app.UseExceptionHandlingMiddleware();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.MapControllers();
```

---

## 📌 2.4 Users Models (Entities & DTOs)

### 🎬 Animated Explanation: Entity vs DTO

```
🗄️ ENTITY (maps to database table)     📨 DTO (data transfer between layers)
┌─────────────────────┐                ┌──────────────────────┐
│  ApplicationUser     │                │  RegisterRequest     │
│  ─────────────────  │                │  ─────────────────── │
│  UserID    (Guid)   │                │  Email    (string)   │
│  Email     (string) │                │  Password (string)   │
│  Password  (string) │                │  PersonName (string) │
│  PersonName(string) │                │  Gender   (enum)     │
│  Gender    (string) │                └──────────────────────┘
└─────────────────────┘                ┌──────────────────────┐
        ↕️                              │  LoginRequest        │
   Maps to "users"                     │  ─────────────────── │
   table in DB                         │  Email    (string)   │
                                       │  Password (string)   │
                                       └──────────────────────┘
                                       ┌──────────────────────┐
                                       │ AuthenticationResponse│
                                       │  ─────────────────── │
                                       │  UserID   (Guid)     │
                                       │  Email    (string)   │
                                       │  PersonName (string) │
                                       │  Token    (string)   │
                                       │  Success  (bool)     │
                                       └──────────────────────┘
```

### 📝 Code: Using C# Records for DTOs

```csharp
// Core/DTO/LoginRequest.cs
public record LoginRequest(string? Email, string? Password);

// Core/DTO/RegisterRequest.cs
public record RegisterRequest(string? Email, string? Password, 
    string? PersonName, GenderOptions? Gender);

// Core/DTO/GenderOptions.cs
public enum GenderOptions { Male, Female, Other }

// Core/DTO/AuthenticationResponse.cs
public record AuthenticationResponse(Guid UserID, string? Email,
    string? PersonName, string? Gender, string? Token, bool Success)
{
    // Parameterless constructor needed for AutoMapper
    public AuthenticationResponse() : this(default, default, 
        default, default, default, default) { }
}
```

> 💡 **Records** = Easy way to create POCO classes. Properties are auto-generated from constructor parameters!

---

## 📌 2.5 Users Repository (Data Access Layer)

### 🎬 The Repository Pattern Flow

```
Controller → Service → Repository → Database
                         ↕️
              IUsersRepository (Contract in Core)
              UsersRepository  (Implementation in Infrastructure)
```

```csharp
// Core/RepositoryContracts/IUsersRepository.cs
public interface IUsersRepository
{
    Task<ApplicationUser?> AddUser(ApplicationUser user);
    Task<ApplicationUser?> GetUserByEmailAndPassword(
        string? email, string? password);
}

// Infrastructure/Repositories/UsersRepository.cs
internal class UsersRepository : IUsersRepository
{
    private readonly DapperDbContext _dbContext;
    
    // Initially: dummy implementation (no database yet)
    public async Task<ApplicationUser?> AddUser(ApplicationUser user)
    {
        user.UserID = Guid.NewGuid();  // Generate new ID
        return user;
    }
    
    public async Task<ApplicationUser?> GetUserByEmailAndPassword(
        string? email, string? password)
    {
        return new ApplicationUser { /* dummy data */ };
    }
}
```

> **🔰 Beginner Tip:** We start with dummy data! Real database connection (PostgreSQL + Dapper) comes later.

---

## 📌 2.6 Users Service (Business Logic Layer)

### 🎬 Service vs Repository — What's the Difference?

```
📊 REPOSITORY methods = Database operations
   • AddUser()              → INSERT into database
   • GetUserByEmail()       → SELECT from database

🧠 SERVICE methods = Business use cases  
   • Login()                → Validate → Get user → Generate token → Return response
   • Register()             → Create user → Insert → Generate token → Return response
```

```csharp
// Core/Services/UsersService.cs
internal class UsersService : IUsersService
{
    private readonly IUsersRepository _usersRepository;
    private readonly IMapper _mapper;

    public async Task<AuthenticationResponse?> Login(LoginRequest request)
    {
        // 1️⃣ Call repository to find user
        ApplicationUser? user = await _usersRepository
            .GetUserByEmailAndPassword(request.Email, request.Password);
        
        // 2️⃣ If not found, return null
        if (user == null) return null;
        
        // 3️⃣ Map to response and return
        return _mapper.Map<AuthenticationResponse>(user) 
            with { Success = true, Token = "temp-token" };
    }

    public async Task<AuthenticationResponse?> Register(RegisterRequest request)
    {
        // 1️⃣ Create entity from request
        ApplicationUser user = new() {
            Email = request.Email,
            Password = request.Password,
            PersonName = request.PersonName,
            Gender = request.Gender?.ToString()
        };
        
        // 2️⃣ Insert into database
        ApplicationUser? registeredUser = await _usersRepository.AddUser(user);
        if (registeredUser == null) return null;
        
        // 3️⃣ Map and return
        return _mapper.Map<AuthenticationResponse>(registeredUser)
            with { Success = true, Token = "temp-token" };
    }
}
```

---

## 📌 2.7 Users Controller (API Endpoints)

### 🎬 Request Flow

```
Client (Postman/Angular)
    │
    ▼  POST /api/auth/register
┌──────────────────────────────┐
│  AuthenticationController     │
│  ┌────────────────────────┐  │
│  │ Register()             │──┼──→ UsersService.Register()
│  │ Login()                │──┼──→ UsersService.Login()
│  └────────────────────────┘  │
└──────────────────────────────┘
    │
    ▼  Response: { userID, email, token, success }
```

```csharp
[Route("api/[controller]")]  // → /api/auth
[ApiController]
public class AuthController : ControllerBase
{
    private readonly IUsersService _usersService;

    [HttpPost("register")]  // POST /api/auth/register
    public async Task<IActionResult> Register(RegisterRequest request)
    {
        if (request == null) return BadRequest();
        
        var response = await _usersService.Register(request);
        
        if (response == null || !response.Success)
            return BadRequest(response);
            
        return Ok(response);  // 200 ✅
    }

    [HttpPost("login")]  // POST /api/auth/login
    public async Task<IActionResult> Login(LoginRequest request)
    {
        if (request == null) return BadRequest();
        
        var response = await _usersService.Login(request);
        
        if (response == null || !response.Success)
            return Unauthorized(response);  // 401 ❌
            
        return Ok(response);  // 200 ✅
    }
}
```

---

## 📌 2.8 Testing with Postman

### 🎬 Step-by-Step Testing

```
1️⃣ Run the application (HTTPS profile)
2️⃣ Copy URL: https://localhost:7186

3️⃣ TEST LOGIN:
   Method: POST
   URL: https://localhost:7186/api/auth/login
   Body (JSON):
   {
     "email": "test@example.com",
     "password": "test123"
   }
   → Expected: 200 OK ✅

4️⃣ TEST REGISTER:
   Method: POST
   URL: https://localhost:7186/api/auth/register
   Body (JSON):
   {
     "email": "john@example.com",
     "password": "Pass@123",
     "personName": "John Doe",
     "gender": "Male"
   }
   → Expected: 200 OK ✅
```

> **⚠️ Fix:** Disable SSL verification in Postman Settings → General → SSL certificate verification → OFF

> **⚠️ Fix:** Add `JsonStringEnumConverter` for enum binding:
> ```csharp
> builder.Services.AddControllers()
>     .AddJsonOptions(options => {
>         options.JsonSerializerOptions.Converters.Add(
>             new JsonStringEnumConverter());
>     });
> ```

---

## 📌 2.9 AutoMapper

### 🎬 What Problem Does AutoMapper Solve?

```
WITHOUT AutoMapper (manual mapping 😩):
var response = new AuthenticationResponse(
    user.UserID,
    user.Email,
    user.PersonName,
    user.Gender,
    "token",
    true
);
// Repeat this EVERYWHERE you need to map! 🔁

WITH AutoMapper (one-line magic ✨):
var response = _mapper.Map<AuthenticationResponse>(user)
    with { Success = true, Token = "token" };
// Configuration is centralized! Change once → affects everywhere!
```

### 🎬 How AutoMapper Works

```mermaid
flowchart LR
    A["📋 Profile<br>(Configuration)"] --> B["🗺️ AutoMapper<br>Engine"]
    C["📥 Source Object<br>(ApplicationUser)"] --> B
    B --> D["📤 Destination Object<br>(AuthResponse)"]
```

```
MAPPING PROFILE (configured once):

Source: ApplicationUser          Destination: AuthenticationResponse
┌──────────────┐                ┌──────────────────┐
│ UserID    ───┼───mapFrom────→ │ UserID           │
│ Email     ───┼───mapFrom────→ │ Email            │
│ PersonName───┼───mapFrom────→ │ PersonName       │
│ Gender    ───┼───mapFrom────→ │ Gender           │
│ Password     │                │ Token    ← IGNORE│
│              │                │ Success  ← IGNORE│
└──────────────┘                └──────────────────┘
```

### 📝 Code Setup

```csharp
// 1️⃣ Create Profile (Core/Mappers/ApplicationUserMappingProfile.cs)
public class ApplicationUserMappingProfile : Profile
{
    public ApplicationUserMappingProfile()
    {
        CreateMap<ApplicationUser, AuthenticationResponse>()
            .ForMember(dest => dest.UserID, 
                opt => opt.MapFrom(src => src.UserID))
            .ForMember(dest => dest.Email, 
                opt => opt.MapFrom(src => src.Email))
            .ForMember(dest => dest.PersonName, 
                opt => opt.MapFrom(src => src.PersonName))
            .ForMember(dest => dest.Gender, 
                opt => opt.MapFrom(src => src.Gender))
            .ForMember(dest => dest.Token, opt => opt.Ignore())
            .ForMember(dest => dest.Success, opt => opt.Ignore());
    }
}

// 2️⃣ Register in Program.cs
builder.Services.AddAutoMapper(
    typeof(ApplicationUserMappingProfile).Assembly);

// 3️⃣ Use in Service (inject IMapper)
var response = _mapper.Map<AuthenticationResponse>(user)
    with { Success = true, Token = "my-token" };
```

> **⚠️ AutoMapper + Records Fix:** Records need a parameterless constructor for AutoMapper to work! Add one using constructor chaining.

### 📝 Key Takeaways
- [ ] Clean Architecture: Core (center) → Infrastructure → API (outer)
- [ ] Repository = database operations, Service = business use cases
- [ ] Exception middleware catches ALL unhandled errors globally
- [ ] Use Records for simple DTO classes
- [ ] AutoMapper centralizes object-to-object mapping
- [ ] Test endpoints with Postman (disable SSL verification)

> 🚀 **Next:** PostgreSQL, Dapper, FluentValidation, and Git!
