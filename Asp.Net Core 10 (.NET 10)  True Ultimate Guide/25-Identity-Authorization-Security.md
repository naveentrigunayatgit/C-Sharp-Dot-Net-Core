# 2️⃣5️⃣ Identity, Authorization, and Security

---

## 25.1 What is ASP.NET Core Identity?

### 🧒 Simple Explanation
Instead of building custom password hashing, user registration, salt generation, login cookies, lockout after 5 failed attempts, and password reset tokens from scratch:
**ASP.NET Core Identity** is Microsoft's complete, secure, battle-tested membership system! 🛡️

---

## 25.2 Setup: IdentityDbContext & User Model

```csharp
// Models/ApplicationUser.cs
using Microsoft.AspNetCore.Identity;

public class ApplicationUser : IdentityUser<Guid>
{
    // Custom extra profile fields:
    public string? PersonName { get; set; }
}

public class ApplicationRole : IdentityRole<Guid> { }

// Data/ApplicationDbContext.cs
using Microsoft.AspNetCore.Identity.EntityFrameworkCore;

public class ApplicationDbContext : IdentityDbContext<ApplicationUser, ApplicationRole, Guid>
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options)
    {
    }
}
```

```csharp
// Program.cs
builder.Services.AddIdentity<ApplicationUser, ApplicationRole>(options =>
{
    // Password complexity rules:
    options.Password.RequiredLength = 8;
    options.Password.RequireNonAlphanumeric = true;
    options.Password.RequireUppercase = true;
    options.Password.RequireDigit = true;
})
.AddEntityFrameworkStores<ApplicationDbContext>()
.AddDefaultTokenProviders();

// Enable authentication & authorization middleware (MUST be in this order!):
app.UseAuthentication(); // 🪪 "Who are you?"
app.UseAuthorization();  // 🔑 "Are you allowed in?"
```

---

## 25.3 Register & Login: `UserManager` & `SignInManager`

### 1. `UserManager<TUser>`
Handles user CRUD: creating users, hashing passwords, managing roles.

### 2. `SignInManager<TUser>`
Handles issuing secure HTTP authentication cookies, signing in, and signing out.

```csharp
public class AccountController : Controller
{
    private readonly UserManager<ApplicationUser> _userManager;
    private readonly SignInManager<ApplicationUser> _signInManager;

    public AccountController(UserManager<ApplicationUser> userManager, SignInManager<ApplicationUser> signInManager)
    {
        _userManager = userManager;
        _signInManager = signInManager;
    }

    [HttpPost]
    [Route("register")]
    public async Task<IActionResult> Register(RegisterDTO registerDTO)
    {
        if (!ModelState.IsValid) return View(registerDTO);

        ApplicationUser user = new ApplicationUser()
        {
            UserName = registerDTO.Email,
            Email = registerDTO.Email,
            PersonName = registerDTO.PersonName
        };

        // Automatically hashes password with salt!
        IdentityResult result = await _userManager.CreateAsync(user, registerDTO.Password);

        if (result.Succeeded)
        {
            // Sign in the user:
            await _signInManager.SignInAsync(user, isPersistent: false);
            return RedirectToAction("Index", "Persons");
        }

        foreach (var error in result.Errors)
            ModelState.AddModelError("Register", error.Description);

        return View(registerDTO);
    }

    [HttpPost]
    [Route("login")]
    public async Task<IActionResult> Login(LoginDTO loginDTO, string? returnUrl)
    {
        if (!ModelState.IsValid) return View(loginDTO);

        var result = await _signInManager.PasswordSignInAsync(
            loginDTO.Email, loginDTO.Password, isPersistent: loginDTO.RememberMe, lockoutOnFailure: true);

        if (result.Succeeded)
        {
            // Protect against Open Redirect attacks:
            if (!string.IsNullOrEmpty(returnUrl) && Url.IsLocalUrl(returnUrl))
                return LocalRedirect(returnUrl);

            return RedirectToAction("Index", "Persons");
        }

        ModelState.AddModelError("Login", "Invalid email or password");
        return View(loginDTO);
    }

    [Route("logout")]
    public async Task<IActionResult> Logout()
    {
        await _signInManager.SignOutAsync();
        return RedirectToAction("Index", "Home");
    }
}
```

---

## 25.4 Securing Actions: `[Authorize]` & Role-Based Security

```csharp
// Require user to be logged in:
[Authorize]
public class OrdersController : Controller { }

// Allow public access to a specific action inside an authorized controller:
[AllowAnonymous]
public IActionResult Catalog() { return View(); }

// Require specific Roles:
[Authorize(Roles = "Admin,Manager")]
public IActionResult DeleteUser(Guid id) { ... }
```

---

## 25.5 Security Hardening: HTTPS, HSTS, CSRF

### 1. HTTPS & HSTS
```csharp
app.UseHsts(); // HTTP Strict Transport Security
app.UseHttpsRedirection();
```

### 2. Cross-Site Request Forgery (CSRF / XSRF)
Attackers trick an authenticated browser into submitting unauthorized actions.
ASP.NET Core protects automatically via **Antiforgery Tokens**:
- In Razor views, `<form>` tag helpers automatically generate a hidden `__RequestVerificationToken`.
- In controllers, apply `[ValidateAntiForgeryToken]` (or `[AutoValidateAntiforgeryToken]` globally) to verify incoming requests!

---

### 🎯 Interview Questions & Answers

1. **What is the difference between Authentication and Authorization?**
   *Answer:* Authentication verifies **who** the user is (identity). Authorization verifies **what** permissions or resources the user is allowed to access.
2. **What does `SignInManager.PasswordSignInAsync()` do?**
   *Answer:* It validates credentials, hashes and compares the password, and if valid, issues an encrypted HTTP authentication cookie to the browser.
3. **What is an Open Redirect vulnerability, and how do you prevent it?**
   *Answer:* When an application redirects users to an unvalidated URL parameter (e.g. `returnUrl=https://evil.com`). Prevent it by verifying `Url.IsLocalUrl(returnUrl)` and using `LocalRedirect()`.
