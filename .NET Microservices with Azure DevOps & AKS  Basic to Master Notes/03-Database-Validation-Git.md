# 🗄️ Section 3: PostgreSQL, Dapper, FluentValidation & Git

---

## 📌 3.1 PostgreSQL Database

### 🎬 Why PostgreSQL over SQL Server?

| Feature | SQL Server | PostgreSQL |
|---------|-----------|------------|
| 💰 **Cost** | Proprietary (license fees) | ✅ Open Source (FREE!) |
| 🖥️ **Platform** | Windows-focused | ✅ Cross-platform |
| 📄 **JSON Support** | Basic | ✅ Native JSON/NoSQL |
| 🏢 **Used By** | Enterprise / Microsoft shops | Startups, Cloud-native apps |

### 🎬 Setup Steps

```
1️⃣ Download from postgresql.org → Install
2️⃣ Default Settings:
   • User: postgres
   • Password: admin (your choice)
   • Port: 5432 (default)
   • Tool: pgAdmin4 (GUI manager)

3️⃣ Create Database:
   pgAdmin → Servers → Databases → Right Click → Create
   Database Name: "ecommerce_users"

4️⃣ Connection String (appsettings.json):
```

```json
{
  "ConnectionStrings": {
    "PostgresConnection": "Host=localhost;Port=5432;Database=ecommerce_users;Username=postgres;Password=admin"
  }
}
```

> **⚠️ Important:** In production, NEVER store passwords in appsettings.json! Use User Secrets (dev) or Environment Variables (prod).

---

## 📌 3.2 Dapper ORM

### 🎬 Dapper vs Entity Framework Core

```
ENTITY FRAMEWORK CORE              DAPPER
┌─────────────────────┐            ┌─────────────────────┐
│ 🏗️ Full-featured ORM │            │ ⚡ Lightweight ORM   │
│                      │            │                      │
│ ✅ Auto SQL generation│            │ ❌ Write SQL yourself │
│ ✅ Change tracking    │            │ ❌ No change tracking │
│ ✅ Migrations         │            │ ❌ No migrations      │
│ ✅ Lazy loading       │            │ ❌ No lazy loading    │
│                      │            │                      │
│ ❌ Slower performance │            │ ✅ FASTEST performance│
│ ❌ Heavy / Complex    │            │ ✅ Simple & lightweight│
│ ❌ Less SQL control   │            │ ✅ Full SQL control   │
└─────────────────────┘            └─────────────────────┘
     🐘 Elephant                        🐇 Rabbit
   (Feature-rich)                    (Speed-focused)
```

> 💡 **When to use what?**
> - **EF Core:** When you want rapid development, auto migrations, complex relationships
> - **Dapper:** When you want MAX performance, full SQL control, lightweight apps

### 🎬 How Dapper Works

```
YOUR CODE                    DAPPER                     DATABASE
┌──────────┐    SQL Query    ┌──────────┐   Executes    ┌──────────┐
│ C# Object│───────────────→│  DAPPER   │──────────────→│PostgreSQL│
│          │                 │  Engine   │               │          │
│ user.Name│   Parameters    │           │   Result Set  │  TABLE   │
│ user.Age │───────────────→│  Maps ↔️   │←─────────────│  ROWS    │
└──────────┘                 │ Results to│               └──────────┘
     ▲                       │ C# Objects│
     │                       └──────────┘
     └──── Returns C# objects ────┘
```

### 📦 NuGet Packages Required

```
Infrastructure Project:
  📦 Dapper (v2.1.21)           → ORM operations
  📦 Npgsql (v8.0)              → PostgreSQL driver
  📦 Microsoft.Extensions.Configuration.Abstractions (v8.0)
```

### 📝 DapperDbContext Setup

```csharp
// Infrastructure/DbContext/DapperDbContext.cs
public class DapperDbContext
{
    private readonly IConfiguration _configuration;
    private readonly IDbConnection _dbConnection;

    public DapperDbContext(IConfiguration configuration)
    {
        _configuration = configuration;
        
        // Create PostgreSQL connection
        string? connectionString = _configuration
            .GetConnectionString("PostgresConnection");
        _dbConnection = new NpgsqlConnection(connectionString);
    }

    public IDbConnection DbConnection => _dbConnection;
}
```

---

## 📌 3.3 Dapper ExecuteAsync (INSERT/UPDATE/DELETE)

### 🎬 For Non-Query Operations

```
ExecuteAsync = INSERT, UPDATE, DELETE (modifies data)
QueryAsync   = SELECT (retrieves data)
```

```csharp
public async Task<ApplicationUser?> AddUser(ApplicationUser user)
{
    user.UserID = Guid.NewGuid();
    
    // 1️⃣ Write parameterized SQL query
    string query = @"INSERT INTO public.""users"" 
        (""UserID"", ""Email"", ""PersonName"", ""Gender"", ""Password"")
        VALUES (@UserID, @Email, @PersonName, @Gender, @Password)";
    
    // 2️⃣ Execute with Dapper
    int rowsAffected = await _dbContext.DbConnection
        .ExecuteAsync(query, user);  // 'user' object = parameters!
    
    // 3️⃣ Check result
    if (rowsAffected > 0) return user;
    return null;
}
```

```
HOW PARAMETERS WORK:
SQL:    ... VALUES (@UserID, @Email, @PersonName ...)
                     ↑         ↑        ↑
Object:           user.UserID  user.Email  user.PersonName
                     ↑         ↑        ↑
Dapper auto-maps property names to @parameter names! ✨
```

> **⚠️ PostgreSQL Note:** Table and column names are CASE-SENSITIVE! Always wrap them in double quotes: `"UserID"`, `"users"`.

---

## 📌 3.4 Dapper QueryAsync (SELECT)

### 🎬 For Retrieving Data

```csharp
public async Task<ApplicationUser?> GetUserByEmailAndPassword(
    string? email, string? password)
{
    string query = @"SELECT * FROM public.""users"" 
        WHERE ""Email"" = @Email AND ""Password"" = @Password";
    
    // QueryFirstOrDefaultAsync returns FIRST match or null
    var result = await _dbContext.DbConnection
        .QueryFirstOrDefaultAsync<ApplicationUser>(
            query, 
            new { Email = email, Password = password }
        );
    
    return result;
}
```

### 🎬 Dapper Method Cheat Sheet

| Method | Returns | Use When |
|--------|---------|----------|
| `ExecuteAsync` | `int` (rows affected) | INSERT, UPDATE, DELETE |
| `QueryAsync<T>` | `IEnumerable<T>` | SELECT multiple rows |
| `QueryFirstOrDefaultAsync<T>` | `T?` | SELECT first match or null |
| `QuerySingleAsync<T>` | `T` | SELECT exactly one row |

---

## 📌 3.5 FluentValidation

### 🎬 Why FluentValidation over Data Annotations?

```
DATA ANNOTATIONS (basic):            FLUENT VALIDATION (powerful):
┌─────────────────────────┐          ┌──────────────────────────┐
│ [Required]              │          │ RuleFor(x => x.Email)    │
│ [EmailAddress]          │          │   .NotEmpty()            │
│ [StringLength(100)]     │          │   .EmailAddress()        │
│ public string Email;    │          │   .MaximumLength(100)    │
│                         │          │   .WithMessage("custom")│
│ ❌ Limited rules         │          │ ✅ Complex rules          │
│ ❌ Clutters model class  │          │ ✅ Separate validator class│
│ ❌ Hard to test          │          │ ✅ Easy to unit test      │
└─────────────────────────┘          └──────────────────────────┘
```

### 📝 Creating Validators

```csharp
// Core/Validators/LoginRequestValidator.cs
public class LoginRequestValidator : AbstractValidator<LoginRequest>
{
    public LoginRequestValidator()
    {
        RuleFor(x => x.Email)
            .NotEmpty().WithMessage("Email is required")
            .EmailAddress().WithMessage("Invalid email format");

        RuleFor(x => x.Password)
            .NotEmpty().WithMessage("Password is required");
    }
}

// Core/Validators/RegisterRequestValidator.cs
public class RegisterRequestValidator : AbstractValidator<RegisterRequest>
{
    public RegisterRequestValidator()
    {
        RuleFor(x => x.Email)
            .NotEmpty().EmailAddress();
        
        RuleFor(x => x.Password)
            .NotEmpty()
            .MinimumLength(6).WithMessage("Min 6 characters");
        
        RuleFor(x => x.PersonName)
            .NotEmpty()
            .MaximumLength(50);
        
        RuleFor(x => x.Gender)
            .IsInEnum().WithMessage("Must be Male, Female, or Other");
    }
}
```

### 🎬 Using Validator in Service

```csharp
public async Task<AuthenticationResponse?> Register(RegisterRequest request)
{
    // 1️⃣ Validate first!
    var validator = new RegisterRequestValidator();
    var result = await validator.ValidateAsync(request);
    
    if (!result.IsValid)
    {
        // Collect error messages
        string errors = string.Join(", ", 
            result.Errors.Select(e => e.ErrorMessage));
        throw new ArgumentException(errors);
    }
    
    // 2️⃣ Continue with business logic...
}
```

### 📝 Common FluentValidation Methods

| Method | What It Does | Example |
|--------|-------------|---------|
| `.NotEmpty()` | Must not be null/empty | Required fields |
| `.EmailAddress()` | Valid email format | user@email.com |
| `.MinimumLength(n)` | Min string length | Password ≥ 6 chars |
| `.MaximumLength(n)` | Max string length | Name ≤ 50 chars |
| `.IsInEnum()` | Must be valid enum value | Male/Female/Other |
| `.Matches(regex)` | Match regex pattern | Phone number format |
| `.GreaterThan(n)` | Number > n | Age > 0 |
| `.WithMessage("...")` | Custom error message | User-friendly errors |

---

## 📌 3.6 Git Basics

### 🎬 Git Workflow Animated

```mermaid
flowchart LR
    A["💻 Working<br>Directory"] -->|git add| B["📋 Staging<br>Area"]
    B -->|git commit| C["📦 Local<br>Repository"]
    C -->|git push| D["☁️ Remote<br>(GitHub)"]
    D -->|git pull| A
```

### 📝 Essential Git Commands

```bash
# 1️⃣ Initialize Git repository
git init

# 2️⃣ Add files to staging
git add .                    # Add ALL files
git add filename.cs          # Add specific file

# 3️⃣ Commit changes
git commit -m "Initial commit: Users Microservice"

# 4️⃣ Connect to GitHub
git remote add origin https://github.com/user/repo.git

# 5️⃣ Push to GitHub
git push -u origin main

# 6️⃣ Pull latest changes
git pull origin main
```

### 🎬 Uploading Users Microservice to GitHub

```
1️⃣ Create new repository on GitHub (public or private)
2️⃣ In Visual Studio: Git → Create Git Repository
3️⃣ Or use command line:
   git init
   git add .
   git commit -m "Users Microservice with Clean Architecture"
   git remote add origin <your-github-url>
   git push -u origin main
```

### 📝 Key Takeaways
- [ ] PostgreSQL = free, open-source database (great for microservices)
- [ ] Dapper = lightweight, fast ORM (you write SQL manually)
- [ ] ExecuteAsync for INSERT/UPDATE/DELETE, QueryAsync for SELECT
- [ ] FluentValidation separates validation from model classes
- [ ] Git tracks code changes; GitHub stores remote repositories
- [ ] Always use parameterized queries (prevents SQL injection!)

> 🚀 **Next:** Building the Products Microservice!
