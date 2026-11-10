# 2️⃣9️⃣ JWT & Web API Authentication

---

## 29.1 Why JWT? (Stateless API Authentication)

### 🧒 Cookies vs Tokens
- **Cookie Authentication (MVC):** Great for browsers. The browser stores a session cookie and sends it automatically. But cookies don't work smoothly with mobile apps, external microservices, or cross-domain SPAs!
- **JWT (JSON Web Token):** A self-contained, digitally signed string issued by the API upon login. The client saves it (e.g. in LocalStorage) and includes it in the HTTP header of every request:
  `Authorization: Bearer <token>`
- **Stateless:** The server doesn't need to keep an in-memory session! The token itself contains the user ID, email, roles, and signature!

---

## 29.2 Anatomy of a JWT Token

A JWT consists of 3 parts separated by dots (`.`):
`Header.Payload.Signature`

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTYiLCJuYW1lIjoiSm9obiBEb2UiLCJleHAiOjE3MDAwMDAwMDB9.4z7k...
```

| Part | Contents | Purpose |
|------|----------|---------|
| **1. Header** (Red) | `{"alg": "HS256", "typ": "JWT"}` | Specifies algorithm and token type. |
| **2. Payload** (Purple) | Claims: User ID, Email, Role, Expiration (`exp`) | The actual user identity data. |
| **3. Signature** (Blue) | Hash of (Header + Payload + Secret Key) | Ensures token was NOT tampered with! |

```mermaid
flowchart TD
    Client["📱 Client / Mobile / React"] -->|"1. POST /api/auth/login (email + password)"| API["🔐 Web API Server"]
    API -->|"2. Validates credentials & creates JWT token"| Sign["Signs with Secret Key"]
    Sign -->|"3. Returns JWT token string"| Client
    Client -->|"4. GET /api/orders (Header: Authorization: Bearer <token>)"| API
    API -->|"5. Verifies signature & returns data"| Client
```

---

## 29.3 Generating a JWT Token in C#

```csharp
using System.IdentityModel.Tokens.Jwt;
using System.Security.Claims;
using System.Text;
using Microsoft.IdentityModel.Tokens;

public class JwtService : IJwtService
{
    private readonly IConfiguration _config;

    public JwtService(IConfiguration config)
    {
        _config = config;
    }

    public string CreateJwtToken(ApplicationUser user, IList<string> roles)
    {
        // 1. Claims (Payload)
        List<Claim> claims = new List<Claim>()
        {
            new Claim(ClaimTypes.NameIdentifier, user.Id.ToString()),
            new Claim(ClaimTypes.Name, user.PersonName ?? user.UserName!),
            new Claim(ClaimTypes.Email, user.Email!),
            new Claim(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString())
        };

        foreach (var role in roles)
            claims.Add(new Claim(ClaimTypes.Role, role));

        // 2. Secret Key & Signing Credentials
        var securityKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_config["Jwt:Key"]!));
        var credentials = new SigningCredentials(securityKey, SecurityAlgorithms.HmacSha256);

        // 3. Create Token Descriptor
        var token = new JwtSecurityToken(
            issuer: _config["Jwt:Issuer"],
            audience: _config["Jwt:Audience"],
            claims: claims,
            expires: DateTime.UtcNow.AddMinutes(15), // Short expiration!
            signingCredentials: credentials
        );

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

---

## 29.4 Validating JWT in `Program.cs`

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

builder.Services.AddAuthentication(options =>
{
    options.DefaultAuthenticateScheme = JwtBearerDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    options.TokenValidationParameters = new TokenValidationParameters()
    {
        ValidateIssuer = true,
        ValidIssuer = builder.Configuration["Jwt:Issuer"],
        ValidateAudience = true,
        ValidAudience = builder.Configuration["Jwt:Audience"],
        ValidateLifetime = true,
        ValidateIssuerSigningKey = true,
        IssuerSigningKey = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!))
    };
});

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();
```

---

## 29.5 Refresh Tokens

### 🧒 Why?
If an Access Token is valid for 30 days and gets stolen, an attacker has access for 30 days!
**Best Practice:**
- **Access Token:** Very short-lived (e.g. 10–15 minutes).
- **Refresh Token:** Stored securely in database. When the Access Token expires, the client calls `/api/auth/refresh` with the Refresh Token to obtain a fresh Access Token silently without forcing the user to log in again!

---

### 🎯 Interview Questions & Answers

1. **What are the 3 parts of a JWT?**
   *Answer:* Header (algorithm & type), Payload (user claims), and Signature (tamper-proof cryptographic hash).
2. **How does a client send a JWT token to a protected API?**
   *Answer:* In the HTTP `Authorization` request header formatted as: `Bearer <token>`.
3. **Why do we use Refresh Tokens alongside JWTs?**
   *Answer:* To mitigate security risks by keeping access tokens short-lived (15 mins), while allowing users to maintain seamless active sessions via secure token regeneration.
