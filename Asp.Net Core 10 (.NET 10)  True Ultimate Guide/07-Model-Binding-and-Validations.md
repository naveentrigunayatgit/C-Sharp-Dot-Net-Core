# 7️⃣ Model Binding and Validations

---

## 7.1 Overview of Model Binding

### 🧒 Simple Explanation
In earlier lectures, we manually read incoming data like this:
```csharp
string id = context.Request.Query["id"];
string name = context.Request.RouteValues["name"];
StreamReader reader = new StreamReader(context.Request.Body);
```
That was exhausting, error-prone, and required lots of type conversions! 😫

**Model Binding** is an automatic engine in ASP.NET Core that:
1. Extracts data from various HTTP sources (query string, route data, form body, headers).
2. Converts string values into the correct C# types (`int`, `DateTime`, `bool`, `Guid`, or complex objects).
3. Injects them directly into your action method parameters! ✨

### 🎬 Animation – Model Binding in Action

```
Incoming Request: GET /store/books/42?isDiscounted=true

1. Model Binder inspects action signature:
   public IActionResult Details(int bookId, bool isDiscounted)

2. Extracts and Converts:
   "42"   ──Convert to int──►  42
   "true" ──Convert to bool─►  true

3. Injects into parameters:
   Details(bookId: 42, isDiscounted: true) 🚀
```

### 🏆 Default Value-Provider Priority
If a parameter named `id` exists in multiple places, ASP.NET Core checks them in this order:
1. **Form fields** (`Request.Form`)
2. **Route data** (`Request.RouteValues`)
3. **Query string** (`Request.Query`)

---

## 7.2 Query String vs Route Data

### 💻 Code

```csharp
public class BooksController : Controller
{
    // URL: /books/details/100?isAuthor=true
    // Route template: "books/details/{bookId}"
    [Route("books/details/{bookId?}")]
    public IActionResult Details(int? bookId, bool? isAuthor)
    {
        // bookId comes from Route data
        // isAuthor comes from Query string
        return Content($"Book ID: {bookId}, Is Author: {isAuthor}");
    }
}
```

---

## 7.3 Explicit Binding Sources: `[FromQuery]`, `[FromRoute]`, `[FromHeader]`, `[FromBody]`

If you want a parameter to strictly come from a specific location (and ignore others), use binding source attributes:

| Attribute | Binds data from... |
|-----------|-------------------|
| `[FromQuery]` | URL Query string (`?bookId=10`) |
| `[FromRoute]` | Route parameters (`/books/{bookId}`) |
| `[FromHeader]` | HTTP Request Headers (`User-Agent`, `Authorization`) |
| `[FromBody]` | Request body (JSON / XML) |
| `[FromForm]` | Posted form data (`application/x-www-form-urlencoded` or `multipart/form-data`) |

### 💻 Code

```csharp
[Route("store/product/{id}")]
public IActionResult GetProduct(
    [FromRoute] int id,
    [FromQuery] string? search,
    [FromHeader(Name = "User-Agent")] string userAgent)
{
    return Content($"ID: {id}, Search: {search}, Browser: {userAgent}");
}
```

---

## 7.4 Model Classes (Binding to Complex Objects)

### 🧒 Simple Explanation
Instead of passing 10 different parameters (`name`, `age`, `email`, `address`, `phone`...) to an action method, create a **Model Class**!
ASP.NET Core automatically matches incoming keys to class properties!

### 💻 Code

```csharp
// Models/Person.cs
public class Person
{
    public int? PersonId { get; set; }
    public string? PersonName { get; set; }
    public string? Email { get; set; }
    public int? Age { get; set; }
}

// Controllers/HomeController.cs
public class HomeController : Controller
{
    // URL: /register?personId=101&personName=James&email=james@example.com&age=30
    [Route("register")]
    public IActionResult Register(Person person)
    {
        return Content($"Registered: {person.PersonName}, Age: {person.Age}, Email: {person.Email}");
    }
}
```

---

## 7.5 `x-www-form-urlencoded` vs `multipart/form-data`

When submitting HTML forms via HTTP POST:

| Format | Content-Type | Best For |
|--------|--------------|----------|
| **Form URL Encoded** | `application/x-www-form-urlencoded` | Standard text inputs (encodes as key-value pairs like query strings). |
| **Form Data** | `multipart/form-data` | Form inputs that include **file uploads** (images, PDFs). |

---

## 7.6 Introduction to Model Validations & `ModelState`

### 🧒 Simple Explanation
Never trust user input! 🛑
Users can send negative ages, empty names, or invalid emails.
ASP.NET Core has built-in **Data Annotation Attributes** to validate models automatically before your action method runs.

### 📋 Common Built-in Validation Attributes

| Attribute | Purpose | Example |
|-----------|---------|---------|
| `[Required]` | Value cannot be null or empty | `[Required(ErrorMessage = "Name is required")]` |
| `[StringLength(max, MinimumLength = min)]` | Limits string length | `[StringLength(40, MinimumLength = 3)]` |
| `[Range(min, max)]` | Validates numeric or date ranges | `[Range(18, 99, ErrorMessage = "Age must be 18-99")]` |
| `[EmailAddress]` | Must be a valid email format | `[EmailAddress(ErrorMessage = "Invalid email")]` |
| `[Phone]` | Valid telephone number format | `[Phone]` |
| `[Compare("OtherProp")]` | Must match another property (e.g. Confirm Password) | `[Compare("Password")]` |
| `[RegularExpression("pattern")]` | Must match regex pattern | `[RegularExpression("^[A-Za-z]+$")]` |
| `[Url]` | Valid URL format | `[Url]` |

---

## 7.7 Checking `ModelState.IsValid`

### 🧒 Simple Explanation
When a request arrives, ASP.NET Core validates all model properties.
If any validation fails:
1. `ModelState.IsValid` becomes **`false`**.
2. Errors are added to `ModelState.Values`.

### 💻 Code

```csharp
// Models/RegisterDto.cs
using System.ComponentModel.DataAnnotations;

public class RegisterDto
{
    [Required(ErrorMessage = "{0} cannot be blank")]
    [Display(Name = "Full Name")]
    [StringLength(40, MinimumLength = 3, ErrorMessage = "{0} must be between {2} and {1} characters")]
    public string? PersonName { get; set; }

    [Required]
    [EmailAddress(ErrorMessage = "Invalid email address format")]
    public string? Email { get; set; }

    [Range(18, 100, ErrorMessage = "{0} must be between {1} and {2}")]
    public int? Age { get; set; }

    [Required]
    public string? Password { get; set; }

    [Required]
    [Compare("Password", ErrorMessage = "Passwords do not match")]
    public string? ConfirmPassword { get; set; }
}

// Controller
[HttpPost]
[Route("create-account")]
public IActionResult CreateAccount(RegisterDto model)
{
    if (!ModelState.IsValid)
    {
        // Collect all error messages
        List<string> errorList = ModelState.Values
            .SelectMany(v => v.Errors)
            .Select(e => e.ErrorMessage)
            .ToList();

        string errors = string.Join("\n", errorList);
        return BadRequest(errors); // HTTP 400 with validation errors
    }

    return Content("Account created successfully! ✅");
}
```

### 🎬 Animation – ModelState Validation Pipeline

```
Incoming Request POST /create-account
  { PersonName: "A", Email: "not-an-email", Age: 12 }
       │
       ▼
Model Binding Engine executes Validation Attributes:
  ❌ PersonName: string length < 3
  ❌ Email: not a valid email
  ❌ Age: not between 18 and 100
       │
       ▼
ModelState.IsValid = FALSE
ModelState holds 3 error messages
       │
       ▼
Action Method checks if (!ModelState.IsValid) ──► returns HTTP 400 Bad Request ❌
```

---

## 7.8 Custom Validation Attributes

### 🧒 Simple Explanation
What if you need a custom rule not available in standard attributes? (e.g., minimum year of birth must be 2000).
Create your own class inheriting from **`ValidationAttribute`**!

### 💻 Code

```csharp
// CustomValidators/MinimumYearValidatorAttribute.cs
using System.ComponentModel.DataAnnotations;

public class MinimumYearValidatorAttribute : ValidationAttribute
{
    public int DefaultYear { get; set; } = 2000;

    public MinimumYearValidatorAttribute() { }

    public MinimumYearValidatorAttribute(int defaultYear)
    {
        DefaultYear = defaultYear;
    }

    protected override ValidationResult? IsValid(object? value, ValidationContext validationContext)
    {
        if (value != null)
        {
            DateTime date = (DateTime)value;
            if (date.Year < DefaultYear)
            {
                return new ValidationResult(ErrorMessage ?? $"Year must not be earlier than {DefaultYear}");
            }
        }
        return ValidationResult.Success; // Valid! ✅
    }
}
```

```csharp
// Using it in a model:
public class Student
{
    [Required]
    [MinimumYearValidator(2005, ErrorMessage = "Student birth year must be 2005 or later")]
    public DateTime? DateOfBirth { get; set; }
}
```

---

## 7.9 Custom Validation with Multiple Properties (`IValidatableObject`)

### 🧒 Simple Explanation
Sometimes validating one property depends on **another property**!
- Example: If `FromDate` and `ToDate` are supplied, `ToDate` must be **greater than or equal to** `FromDate`.
Implement **`IValidatableObject`** on your model class to perform model-level multi-property cross checks!

### 💻 Code

```csharp
public class OrderSearch : IValidatableObject
{
    public DateTime? FromDate { get; set; }
    public DateTime? ToDate { get; set; }

    public IEnumerable<ValidationResult> Validate(ValidationContext validationContext)
    {
        if (FromDate.HasValue && ToDate.HasValue && FromDate > ToDate)
        {
            yield return new ValidationResult(
                "From Date cannot be later than To Date",
                new[] { nameof(FromDate), nameof(ToDate) }
            );
        }
    }
}
```

---

## 7.10 `[Bind]` and `[BindNever]`

Prevent **Overposting Attacks** (when a hacker sends unexpected form fields like `IsAdmin=true`):
- `[BindNever]`: Tells model binder to **completely ignore** this property during model binding.
- `[Bind("Prop1", "Prop2")]`: Whitelists **only** the specified properties to bind.

```csharp
public class User
{
    public int UserId { get; set; }
    public string? UserName { get; set; }

    [BindNever] // 🛡️ Attacker cannot overwrite this via form submission!
    public bool IsAdmin { get; set; } = false;
}
```

---

## 7.11 Collection Binding, `[FromHeader]`, and `[FromBody]`

### 1. Collection Binding
ASP.NET Core binds arrays and lists automatically:
`URL: /tags?tags=csharp&tags=dotnet&tags=aspnetcore`
```csharp
[Route("tags")]
public IActionResult GetTags(List<string> tags)
{
    return Content(string.Join(", ", tags)); // "csharp, dotnet, aspnetcore"
}
```

### 2. `[FromBody]` and Input Formatters
For APIs receiving JSON in the request body:
```csharp
[HttpPost]
[Route("api/users")]
public IActionResult AddUser([FromBody] Person person)
{
    return Ok(person);
}
```
ASP.NET Core uses **Input Formatters** (`System.Text.Json` by default) to deserialize the raw JSON stream into the `Person` object.

---

### 📝 Summary
- **Model Binding** maps HTTP request data directly to action method parameters and model objects.
- Binding source attributes: `[FromQuery]`, `[FromRoute]`, `[FromForm]`, `[FromHeader]`, `[FromBody]`.
- Built-in validation attributes: `[Required]`, `[StringLength]`, `[Range]`, `[EmailAddress]`, `[Compare]`.
- **`ModelState.IsValid`** indicates whether all validations succeeded.
- Create custom attributes by inheriting `ValidationAttribute`.
- Multi-property validations use **`IValidatableObject`**.
- Prevent overposting security risks using `[BindNever]` or `[Bind]`.

---

### 🎯 Interview Questions & Answers

1. **What is Model Binding in ASP.NET Core?**
   *Answer:* It is the automatic process of mapping HTTP request data (query strings, route values, form fields, headers, and body) to action method parameters and C# model objects.
2. **What is the default priority order for Model Binding sources?**
   *Answer:* 1) Form fields (`Request.Form`), 2) Route values (`Request.RouteValues`), 3) Query strings (`Request.Query`).
3. **What is the role of `ModelState.IsValid`?**
   *Answer:* It returns a boolean indicating whether all submitted values satisfied the validation attributes applied to the model.
4. **How do you validate cross-property conditions (e.g. EndDate > StartDate)?**
   *Answer:* Implement the `IValidatableObject` interface on the model and code custom checks in the `Validate()` method, or write a custom `ValidationAttribute`.
5. **What is an Overposting Attack and how do you prevent it?**
   *Answer:* An overposting attack occurs when a client submits unexpected fields (e.g., `IsAdmin=true`) that bind to entity properties. Prevent it using DTOs, `[Bind("prop1,prop2")]`, or `[BindNever]`.
