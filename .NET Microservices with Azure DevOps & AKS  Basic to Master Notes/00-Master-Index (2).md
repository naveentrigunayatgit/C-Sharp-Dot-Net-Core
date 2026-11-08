# 🎓 .NET 8 Microservices Master Study Guide & Index

Welcome to your complete, beginner-friendly visual study guide for the **ASP.NET Core 8 Microservices Architecture** course! Every section of the 75,725-line transcript has been distilled into structured notes with **ASCII animations, Mermaid architecture diagrams, code walkthroughs, beginner tips, common pitfalls, and checklists**.

---

## 🌐 The "Big Picture" End-to-End System Architecture

```mermaid
flowchart TB
    subgraph ClientLayer["🖥️ Client & Identity Layer"]
        Browser["🌐 Angular 18 SPA\n(MSAL / JWT Auth)"]
        B2C["🔐 Microsoft Entra ID B2C\n(Sign-Up / Sign-In User Flow\n+ Microsoft Graph API)"]
    end

    subgraph EdgeLayer["🛡️ Cloud API Gateway Layer"]
        APIM["🚪 Azure API Management (APIM)\n(<validate-jwt>, Rate-Limit, CORS)"]
        Ocelot["🔀 Ocelot API Gateway Pod\n(Routing, Polly QoS, Caching)"]
    end

    subgraph AKS["☸️ Azure Kubernetes Service (AKS Cluster)"]
        UsersMS["👤 Users Microservice\n(.NET 8 Web API + Dapper)"]
        ProductsMS["📦 Products Microservice\n(.NET 8 Minimal API + EF Core)"]
        OrdersMS["🛒 Orders Microservice\n(.NET 8 Web API + Polly + HttpClient)"]
        Redis["⚡ Redis Cache Pod\n(IDistributedCache)"]
        RabbitMQ["🐇 RabbitMQ Pod\n(Direct / Topic / Headers Exchanges)"]
    end

    subgraph DataAndMessaging["🗄️ Polyglot Databases & Cloud Messaging"]
        Postgres[("🐘 PostgreSQL\n(Users DB)")]
        MySQL[("🐬 MySQL\n(Products DB)")]
        Mongo[("🍃 MongoDB\n(Orders NoSQL DB)")]
        ASB["🚌 Azure Service Bus\n(Topics, Subscriptions, DLQ, SQL Filters)"]
        KV["🔑 Azure Key Vault\n(Secrets & Connection Strings)"]
    end

    subgraph CICD["🚀 Azure DevOps CI/CD"]
        Pipelines["⚙️ Multi-Stage YAML Pipelines\n(Build → xUnit Test → Dev → Staging → Prod)"]
        ACR["📦 Azure Container Registry (ACR)"]
    end

    Browser <-->|"1. OAuth2 / OIDC PKCE"| B2C
    Browser -->|"2. HTTPS + Bearer JWT"| APIM
    APIM -->|"3. Forward Validated Request"| Ocelot
    Ocelot --> UsersMS & ProductsMS & OrdersMS

    OrdersMS -->|"Sync HTTP + Polly\n(Retry, CircuitBreaker, Fallback, Timeout, Bulkhead)"| Ocelot
    OrdersMS <-->|"Cache-Aside Read/Write"| Redis
    UsersMS <-->|"GraphServiceClient"| B2C

    UsersMS --> Postgres
    ProductsMS --> MySQL
    OrdersMS --> Mongo

    ProductsMS -->|"Publish product.update / delete"| RabbitMQ & ASB
    RabbitMQ & ASB -->|"Consume & Invalidate Redis Cache"| OrdersMS
    OrdersMS -->|"Publish orders.placed"| ASB
    ASB -->|"Consume & Reduce Stock"| ProductsMS

    Pipelines -->|"Docker Push"| ACR
    Pipelines -->|"kubectl rollout + KeyVault Secrets"| AKS
    KV -.->|"Inject Secrets"| Pipelines
```

---

## 📚 Complete Section-by-Section Study Guides

| # | Study Guide File | Core Topics Covered | Transcript Lines |
| :-: | :--- | :--- | :---: |
| **01** | [01-Introduction-to-Microservices.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/01-Introduction-to-Microservices.md) | Monolithic vs Microservices, 5 Design Principles (SRP, DDD, Database-per-Service), Decomposition, Best Practices | `1 – 670` |
| **02** | [02-Users-Microservice.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/02-Users-Microservice.md) | Clean Architecture (Core, Infrastructure, API), Exception Middleware, DTOs vs Entities, AutoMapper, DI | `711 – 3555` |
| **03** | [03-Database-Validation-Git.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/03-Database-Validation-Git.md) | PostgreSQL, Dapper (`ExecuteAsync`, `QueryFirstOrDefaultAsync`), FluentValidation, Git & GitHub Workflow | `3555 – 6510` |
| **04** | [04-Products-Microservice.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/04-Products-Microservice.md) | Layered Architecture (DAL, BLL, API), MySQL, EF Core `DbContext`, Minimal APIs (`MapGet`/`MapPost`), Swagger, CORS, Angular UI | `6510 – 12558` |
| **05** | [05-Docker.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/05-Docker.md) | VMs vs Containers, Docker Architecture, Multi-stage `Dockerfile`, Images vs Containers, Volumes, Bridge Networks, Docker Hub | `12558 – 17395` |
| **06** | [06-Docker-Compose.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/06-Docker-Compose.md) | Multi-container Orchestration, `docker-compose.yml`, Environment Variables, Database Init Volumes (`docker-entrypoint-initdb.d`) | `17395 – 19727` |
| **07** | [07-Orders-Microservice.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/07-Orders-Microservice.md) | NoSQL & MongoDB Document Model, `IMongoCollection<Order>`, Embedded `OrderItem` Documents, xUnit + Moq Unit Testing | `19727 – 24680` |
| **08** | [08-Synchronous-Communication-HttpClient.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/08-Synchronous-Communication-HttpClient.md) | Sync vs Async Communication, Typed `HttpClient` (`UsersMicroserviceClient`, `ProductsMicroserviceClient`), Data Aggregation, Visual Studio Docker Compose Debugging | `24680 – 30345` |
| **09** | [09-Fault-Tolerance-Polly.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/09-Fault-Tolerance-Polly.md) |Cascading Failures, Polly Policies: Retry (`WaitAndRetryAsync` + Exponential Backoff), Circuit Breaker, Fallback, Timeout, Bulkhead Isolation, `Policy.WrapAsync` | `30346 – 34258` |
| **10** | [10-Caching-Redis.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/10-Caching-Redis.md) | In-Memory vs Distributed Caching, Redis Container, `IDistributedCache`, Cache-Aside Pattern, Absolute & Sliding Expiration, `503` Fallback Fix | `34259 – 36347` |
| **11** | [11-API-Gateway-Ocelot.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/11-API-Gateway-Ocelot.md) | API Gateway Pattern, Upstream vs Downstream Routes, `ocelot.json`, Gateway QoS, Rate Limiting (`429`), Response Caching | `36348 – 38554` |
| **12** | [12-Async-Communication-RabbitMQ.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/12-Async-Communication-RabbitMQ.md) | Event-Driven Architecture, RabbitMQ Exchanges (Direct, Fanout, Topic, Headers), `IRabbitMQPublisher`, `EventingBasicConsumer`, `IHostedService`, Eventual Consistency in Redis | `38555 – 43148` |
| **13** | [13-Cloud-Azure-AKS-Kubernetes.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/13-Cloud-Azure-AKS-Kubernetes.md) | IaaS/PaaS/SaaS, Azure Container Registry (ACR), Kubernetes Control Plane & Nodes, Pods, Deployments, `ClusterIP` vs `LoadBalancer` Services, Zero-Downtime Rollouts, K8s Secrets | `43149 – 51023` |
| **14** | [14-Azure-DevOps-CICD-Pipelines.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/14-Azure-DevOps-CICD-Pipelines.md) | Azure Boards, Repos & Branch Policies, Multi-Stage YAML Pipelines (Build, Test, Dev, Staging, Prod), Service Connections, Variable Groups, Approvals, Azure Key Vault | `51024 – 60304` |
| **15** | [15-APIM-and-EntraID-B2C-Auth.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/15-APIM-and-EntraID-B2C-Auth.md) | Azure API Management (APIM), OpenAPI Import, XML Inbound Policies, Microsoft Entra ID B2C Tenant, User Flows, `<validate-jwt>`, Angular MSAL, Microsoft Graph API | `60305 – 66374` |
| **16** | [16-Azure-Service-Bus-and-CSharp-Essentials.md](file:///C:/Users/user/.gemini/antigravity/brain/adec87cc-95d2-457f-960c-263da94c3142/16-Azure-Service-Bus-and-CSharp-Essentials.md) | Azure Service Bus (Topics, Subscriptions, `ServiceBusSender`, `ServiceBusProcessor`, Dead Letter Queues, SQL Filters, Transactions), RabbitMQ Startup Fix & v7 Upgrade, Self-Hosted Agents, C# Essentials | `66375 – 75725` |

---

## 🛠️ Microservices Technology Stack Matrix

| Microservice | Architecture Style | API Style | Database | ORM / Driver | Async Messaging |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **👤 Users Microservice** | Clean Architecture (`Core`, `Infrastructure`, `API`) | Controllers (`[ApiController]`) | PostgreSQL + Entra ID B2C | **Dapper** (`Npgsql`) + **MS Graph SDK** | — |
| **📦 Products Microservice** | Layered Architecture (`DAL`, `BLL`, `API`) | Minimal APIs (`app.MapGet/Post/Put/Delete`) | MySQL | **Entity Framework Core** (`MySql.EntityFrameworkCore`) | **Publisher** (`products.updates`, `products.deletions`) & **Subscriber** (`orders.placed`) |
| **🛒 Orders Microservice** | Layered Architecture (`DAL`, `BLL`, `API`) | Controllers (`[ApiController]`) | MongoDB + **Redis Cache** | **`MongoDB.Driver`** + **`StackExchange.Redis`** | **Subscriber** (`products.updates`, `products.deletions`) & **Publisher** (`orders.placed`) |
| **🔀 API Gateway** | Edge Proxy | Ocelot Middleware + Azure APIM | — | — | — |
