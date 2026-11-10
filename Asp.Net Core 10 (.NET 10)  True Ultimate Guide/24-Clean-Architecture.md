# 2️⃣4️⃣ Clean Architecture (Onion Architecture)

---

## 24.1 What is Clean Architecture?

### 🧒 Simple Explanation
In poorly structured apps, database code, business calculations, and UI HTML tags are all mixed up together.
If you decide to switch from SQL Server to PostgreSQL, or from Razor Views to Angular, you'd have to rewrite the entire project! 😭

**Clean Architecture** organizes your software into concentric circular layers.
**The Golden Rule:** Dependencies point strictly **INWARDS**! 🎯
The core business domain knows **nothing** about databases, web servers, or UI frameworks!

```mermaid
flowchart TD
    subgraph UI ["Layer 4: UI (Controllers, Views, Program.cs)"]
        subgraph Infra ["Layer 3: Infrastructure (EF Core, Repositories, DB, Email API)"]
            subgraph Core ["Layer 1 & 2: Core Domain & Services (Entities, DTOs, Service Contracts)"]
                Domain["Entities & Pure Business Logic (No external packages!)"]
            end
        end
    end
```

---

## 24.2 The 4 Projects/Layers

### 1. `ContactsManager.Core` (The Heart)
- **Zero dependencies** on databases, EF Core, or Web frameworks!
- Contains:
  - **Entities:** `Person`, `Country`
  - **Repository Interfaces:** `IPersonsRepository`, `ICountriesRepository`
  - **Service Contracts:** `IPersonsService`, `ICountriesService`
  - **DTOs:** `PersonAddRequest`, `PersonResponse`
  - **Service Implementations:** Pure business rules and validations.

### 2. `ContactsManager.Infrastructure`
- Depends on: `Core`
- Contains:
  - `ApplicationDbContext` (EF Core)
  - Migrations
  - Repository Implementations (`PersonsRepository : IPersonsRepository`)
  - External API clients (Stripe, Twilio, SendGrid)

### 3. `ContactsManager.UI` (Web App)
- Depends on: `Core` and `Infrastructure`
- Contains:
  - `Program.cs` (DI wiring)
  - Controllers (`PersonsController`)
  - Views (`.cshtml`), Layouts, CSS, JS

### 4. `ContactsManager.Tests`
- Unit tests for Services (mocking repositories).
- Integration tests using `WebApplicationFactory`.

---

### 🎯 Interview Questions & Answers

1. **What is the primary rule of Clean Architecture?**
   *Answer:* The Dependency Inversion / Dependency Rule: source code dependencies must point inward toward the core business domain. The Core layer must not depend on UI or Infrastructure.
2. **Why shouldn't the Core project reference Entity Framework Core?**
   *Answer:* To ensure business logic remains pure, decoupled, and easily testable without being tied to a specific data-access technology or ORM.
