# 2️⃣8️⃣ Angular & CORS

---

## 28.1 The CORS Problem 🛑

### 🧒 Simple Explanation
Suppose your Angular frontend runs at `http://localhost:4200`.
Your ASP.NET Core Web API runs at `http://localhost:5000`.
When Angular sends an HTTP request to the API, the browser **blocks it** with a red console error:
> *"Access to XMLHttpRequest has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource."* 🛑

### ❓ Why does this happen?
For security, all modern web browsers enforce the **Same-Origin Policy**.
An **Origin** consists of: `Scheme (http)` + `Domain (localhost)` + `Port (4200 vs 5000)`.
Because the ports differ, the browser blocks the call unless the backend explicitly gives permission via **CORS (Cross-Origin Resource Sharing)**!

```mermaid
sequenceDiagram
    participant B as Browser (Angular http://localhost:4200)
    participant API as Web API (http://localhost:5000)
    B->>API: 1. Preflight OPTIONS /api/cities (Origin: http://localhost:4200)
    Note over API: Checks CORS policy
    API-->>B: 2. Access-Control-Allow-Origin: http://localhost:4200 ✅
    B->>API: 3. Actual GET /api/cities
    API-->>B: 4. Returns JSON data! 📦
```

---

## 28.2 Enabling CORS in ASP.NET Core

### 💻 Code

```csharp
// Program.cs
var builder = WebApplication.CreateBuilder(args);

// 1. Add CORS services with a named policy:
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAngularApp", policy =>
    {
        policy.WithOrigins("http://localhost:4200") // Angular app origin
              .AllowAnyMethod()                     // GET, POST, PUT, DELETE
              .AllowAnyHeader();                    // Accept, Content-Type, Authorization
    });
});

var app = builder.Build();

app.UseRouting();

// 2. Enable CORS middleware (MUST be between UseRouting and UseAuthorization!):
app.UseCors("AllowAngularApp");

app.UseAuthorization();
app.MapControllers();
app.Run();
```

---

## 28.3 Consuming Web API in Angular

```typescript
// cities.service.ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

export interface City {
  cityId: number;
  cityName: string;
}

@Injectable({ providedIn: 'root' })
export class CitiesService {
  private apiUrl = 'http://localhost:5000/api/cities';

  constructor(private http: HttpClient) {}

  getCities(): Observable<City[]> {
    return this.http.get<City[]>(this.apiUrl);
  }

  addCity(city: City): Observable<City> {
    return this.http.post<City>(this.apiUrl, city);
  }
}
```

---

### 🎯 Interview Questions & Answers

1. **What is CORS?**
   *Answer:* Cross-Origin Resource Sharing is an HTTP-header based security mechanism enforced by browsers that allows or restricts web pages on one origin from making requests to a server on a different origin.
2. **Where must `app.UseCors()` be placed in the middleware pipeline?**
   *Answer:* It must be placed after `app.UseRouting()` and before `app.UseAuthorization()`.
3. **What is an HTTP Preflight request?**
   *Answer:* An automatic HTTP `OPTIONS` request sent by the browser before the actual request (e.g. for PUT/DELETE or custom headers) to verify if the server permits the cross-origin operation.
