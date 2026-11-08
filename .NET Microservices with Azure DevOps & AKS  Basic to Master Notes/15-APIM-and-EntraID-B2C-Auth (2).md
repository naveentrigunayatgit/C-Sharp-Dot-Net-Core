# 🔐 Section 15: Azure API Management (APIM) & Microsoft Entra ID B2C

> **🔰 Beginner Tip:** Earlier we built our own API Gateway container using Ocelot and wrote our own Users database table for login. In enterprise cloud apps, you can offload both to Azure!
> - **Azure API Management (APIM)** = Managed Cloud API Gateway 🚪☁️
> - **Microsoft Entra ID B2C** = Managed Customer Login, Signup, OTP & JWT Token service 🪪☁️

---

## 📌 15.1 Azure API Management (APIM)

### 🎬 Ocelot vs Azure API Management (APIM)

| Feature | 🐱 Ocelot | ☁️ Azure API Management (APIM) |
|---------|----------|-------------------------------|
| **Hosting** | Self-hosted Docker container in AKS | Fully managed Azure PaaS service |
| **Configuration** | `ocelot.json` file | Azure Portal UI / OpenAPI (Swagger) Import |
| **Policies** | Basic C# / JSON (Rate limit, QoS, Cache) | Rich XML Policies (CORS, JWT validation, IP filter, Rate limit, Caching, Transformations) |
| **Developer Portal** | ❌ None | ✅ Auto-generated portal for external API consumers |

### 🎬 How APIM Routes & Policies Work

```mermaid
flowchart LR
    Client["🖥️ Angular / Postman"] -->|HTTPS Request| In["📥 Inbound Policies<br>• CORS<br>• Validate B2C JWT<br>• Rate Limit<br>• Cache Lookup"]
    In -->|Forward to Backend| AKS["☸️ AKS Cluster<br>(Products / Orders / Users)"]
    AKS -->|Response| Out["📤 Outbound Policies<br>• Cache Store<br>• Strip Headers"]
    Out --> Client
```

### 📝 Importing APIs into APIM Using OpenAPI (Swagger)
1. Enable Swagger JSON in your microservices (`/swagger/v1/swagger.json`).
2. In **Azure Portal → API Management → APIs → + Add API → OpenAPI**:
   - Paste the Swagger URL or upload `swagger.json`.
   - APIM automatically imports all endpoints (`GET`, `POST`, `PUT`, `DELETE`), parameters, and schemas!
3. You can also export **OpenAPI specs** directly from APIM into **Postman Collections** with 1 click!

### 📝 Example APIM Inbound Policy XML (`All APIs`)

```xml
<policies>
    <inbound>
        <!-- 1️⃣ Enable CORS for Angular Frontend -->
        <cors allow-credentials="true">
            <allowed-origins>
                <origin>http://localhost:4200</origin>
            </allowed-origins>
            <allowed-methods preflight-result-max-age="300">
                <method>*</method>
            </allowed-methods>
            <allowed-headers>
                <header>*</header>
            </allowed-headers>
        </cors>

        <!-- 2️⃣ Validate Microsoft Entra ID B2C JWT Token at the Gateway! -->
        <validate-jwt header-name="Authorization" failed-validation-httpcode="401" failed-validation-error-message="Unauthorized. Access token is missing or invalid.">
            <openid-config url="https://<TENANT_NAME>.b2clogin.com/<TENANT_NAME>.onmicrosoft.com/B2C_1_susi/v2.0/.well-known/openid-configuration" />
            <audiences>
                <audience><FRONTEND_CLIENT_ID></audience>
            </audiences>
            <issuers>
                <issuer>https://<TENANT_NAME>.b2clogin.com/<TENANT_ID>/v2.0/</issuer>
            </issuers>
        </validate-jwt>

        <!-- 3️⃣ Rate Limiting (e.g., 100 calls per 60 seconds) -->
        <rate-limit calls="100" renewal-period="60" />
    </inbound>
    <backend>
        <forward-request />
    </backend>
    <outbound />
    <on-error />
</policies>
```

---

## 📌 15.2 Microsoft Entra ID B2C (Business-to-Consumer) Authentication

### 🎬 What is Entra ID B2C?
Instead of building and securing your own login pages, password hashing, email OTP verification, and JWT token generation, **Microsoft Entra ID B2C** (formerly Azure AD B2C) handles the entire identity lifecycle!

```mermaid
sequenceDiagram
    participant User as 👤 Customer Browser (Angular + MSAL)
    participant B2C as 🪪 Microsoft Entra ID B2C
    participant APIM as 🚪 Azure API Management
    participant MS as ☸️ Microservices (AKS)

    User->>B2C: 1. Redirects to B2C Sign-Up / Sign-In User Flow (B2C_1_susi)
    B2C-->>User: 2. User logs in (or verifies Email OTP)
    B2C-->>User: 3. Returns JWT ID Token & Access Token (contains 'sub' / 'oid' UserID)
    User->>APIM: 4. Calls /gateway/orders with Header "Authorization: Bearer <JWT>"
    APIM->>APIM: 5. <validate-jwt> verifies signature & expiration via OpenID Config
    APIM->>MS: 6. Forwards authorized request to Orders Microservice!
```

### 🛠️ Step-by-Step B2C Setup
1. **Create B2C Tenant:** In Azure Portal, create an **Azure AD B2C Tenant** and link it to your subscription.
2. **Register Frontend App:**
   - **Platform:** Single-Page Application (SPA)
   - **Redirect URI:** `http://localhost:4200`
   - **Permissions:** `openid`, `offline_access`
3. **Create User Flow (`B2C_1_susi`):**
   - Select **Sign up and sign in (Recommended)**.
   - Choose attributes to collect (Email, Given Name, Surname) and token claims to return (`sub` / Object ID, Given Name, Email Addresses).
4. **Configure MSAL in Angular:**
   - `@azure/msal-angular` and `@azure/msal-browser` automatically redirect unauthenticated users to `b2clogin.com`, store the JWT token, and attach `Authorization: Bearer <token>` to every API Gateway call via an HTTP Interceptor!
   - Role-based Admin UI: Check the user's `sub` (Object ID) claim against `adminUserId` to toggle Admin vs Customer views.

---

## 📌 15.3 Reading User Details via Microsoft Graph API in Users Microservice

### 🎬 Why Microsoft Graph API?
Once users sign up in **Entra ID B2C**, their accounts live in Microsoft's cloud directory — **not** in our local PostgreSQL database! So when Orders Service calls Users Service (`GET /api/users/{userID}`), how does Users Service fetch the user's name and email?
👉 By querying **Microsoft Graph API** using the **`Microsoft.Graph`** NuGet package!

```
🛒 Orders Service ──► GET /api/users/{userID} ──► 👤 Users Microservice
                                                        │
                                                        ▼ (ClientSecretCredential)
                                                  ☁️ Microsoft Graph API
                                                  (Reads User from Entra ID B2C!)
```

### 📝 Implementing Graph API in `UsersRepository.cs`

1. **Register Backend App in B2C Tenant:**
   - Create a **Client Secret** (`clientSecret`).
   - Grant **Microsoft Graph → Application Permissions → `User.Read.All`** + Click **Grant Admin Consent**!
2. **Install NuGet Packages in Users Infrastructure:**
   - `Microsoft.Graph`
   - `Azure.Identity`

```csharp
public class UsersRepository : IUsersRepository
{
    private readonly GraphServiceClient _graphClient;

    public UsersRepository(IConfiguration config)
    {
        // 1️⃣ Authenticate Backend Service with Entra ID using ClientSecretCredential
        var clientSecretCredential = new ClientSecretCredential(
            tenantId: config["AzureAdB2C:TenantId"],
            clientId: config["AzureAdB2C:ClientId"],
            clientSecret: config["AzureAdB2C:ClientSecret"]
        );

        // 2️⃣ Create Microsoft Graph Client
        _graphClient = new GraphServiceClient(
            clientSecretCredential, 
            new[] { "https://graph.microsoft.com/.default" });
    }

    public async Task<ApplicationUser?> GetUserByUserID(Guid? userID)
    {
        if (userID == null) return null;

        // 3️⃣ Fetch user profile directly from Microsoft Entra ID B2C!
        User? b2cUser = await _graphClient.Users[userID.ToString()].GetAsync();
        if (b2cUser == null) return null;

        return new ApplicationUser
        {
            UserID = Guid.Parse(b2cUser.Id!),
            PersonName = b2cUser.GivenName ?? b2cUser.DisplayName,
            Email = b2cUser.Identities?.FirstOrDefault()?.IssuerAssignedId ?? b2cUser.Mail
        };
    }
}
```

### 📝 Key Takeaways
- [ ] **Azure API Management (APIM)** is a full-featured cloud API Gateway that imports OpenAPI/Swagger specs automatically
- [ ] APIM **Inbound Policies** handle CORS, Rate Limiting, Caching, and `<validate-jwt>` before traffic even touches your AKS cluster
- [ ] **Microsoft Entra ID B2C** provides hosted Sign-Up/Sign-In user flows (`B2C_1_susi`), Email OTP verification, and OAuth2/OIDC JWT tokens
- [ ] **MSAL (`@azure/msal-angular`)** automates token acquisition and attaches `Authorization: Bearer <token>` headers in the frontend
- [ ] Use **`Microsoft.Graph`** + **`ClientSecretCredential`** (`User.Read.All` permission) in the backend to query B2C user profiles by Object ID (`Guid`)

> 🚀 **Next:** Cloud-native async messaging with **Azure Service Bus** & **C# Essentials**!
