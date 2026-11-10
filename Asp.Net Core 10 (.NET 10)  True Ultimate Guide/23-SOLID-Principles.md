# 2️⃣3️⃣ SOLID Principles in C# and ASP.NET Core

---

## 23.1 What is SOLID?

**SOLID** is an acronym for 5 foundational Object-Oriented Design principles coined by Robert C. Martin ("Uncle Bob"). They ensure software is maintainable, scalable, testable, and resistant to bugs.

| Letter | Principle | One-Line Meaning (Simple) |
|--------|-----------|---------------------------|
| **S** | **Single Responsibility Principle (SRP)** | A class should have one, and only one, reason to change. |
| **O** | **Open/Closed Principle (OCP)** | Software entities should be open for extension, but closed for modification. |
| **L** | **Liskov Substitution Principle (LSP)** | Subtypes must be substitutable for their base types without breaking code. |
| **I** | **Interface Segregation Principle (ISP)** | Clients should not be forced to depend on interfaces they do not use. |
| **D** | **Dependency Inversion Principle (DIP)** | Depend on abstractions (interfaces), not concrete implementations. |

---

## 23.2 SRP: Single Responsibility Principle

### 🧒 The Mistake: The "God Class"
A single class `PersonService` that validates inputs, saves to SQL, generates a PDF, sends an email, and logs errors! If the email format changes, you have to edit `PersonService`.
### ✅ The Solution
Split responsibilities into dedicated classes:
- `PersonService` (Business logic)
- `PersonRepository` (Database queries)
- `EmailSender` (Email notifications)
- `PdfGenerator` (PDF creation)

---

## 23.3 OCP: Open/Closed Principle

You should be able to add new features **by writing new classes**, without modifying tested existing code!

```csharp
// ❌ Bad: Modifying switch statement every time a new invoice type is added:
public class InvoiceManager
{
    public double Calculate(string type, double amount)
    {
        if (type == "Standard") return amount * 1.1;
        if (type == "Express") return amount * 1.2;
        // Adding "SuperExpress" requires editing this method!
    }
}

// ✅ Good: Open for extension via interface:
public interface IInvoiceCalculation
{
    double Calculate(double amount);
}
public class StandardInvoice : IInvoiceCalculation { public double Calculate(double a) => a * 1.1; }
public class ExpressInvoice : IInvoiceCalculation { public double Calculate(double a) => a * 1.2; }
// New type: Add a new class! No existing code is touched!
public class SuperExpressInvoice : IInvoiceCalculation { public double Calculate(double a) => a * 1.5; }
```

---

## 23.4 LSP: Liskov Substitution Principle

If class `B` inherits from class `A`, passing an instance of `B` anywhere `A` is expected should never crash the system!

```csharp
// ❌ Classic LSP Violation:
public class Bird { public virtual void Fly() { } }
public class Ostrich : Bird 
{ 
    public override void Fly() => throw new NotSupportedException("Ostriches can't fly!"); // 💥
}

// ✅ Good:
public class Bird { }
public class FlyingBird : Bird { public void Fly() { } }
public class Sparrow : FlyingBird { }
public class Ostrich : Bird { } // No Fly method!
```

---

## 23.5 ISP: Interface Segregation Principle

Avoid "fat" interfaces with 50 methods! Split them into smaller, focused interfaces:

```csharp
// ❌ Bad: Forcing every person service to support PDF and Excel export:
public interface IPersonsService
{
    List<Person> GetAll();
    void ExportToPdf();
    void ExportToExcel();
}

// ✅ Good: Segregate into role-specific interfaces:
public interface IPersonsGetterService { List<Person> GetAll(); }
public interface IPersonsPdfExportService { void ExportToPdf(); }
public interface IPersonsExcelExportService { void ExportToExcel(); }
```

---

## 23.6 DIP: Dependency Inversion Principle

High-level controllers shouldn't instantiate SQL repositories directly:
```csharp
// Controller depends on abstraction ICitiesService, NOT concrete CitiesService:
public class CitiesController : Controller
{
    private readonly ICitiesService _citiesService;

    public CitiesController(ICitiesService citiesService)
    {
        _citiesService = citiesService;
    }
}
```

---

### 🎯 Interview Questions & Answers

1. **What is the Single Responsibility Principle?**
   *Answer:* A class should have only one reason to change, meaning it should perform only one cohesive task or business capability.
2. **How does ASP.NET Core implement the Dependency Inversion Principle?**
   *Answer:* Through built-in Dependency Injection (`IServiceCollection`), where consumers receive interfaces through constructor injection and concrete types are configured in `Program.cs`.
