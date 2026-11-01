# C# Senior Developer Interview Preparation Guide: Part 1A - OOP & SOLID Theory

This document provides in-depth, interview-ready answers to 38 essential Object-Oriented Programming (OOP) and SOLID design principle questions from the perspective of a 7-year experienced C#/.NET senior engineer. Each question contains concise answers, enterprise-grade real-world scenarios (HRMS, FinTech, E-Commerce, Logistics), production-grade modern C# (C# 10+ / .NET 6+) code snippets, and key takeaways.

---

### Q1. What is a method signature in C#? Which parts are included, and is the return type included?

**Definition/Answer:**
In C#, a **method signature** uniquely identifies a method for compile-time member lookup and method overloading within a type. 

According to the C# Language Specification:
- **Included in the method signature:**
  1. Method name.
  2. Generic arity (number of generic type parameters, e.g., `Process<T>()` vs `Process<T, U>()`).
  3. Number of formal parameters.
  4. Data types of parameters.
  5. Order of parameters.
  6. Parameter modifiers (`ref`, `out`, `in`). Note: while `ref`, `out`, and `in` differentiate overloads from value parameters, `ref` and `out` cannot overload each other.
- **NOT included in the method signature (for C# compile-time overloading):**
  - Return type.
  - Parameter names.
  - Default optional parameter values.
  - `params` modifier.
  - Generic type parameter constraints (`where T : class`).

*(Note: In underlying CLR IL metadata, the return type is part of the member signature, but the C# compiler strictly disallows overloading purely by return type).*

**Real-World Example:**
In a retail checkout pipeline, an order calculation service needs to calculate discounts based on different inputs: a flat percentage, a promotional code entity, or customer loyalty tier. Overloading by parameter types is valid, but attempting to create one method returning a `decimal` discount and another returning a `double` with the identical parameter list causes compile error `CS0111`.

**Code Example:**
```csharp
namespace ECommerce.Pricing;

public class DiscountCalculator
{
    // Overload 1: Signature = Calculate(decimal)
    public decimal Calculate(decimal orderTotal) => orderTotal * 0.05m;

    // Overload 2: Signature = Calculate(decimal, string)
    public decimal Calculate(decimal orderTotal, string couponCode) =>
        couponCode == "VIP" ? orderTotal * 0.20m : orderTotal * 0.05m;

    // Overload 3: Signature = Calculate<TTier>(decimal, TTier) [Generic arity = 1]
    public decimal Calculate<TTier>(decimal orderTotal, TTier tier) where TTier : struct =>
        orderTotal * 0.15m;

    // COMPILE ERROR CS0111: Type 'DiscountCalculator' already defines a member called 'Calculate' with the same parameter types
    // public double Calculate(decimal orderTotal) => (double)(orderTotal * 0.05m);
}

public class Program
{
    public static void Main()
    {
        var calc = new DiscountCalculator();
        Console.WriteLine($"Base: {calc.Calculate(100m)}");
        Console.WriteLine($"Coupon: {calc.Calculate(100m, "VIP")}");
        Console.WriteLine($"Tier: {calc.Calculate(100m, 1)}");
    }
}
```
**Expected Output:**
```text
Base: 5.00
Coupon: 20.00
Tier: 15.00
```

**Key Takeaway:**
Method signatures in C# are defined by name, generic arity, and parameter types/modifiers; return types are excluded to avoid call-site ambiguity.

---

### Q2. What is the order of constructor execution in an inheritance hierarchy?

**Definition/Answer:**
Instantiation in an inheritance hierarchy follows a strict two-stage process:
1. **Field Initializers:** Derived class field initializers execute **first**, followed by base class field initializers (Derived $\rightarrow$ Base).
2. **Constructor Bodies:** Constructor bodies execute in reverse, from the top of the inheritance tree down to the derived class (Base $\rightarrow$ Derived, starting at `System.Object`).

For static members, static field initializers run before static constructors, executing lazily before the first instance is created or any static member is accessed.

**Real-World Example:**
In a Core Banking system, an `AuditableEntity` base class captures security tokens and creation timestamps before a derived `SavingsAccount` constructor runs to enforce account-specific minimum balance rules.

**Code Example:**
```csharp
namespace Banking.Core;

public class AuditableEntity
{
    private string _baseField = Log("1. Base instance field initialized");

    static AuditableEntity() => Console.WriteLine("0a. Base static constructor");

    public AuditableEntity() => Console.WriteLine("3. Base constructor body executed");

    protected static string Log(string message)
    {
        Console.WriteLine(message);
        return message;
    }
}

public class SavingsAccount : AuditableEntity
{
    private string _derivedField = Log("2. Derived instance field initialized");

    static SavingsAccount() => Console.WriteLine("0b. Derived static constructor");

    public SavingsAccount() => Console.WriteLine("4. Derived constructor body executed");
}

public class Program
{
    public static void Main()
    {
        Console.WriteLine("--- Instantiating SavingsAccount ---");
        var account = new SavingsAccount();
    }
}
```
**Expected Output:**
```text
0b. Derived static constructor
0a. Base static constructor
2. Derived instance field initialized
1. Base instance field initialized
3. Base constructor body executed
4. Derived constructor body executed
```

**Key Takeaway:**
Instance fields initialize from Derived to Base, but constructor bodies execute from Base to Derived to ensure base invariants exist before child logic executes.

---

### Q3. What is a destructor/finalizer? How many finalizers can a class declare?

**Definition/Answer:**
A **finalizer** (historically termed destructor, declared using `~ClassName()`) is a member invoked non-deterministically by the Garbage Collector's (GC) finalizer thread before the memory for an unreferenced object is reclaimed.

Key rules:
- Translates under the hood to an override of `protected override void Finalize()`.
- Cannot have access modifiers (`public`, `private`, etc.), parameters, or return types.
- Cannot be invoked manually.
- A class can declare **at most one** finalizer.
- Structs and static classes cannot have finalizers.

**Real-World Example:**
A third-party interop wrapper that calls a native C++ C-API library to render video frames allocates raw OS memory pointers. If consumer code forgets to call `.Dispose()`, the finalizer acts as a safety valve to release native memory.

**Code Example:**
```csharp
namespace MediaProcessing.Native;

using System.Runtime.InteropServices;

public class NativeBufferWrapper
{
    private IntPtr _unmanagedBuffer;

    public NativeBufferWrapper(int size)
    {
        _unmanagedBuffer = Marshal.AllocHGlobal(size);
        Console.WriteLine($"Allocated native memory at 0x{_unmanagedBuffer:X}");
    }

    // Exactly ONE finalizer per class
    ~NativeBufferWrapper()
    {
        if (_unmanagedBuffer != IntPtr.Zero)
        {
            Marshal.FreeHGlobal(_unmanagedBuffer);
            _unmanagedBuffer = IntPtr.Zero;
            Console.WriteLine("Finalizer executed: Native memory freed.");
        }
    }
}
```
**Expected Output:**
When the object loses scope and the GC runs a collection cycle:
```text
Allocated native memory at 0x...
Finalizer executed: Native memory freed.
```

**Key Takeaway:**
A class can have at most one finalizer; it serves solely as an unmanaged memory safety net, but incurs GC performance penalties by pushing the object into the finalization queue (surviving to Gen 1 or Gen 2).

---

### Q4. Why might a finalizer be needed when the Garbage Collector already exists?

**Definition/Answer:**
The CLR Garbage Collector **only tracks managed heap memory**. It is completely unaware of unmanaged system resources such as:
- Operating system file handles (`IntPtr`).
- Win32 API pointers / C++ memory (`Marshal.AllocHGlobal`).
- Database socket handles and raw hardware communication ports.

If consumer code fails to explicitly invoke `IDisposable.Dispose()` (e.g., omitting a `using` statement or encountering an unhandled exception), the managed wrapper becomes eligible for collection, but the native OS handle leaks indefinitely. A finalizer is required as a **fallback safety net** to free unmanaged resources during GC collection.

**Real-World Example:**
In a high-frequency payment gateway handling hardware security modules (HSM) over raw OS socket descriptors, unreleased handles exhaust the OS handle table, causing subsequent transaction threads to crash with `Win32Exception: Out of handles`.

**Code Example (Standard Dispose Pattern):**
```csharp
namespace PaymentGateway.Security;

using System.Runtime.InteropServices;

public class HardwareSecurityKey : IDisposable
{
    private IntPtr _nativeKeyHandle;
    private bool _disposed;

    public HardwareSecurityKey()
    {
        _nativeKeyHandle = Marshal.AllocHGlobal(256); // Unmanaged allocation
    }

    public void Dispose()
    {
        Dispose(disposing: true);
        GC.SuppressFinalize(this); // Prevents expensive GC finalization pass
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed) return;

        if (disposing)
        {
            // Free managed resources here (if any)
        }

        // Free unmanaged resources here ALWAYS
        if (_nativeKeyHandle != IntPtr.Zero)
        {
            Marshal.FreeHGlobal(_nativeKeyHandle);
            _nativeKeyHandle = IntPtr.Zero;
            Console.WriteLine("Unmanaged handle freed.");
        }

        _disposed = true;
    }

    // Safety net finalizer: runs only if consumer missed Dispose()
    ~HardwareSecurityKey()
    {
        Console.WriteLine("Finalizer invoked as safety net!");
        Dispose(disposing: false);
    }
}
```
**Expected Output:**
When properly disposed via `using`:
```text
Unmanaged handle freed.
```
*(Finalizer never runs because `GC.SuppressFinalize` was called).*

**Key Takeaway:**
The GC manages managed memory, not native OS handles; finalizers act as defensive fallbacks inside the standard `IDisposable` pattern.

---

### Q5. What happens when a constructor is private? Explain Singleton and factory use cases.

**Definition/Answer:**
Marking a constructor `private` prevents external classes from directly instantiating the class via `new`. It restricts object creation to internal members of the class, enabling total control over object lifecycle, validation, and instance reuse.

Key use cases:
1. **Singleton Pattern:** Restricts instantiation to a single global instance.
2. **Factory Method Pattern / Static Factories:** Enforces explicit, semantic creation pipelines and guarantees that domain models are never created in an invalid state.
3. **Utility / Helper Classes:** (Historically before `static class` keyword was introduced).

**Real-World Example:**
In an HRMS platform, an `Employee` aggregate cannot be instantiated with raw unvalidated data. It requires specific business flows: hiring an intern vs hiring a full-time executive with equity allocations.

**Code Example:**
```csharp
namespace HRMS.Domain;

// 1. Static Factory Use Case
public class Employee
{
    public Guid Id { get; }
    public string Name { get; }
    public string Type { get; }
    public decimal BaseSalary { get; }

    // Private constructor enforces invariants
    private Employee(string name, string type, decimal baseSalary)
    {
        Id = Guid.NewGuid();
        Name = name;
        Type = type;
        BaseSalary = baseSalary;
    }

    public static Employee CreateFullTime(string name, decimal baseSalary)
    {
        if (baseSalary < 30000m) throw new ArgumentException("Salary below minimum wage.");
        return new Employee(name, "FullTime", baseSalary);
    }

    public static Employee CreateContractor(string name, decimal hourlyRate)
    {
        return new Employee(name, "Contractor", hourlyRate * 160m);
    }
}

// 2. Thread-Safe Singleton Use Case
public sealed class PayrollConfiguration
{
    private static readonly Lazy<PayrollConfiguration> _instance =
        new(() => new PayrollConfiguration());

    public static PayrollConfiguration Instance => _instance.Value;

    public string CurrencyCode { get; set; } = "USD";

    private PayrollConfiguration() { } // Prevents external 'new'
}
```

**Key Takeaway:**
Private constructors encapsulate instantiation, forcing consumers through expressive static factories or singletons while guarding domain invariants.

---

### Q6. Can a child class override or hide a concrete method inherited from an abstract class?

**Definition/Answer:**
Yes, with distinct rules:
1. **Overriding:** A child class can **override** a concrete method **only if** the base method is explicitly marked with the `virtual` keyword. Overriding enables dynamic runtime polymorphism (virtual table lookup).
2. **Hiding (Shadowing):** If the concrete method is non-virtual, the child class **cannot override it** (attempting to do so yields error `CS0506`). However, the child can **hide** it using the `new` keyword. Method hiding binds at compile-time based on the reference type, not the runtime instance.

**Real-World Example:**
In a logistics fleet management system, an `AbstractFleetVehicle` provides a non-virtual concrete method `GetEngineType()` and a virtual method `CalculateRange()`. A derived `ElectricDeliveryVan` overrides the range calculation while hiding or replacing the engine type.

**Code Example:**
```csharp
namespace FleetManagement;

public abstract class AbstractFleetVehicle
{
    // Concrete non-virtual method
    public string GetRegistrationCountry() => "USA";

    // Concrete virtual method
    public virtual decimal CalculateTax() => 500m;
}

public class ElectricDeliveryVan : AbstractFleetVehicle
{
    // Hiding non-virtual method using 'new'
    public new string GetRegistrationCountry() => "USA-ZeroEmissionZone";

    // Overriding virtual method using 'override'
    public override decimal CalculateTax() => 150m;
}

public class Program
{
    public static void Main()
    {
        ElectricDeliveryVan van = new();
        AbstractFleetVehicle vehicleRef = van;

        // Hidden method: reference type determines execution
        Console.WriteLine($"Van Country: {van.GetRegistrationCountry()}");
        Console.WriteLine($"Ref Country: {vehicleRef.GetRegistrationCountry()}");

        // Overridden method: runtime instance determines execution
        Console.WriteLine($"Van Tax: {van.CalculateTax()}");
        Console.WriteLine($"Ref Tax: {vehicleRef.CalculateTax()}");
    }
}
```
**Expected Output:**
```text
Van Country: USA-ZeroEmissionZone
Ref Country: USA
Van Tax: 150
Ref Tax: 150
```

**Key Takeaway:**
Concrete methods in abstract classes can be overridden if marked `virtual`, or hidden using `new` if non-virtual, affecting whether dispatch is resolved at runtime or compile-time.

---

### Q7. Abstract class vs static class: differences, restrictions, and use cases.

**Definition/Answer:**
| Feature | Abstract Class | Static Class |
| :--- | :--- | :--- |
| **Instantiation** | Cannot be instantiated directly; instantiated via derived types | Cannot be instantiated at all |
| **Inheritance** | Can inherit from other classes; can be inherited | Cannot inherit (except `object`); cannot be inherited (`sealed` at IL) |
| **State** | Can have instance fields, properties, and constructors | Can only contain static members; no instance state |
| **Interfaces** | Can implement interfaces | Cannot implement interfaces |
| **Polymorphism** | Supports runtime polymorphism (`virtual`, `abstract`) | Does not support runtime polymorphism |
| **Use Case** | Base class for shared state/behavior in a domain hierarchy | Stateless utility/helper methods and extension methods |

**Real-World Example:**
An enterprise ERP uses an `AbstractTaxCalculator` base class storing localized country codes and fiscal rules for `EUTaxCalculator` and `USTaxCalculator`. Meanwhile, `CurrencyConverter` is a `static class` containing pure, stateless mathematical conversions (`ConvertUsdToEur(decimal amount, decimal rate)`).

**Code Example:**
```csharp
namespace ERP.Financials;

// Abstract Class: Holds state, base constructors, polymorphism
public abstract class AbstractTaxCalculator
{
    protected string Jurisdiction { get; }

    protected AbstractTaxCalculator(string jurisdiction)
    {
        Jurisdiction = jurisdiction;
    }

    public abstract decimal CalculateTax(decimal subtotal);
}

// Static Class: Stateless, sealed, cannot inherit or be inherited
public static class MathUtility
{
    public static decimal RoundToCurrency(decimal amount) =>
        Math.Round(amount, 2, MidpointRounding.AwayFromZero);
}
```

**Key Takeaway:**
Use abstract classes when designing polymorphic type hierarchies requiring shared state and constructors; use static classes for stateless procedural helpers and extension methods.

---

### Q8. Abstract class vs interface: how do you choose between them?

**Definition/Answer:**
The choice between an **abstract class** and an **interface** hinges on relationship semantics, state management, and language constraints:
- **Relationship:** Abstract classes define an **"Is-A"** identity; Interfaces define a **"Can-Do"** or **"Acts-As"** role/contract.
- **Multiple Inheritance:** C# supports single class inheritance, but a class can implement multiple interfaces.
- **State & Fields:** Abstract classes can declare instance state (`private/protected fields`), constructors, and access modifiers. Interfaces cannot declare instance fields or instance constructors.
- **Rule of Thumb:**
  - Choose an **Interface** when defining contracts across disparate, unrelated types (e.g., `IDisposable`, `ILoggable`), enabling loose coupling and unit test mocking.
  - Choose an **Abstract Class** when creating a family of closely related types that share common code, state, or protected helper logic.

**Real-World Example:**
In a cloud document management system, `CloudStorageProvider` is an abstract base class holding shared retry count, HTTP client instances, and audit logs. Unrelated classes like `UserProfileImage`, `InvoicePdf`, and `DatabaseBackup` all implement `IEncryptedPayload` to guarantee they can be safely encrypted.

**Code Example:**
```csharp
namespace CloudStorage;

public interface IEncryptedPayload
{
    byte[] GetEncryptedBytes();
}

public abstract class BaseCloudStorageProvider
{
    protected readonly string ConnectionString;

    protected BaseCloudStorageProvider(string connectionString)
    {
        ConnectionString = connectionString;
    }

    // Shared infrastructure logic
    protected void LogOperation(string operation) =>
        Console.WriteLine($"[Audit] Storage op: {operation}");

    public abstract Task UploadAsync(string fileName, byte[] data);
}
```

**Key Takeaway:**
Use interfaces to define capabilities across unrelated systems; use abstract classes for code reuse and shared state within a specialized inheritance hierarchy.

---

### Q9. Why can an abstract class have a constructor even though it cannot be instantiated directly?

**Definition/Answer:**
An abstract class cannot be instantiated using `new AbstractClass()`, but it is still instantiated as part of its derived child classes.

An abstract class constructor is essential because:
1. **State Initialization:** It initializes private or protected fields declared in the abstract class.
2. **Invariant Enforcement:** It guarantees that derived classes cannot bypass critical dependencies (e.g., non-null database contexts or logger instances) via constructor chaining (`base(...)`).
3. **Encapsulation:** It prevents subclasses from putting base state into an invalid or uninitialized condition.

**Real-World Example:**
In a Microservices architecture, `BaseRepository<T>` requires an `IDbConnection` and an `ILogger`. Derived repositories like `OrderRepository` must supply these through `base(connection, logger)`, guaranteeing no repository exists without a valid database connection.

**Code Example:**
```csharp
namespace Microservice.Data;

public abstract class BaseRepository<TEntity> where TEntity : class
{
    protected readonly string TableName;
    protected readonly string ConnectionString;

    // Abstract class constructor enforcing invariants
    protected BaseRepository(string tableName, string connectionString)
    {
        TableName = tableName ?? throw new ArgumentNullException(nameof(tableName));
        ConnectionString = connectionString ?? throw new ArgumentNullException(nameof(connectionString));
    }

    public void Connect() => Console.WriteLine($"Connecting to {TableName} via {ConnectionString}");
}

public class CustomerRepository : BaseRepository<object>
{
    // Derived constructor chaining to base constructor
    public CustomerRepository(string connectionString) 
        : base("Customers", connectionString)
    {
    }
}

public class Program
{
    public static void Main()
    {
        var repo = new CustomerRepository("Server=sql01;Database=CRM;");
        repo.Connect();
    }
}
```
**Expected Output:**
```text
Connecting to Customers via Server=sql01;Database=CRM;
```

**Key Takeaway:**
Abstract class constructors enforce base invariants, guard required dependencies, and initialize shared state when invoked by derived class constructors.

---

### Q10. When should you use an abstract class versus an interface? Give a real-world C# example.

**Definition/Answer:**
Use an **abstract class** when:
- Creating a common conceptual base for tightly related types sharing internal state, fields, or constructor logic.
- Providing non-public members (`protected`, `internal`).
- Providing standard non-virtual template method algorithms (`Template Method Pattern`).

Use an **interface** when:
- Defining a contract for decoupled components, particularly across microservice boundaries.
- Supporting multiple inheritance of contracts.
- Defining polymorphic contracts for value types (`struct`).
- Maximizing unit testability with mock frameworks (`Moq`, `NSubstitute`).

**Real-World Example:**
In an e-commerce payment infrastructure:
- `IPaymentGateway` is the interface used by controllers and checkout services.
- `BasePaymentGateway` is an abstract class implementing `IPaymentGateway` to provide common retry logic with exponential backoff, telemetry logging, and timeout handlers. Specific payment integrations (`StripePaymentGateway`, `PayPalPaymentGateway`) inherit from this base class.

**Code Example:**
```csharp
namespace PaymentSystem;

public interface IPaymentGateway
{
    Task<bool> ChargeAsync(decimal amount, string customerId);
}

public abstract class BasePaymentGateway : IPaymentGateway
{
    protected readonly string ApiKey;

    protected BasePaymentGateway(string apiKey)
    {
        ApiKey = apiKey ?? throw new ArgumentNullException(nameof(apiKey));
    }

    // Template method providing shared telemetry and retry
    public async Task<bool> ChargeAsync(decimal amount, string customerId)
    {
        Console.WriteLine($"[Telemetry] Starting charge of {amount:C} for {customerId}");
        try
        {
            return await ExecuteChargeAsync(amount, customerId);
        }
        catch (Exception ex)
        {
            Console.WriteLine($"[Error] Payment failed: {ex.Message}");
            return false;
        }
    }

    // Specific vendor logic implemented by subclasses
    protected abstract Task<bool> ExecuteChargeAsync(decimal amount, string customerId);
}

public class StripePaymentGateway : BasePaymentGateway
{
    public StripePaymentGateway(string apiKey) : base(apiKey) { }

    protected override Task<bool> ExecuteChargeAsync(decimal amount, string customerId)
    {
        Console.WriteLine($"Executing Stripe API call using key {ApiKey[..4]}****");
        return Task.FromResult(true);
    }
}
```

**Key Takeaway:**
Pair interfaces and abstract classes together: expose interfaces to calling consumers for decoupling, and use abstract classes internally to eliminate boilerplate across implementations.

---
### Q11. What is implicit interface implementation vs explicit interface implementation?

**Definition/Answer:**
- **Implicit Interface Implementation:** The class implements the interface member with an explicit `public` modifier. The method can be invoked both through a class instance reference and through the interface reference.
- **Explicit Interface Implementation:** The class implements the member by prefixing the method name with the interface name (e.g., `void IOrderService.Process()`). The method has no access modifier (it is implicitly private to the class) and **can only be invoked via a reference to the interface**.

Key reasons to use Explicit Implementation:
1. **Name Collisions:** Resolves conflicts when a class implements two interfaces that share identical method signatures.
2. **Surface Cleanliness:** Keeps public domain APIs clean by hiding plumbing/infrastructure contracts (e.g., `ICollection<T>.IsReadOnly` on `List<T>`).
3. **Encapsulation / Invariant Protection:** Prevents callers from calling methods unless they deliberately cast to the interface.

**Real-World Example:**
An enterprise order processing service implements both `IInternalOrderProcessor` (administrative operations) and `IPublicOrderService` (customer-facing operations). Explicit implementation hides dangerous internal methods (e.g., `ForceCancelWithoutRefund`) from general callers.

**Code Example:**
```csharp
namespace ECommerce.Fulfillment;

public interface IPublicOrderService
{
    void CancelOrder(Guid orderId);
}

public interface IInternalOrderProcessor
{
    void CancelOrder(Guid orderId);
}

public class OrderService : IPublicOrderService, IInternalOrderProcessor
{
    // Implicit implementation for public service
    public void CancelOrder(Guid orderId)
    {
        Console.WriteLine($"[Public] Customer requested cancel for order {orderId}");
    }

    // Explicit implementation for internal processor (No access modifier allowed!)
    void IInternalOrderProcessor.CancelOrder(Guid orderId)
    {
        Console.WriteLine($"[Internal] Admin forced immediate cancellation for order {orderId}");
    }
}

public class Program
{
    public static void Main()
    {
        var orderService = new OrderService();
        orderService.CancelOrder(Guid.NewGuid()); // Invokes implicit public method

        // Explicit internal method is NOT visible directly on orderService:
        // orderService.IInternalOrderProcessor.CancelOrder(...) -> COMPILE ERROR

        // Must cast to interface:
        IInternalOrderProcessor internalRef = orderService;
        internalRef.CancelOrder(Guid.NewGuid());
    }
}
```
**Expected Output:**
```text
[Public] Customer requested cancel for order ...
[Internal] Admin forced immediate cancellation for order ...
```

**Key Takeaway:**
Implicit implementation exposes interface methods as part of the class's direct public API; explicit implementation restricts method access strictly through the interface reference, resolving collisions and hiding internal plumbing.

---

### Q12. What is a default interface method, and why was it introduced?

**Definition/Answer:**
Introduced in C# 8.0, **Default Interface Methods (DIM)** allow interfaces to define concrete method implementations directly within the interface declaration.

**Why it was introduced:**
1. **API Evolution / Backward Compatibility:** Allows library and SDK authors to add new methods to existing interfaces without breaking third-party implementations that already exist in the wild.
2. **Interoperability:** Enables C# to interoperate smoothly with Java (Android) and Swift APIs, which support default interface methods / traits.

**Invocation Rules:**
A default interface method can **only be called through an interface reference**. It does not become an implicit public method on an implementing class unless the class explicitly implements or re-implements it.

**Real-World Example:**
An enterprise cloud observability SDK exposes `IEnterpriseLogger`. In version 2.0, the team introduces structured tracing with `LogTrace(string traceId, string message)`. Without default implementations, thousands of microservices across the organization would fail to compile upon upgrading the NuGet package.

**Code Example:**
```csharp
namespace Observability;

public interface IEnterpriseLogger
{
    void LogInfo(string message);

    // Default Interface Method introduced in SDK v2.0
    void LogTrace(string traceId, string message)
    {
        // Fallback default implementation using existing methods
        LogInfo($"[TRACE {traceId}] {message}");
    }
}

// Legacy microservice implementer written against SDK v1.0
public class LegacyConsoleLogger : IEnterpriseLogger
{
    public void LogInfo(string message) => Console.WriteLine($"INFO: {message}");
}

public class Program
{
    public static void Main()
    {
        var logger = new LegacyConsoleLogger();
        logger.LogInfo("Service starting...");

        // COMPILE ERROR: logger.LogTrace("TX123", "Payload received");
        // Default interface methods are only accessible via interface reference:
        IEnterpriseLogger interfaceRef = logger;
        interfaceRef.LogTrace("TX123", "Payload received");
    }
}
```
**Expected Output:**
```text
INFO: Service starting...
INFO: [TRACE TX123] Payload received
```

**Key Takeaway:**
Default interface methods allow non-breaking API evolution for interfaces, accessible solely via interface references unless explicitly overridden by the implementer.

---

### Q13. Explain polymorphism in C# and its types.

**Definition/Answer:**
**Polymorphism** ("many forms") is the OOP capability that allows objects of different underlying types to be treated through a unified interface, with each type providing its own specific behavior.

In C#, polymorphism is divided into two primary categories:
1. **Compile-Time (Static) Polymorphism:** The binding of a method call to its definition happens at compile time.
   - **Method Overloading:** Multiple methods in the same class with identical names but different signatures.
   - **Operator Overloading:** Customizing operators (`+`, `-`, `==`) for user-defined types.
   - **Generics (Parametric Polymorphism):** Writing algorithms that work uniformly across types (`List<T>`).
2. **Runtime (Dynamic) Polymorphism:** The binding of a method call to its definition happens at runtime based on the actual object instance on the heap.
   - **Method Overriding:** Virtual or abstract methods in base classes overridden by derived classes (`virtual`/`override`).
   - **Interface Implementation:** Decoupled classes implementing the same interface contract.

**Real-World Example:**
A multi-carrier shipping system (`FedExProvider`, `UpsProvider`, `DhlProvider`) utilizes runtime polymorphism via `IShippingProvider` to quote rates dynamically at checkout, while compile-time overloading allows rate calculation by weight, volumetric dimensions, or pre-packed box sizes.

**Code Example:**
```csharp
namespace Shipping.Logistics;

public interface IShippingProvider
{
    decimal CalculateShipping(decimal weightKg); // Dynamic polymorphism contract
}

public class FedExProvider : IShippingProvider
{
    // Dynamic Polymorphism (Interface Dispatch)
    public decimal CalculateShipping(decimal weightKg) => 10m + (weightKg * 2.5m);

    // Static Polymorphism (Method Overloading)
    public decimal CalculateShipping(decimal weightKg, bool express) =>
        express ? CalculateShipping(weightKg) * 1.5m : CalculateShipping(weightKg);
}

public class DhlProvider : IShippingProvider
{
    public decimal CalculateShipping(decimal weightKg) => 15m + (weightKg * 2.0m);
}

public class Program
{
    public static void Main()
    {
        // Dynamic dispatch resolved at runtime:
        IShippingProvider provider = new FedExProvider();
        Console.WriteLine($"Shipping: {provider.CalculateShipping(5m):C}");

        provider = new DhlProvider();
        Console.WriteLine($"Shipping: {provider.CalculateShipping(5m):C}");
    }
}
```
**Expected Output:**
```text
Shipping: $22.50
Shipping: $25.00
```

**Key Takeaway:**
Compile-time polymorphism is resolved early by the compiler (overloading, generics); runtime polymorphism is resolved dynamically via vtables and interface dispatch tables (overriding, interfaces).

---

### Q14. Explain method overriding with a code example.

**Definition/Answer:**
**Method Overriding** is a runtime polymorphic mechanism where a subclass provides its own specific implementation of a method declared as `virtual` or `abstract` in its base class. 

Under the hood:
- The base class reserves a slot in the **Virtual Method Table (vtable)**.
- The `override` keyword in the derived class updates that vtable slot to point to the derived method's address.
- When invoked via a base class reference, the CLR performs dynamic dispatch, executing the derived implementation.

**Rules:**
- Both methods must share the same name, parameters, and accessibility.
- Starting in C# 9.0, **covariant return types** are supported (a derived method can return a more derived type than the base method).
- Methods marked `static`, `private`, or non-virtual cannot be overridden.

**Real-World Example:**
In a Core Banking platform, a base `BankAccount` class calculates standard interest. A derived `HighYieldSavingsAccount` overrides this calculation to apply tiered compound interest.

**Code Example:**
```csharp
namespace Banking.Accounts;

public class BankAccount
{
    public decimal Balance { get; protected set; }

    public BankAccount(decimal balance) => Balance = balance;

    // Virtual keyword opens the method for runtime overriding
    public virtual decimal CalculateAnnualInterest()
    {
        return Balance * 0.01m; // 1% default interest
    }
}

public class HighYieldSavingsAccount : BankAccount
{
    public HighYieldSavingsAccount(decimal balance) : base(balance) { }

    // Override keyword replaces the vtable entry
    public override decimal CalculateAnnualInterest()
    {
        return Balance >= 50_000m ? Balance * 0.05m : Balance * 0.03m;
    }
}

public class Program
{
    public static void Main()
    {
        // Base reference pointing to derived instance on heap
        BankAccount account = new HighYieldSavingsAccount(100_000m);

        // CLR invokes HighYieldSavingsAccount.CalculateAnnualInterest at runtime
        Console.WriteLine($"Calculated Interest: {account.CalculateAnnualInterest():C}");
    }
}
```
**Expected Output:**
```text
Calculated Interest: $5,000.00
```

**Key Takeaway:**
Method overriding leverages the vtable to enable dynamic runtime dispatch, ensuring the derived class logic executes even when manipulated through a base class pointer.

---

### Q15. Difference between virtual, override, and new keywords.

**Definition/Answer:**
- `virtual`: Placed in a base class method to declare that the method can be redefined by derived classes. It creates a slot in the type's virtual method table (vtable).
- `override`: Placed in a derived class method to supply a polymorphic replacement for a base `virtual` or `abstract` method. It modifies the vtable slot to point to the derived implementation.
- `new` (member modifier): Hides/shadows an inherited base member. It does **not** touch the base class's vtable slot. Instead, it creates a separate, unrelated method slot. Dispatch is determined strictly by the compile-time type of the reference variable.

**Real-World Example:**
In a Document Management system, a base class `Document` has `Print()` and `Export()`. A derived class properly overrides `Print()` but inadvertently uses `new` on `Export()`. When batch processing documents through `List<Document>`, `Print()` runs the derived logic, but `Export()` mistakenly falls back to base logic.

**Code Example:**
```csharp
namespace DocumentSystem;

public class Document
{
    public virtual void Print() => Console.WriteLine("Base Document Print");
    public virtual void Export() => Console.WriteLine("Base Document Export");
}

public class EncryptedDocument : Document
{
    // Polymorphic override: updates vtable
    public override void Print() => Console.WriteLine("Encrypted Document Secure Print");

    // Method hiding: shadows base method, does NOT update vtable
    public new void Export() => Console.WriteLine("Encrypted Document Secure Export");
}

public class Program
{
    public static void Main()
    {
        EncryptedDocument derived = new();
        Document baseRef = derived; // Reference to base class

        Console.WriteLine("--- Calling via Base Reference ---");
        baseRef.Print();  // Dispatches to EncryptedDocument.Print (Runtime polymorphic)
        baseRef.Export(); // Dispatches to Document.Export (Compile-time static binding!)

        Console.WriteLine("\n--- Calling via Derived Reference ---");
        derived.Print();  // EncryptedDocument.Print
        derived.Export(); // EncryptedDocument.Export
    }
}
```
**Expected Output:**
```text
--- Calling via Base Reference ---
Encrypted Document Secure Print
Base Document Export

--- Calling via Derived Reference ---
Encrypted Document Secure Print
Encrypted Document Secure Export
```

**Key Takeaway:**
`override` achieves true runtime polymorphism by updating the vtable; `new` merely shadows the base member at compile-time, reverting to base behavior when invoked via base references.

---

### Q16. What is method hiding? How does it differ from overriding?

**Definition/Answer:**
**Method Hiding (Shadowing)** occurs when a derived class declares a method with the exact same signature as a base class method using the `new` keyword, without participating in the base class's vtable polymorphic chain.

**Differences between Hiding and Overriding:**
| Dimension | Method Overriding (`override`) | Method Hiding (`new`) |
| :--- | :--- | :--- |
| **Binding Mechanism** | Late binding at **runtime** (via vtable). | Early binding at **compile-time**. |
| **Call Resolution** | Depends on the **actual object type** on the heap. | Depends on the **variable reference type**. |
| **Base Modifier** | Base method must be `virtual` or `abstract`. | Base method can be anything (virtual, non-virtual). |
| **Polymorphic Chain**| Extends the polymorphic chain. | Severes or bypasses the polymorphic chain. |

**Real-World Example:**
In an e-commerce catalog, a legacy base class `ProductCatalog` exposes `decimal GetTax()`. A derived `DigitalProductCatalog` uses `new` to return tax rates without VAT. If an invoicing batch job iterates over `List<ProductCatalog>`, it inadvertently charges physical VAT because hiding binds to the base reference type.

**Code Example:**
```csharp
namespace Retail;

public class BaseTaxEngine
{
    public void Calculate() => Console.WriteLine("Standard 10% Tax");
}

public class SpecialTaxEngine : BaseTaxEngine
{
    // Hiding base method
    public new void Calculate() => Console.WriteLine("Exempt 0% Tax");
}

public class Program
{
    public static void Main()
    {
        SpecialTaxEngine engine = new();
        BaseTaxEngine baseRef = engine;

        engine.Calculate();  // Prints: Exempt 0% Tax
        baseRef.Calculate(); // Prints: Standard 10% Tax (Danger: reference type dictates call)
    }
}
```
**Expected Output:**
```text
Exempt 0% Tax
Standard 10% Tax
```

**Key Takeaway:**
Method hiding relies on compile-time static binding based on the reference type; overriding relies on runtime dynamic dispatch based on the object instance.

---

### Q17. Is the return type considered in method overloading? What about ref/out overloads?

**Definition/Answer:**
1. **Return Type:**
   The return type is **never considered** in method overloading in C#. The compiler cannot unambiguously determine which overload to call when the caller ignores the return value (e.g., `CalculateTotal();`).

2. **`ref`, `out`, and `in` Modifiers:**
   - Overloading between a **by-value parameter** and a `ref`, `out`, or `in` parameter is **allowed**:
     `void Process(int x)` and `void Process(ref int x)` are valid distinct overloads.
   - However, `ref`, `out`, and `in` **cannot overload each other**! For example, `void Process(ref int x)` and `void Process(out int x)` will fail compilation with error `CS0663`. This is because at the Common Intermediate Language (CIL/IL) level, both `ref` and `out` are emitted identically as managed pointers (`int32&`).

**Real-World Example:**
In a high-throughput trading ledger, a financial calculator provides a method that calculates risk by value, and an optimized zero-allocation overload taking large structs by `ref` or `in`.

**Code Example:**
```csharp
namespace FinTech.Engine;

public class RiskCalculator
{
    // Valid: by-value parameter
    public void Evaluate(int accountId)
    {
        Console.WriteLine($"Evaluating by value: {accountId}");
    }

    // Valid: 'ref' modifier differentiates from by-value
    public void Evaluate(ref int accountId)
    {
        Console.WriteLine($"Evaluating by ref: {accountId}");
    }

    // COMPILE ERROR CS0663: Cannot define overloaded methods that differ only on ref and out
    // public void Evaluate(out int accountId) { accountId = 0; }

    // COMPILE ERROR CS0111: Cannot overload based purely on return type
    // public bool Evaluate(int accountId) => true;
}

public class Program
{
    public static void Main()
    {
        var calc = new RiskCalculator();
        int id = 42;

        calc.Evaluate(id);      // Calls by-value overload
        calc.Evaluate(ref id);  // Calls ref overload
    }
}
```
**Expected Output:**
```text
Evaluating by value: 42
Evaluating by ref: 42
```

**Key Takeaway:**
Return types cannot overload methods; `ref`/`out`/`in` can overload value parameters, but `ref` and `out` cannot overload each other because they emit the same IL signature.

---

### Q18. When and why would you use method hiding in a real application?

**Definition/Answer:**
While method hiding (`new`) should generally be avoided in new code due to polymorphism confusion, senior engineers use it in specific real-world scenarios:
1. **Upstream Third-Party / NuGet Evolution:** When an external base class introduces a new member whose name collides with a method already existing in your derived class. The `new` keyword explicitly signals to the compiler that the collision is acknowledged and intentional.
2. **Narrowing or Specializing Return Types (Historical):** Before C# 9.0 introduced Covariant Returns, developers hid methods to return a more specialized derived type without casting.
3. **Extending Legacy Frameworks:** When inheriting from legacy third-party or framework controls (e.g., WPF, WinForms) where a base method is non-virtual, but the application requires specialized behavior when consumed via the derived class.

**Real-World Example:**
A team maintains a proprietary `CustomHttpClient` derived from `System.Net.Http.HttpMessageInvoker`. A new .NET runtime release adds a non-virtual `Send()` method. Marking the custom method with `new` resolves the compile warning and preserves existing application behavior without requiring architectural refactoring.

**Code Example:**
```csharp
namespace ThirdPartySDK.Simulation;

// Imagine this is from a 3rd party NuGet package v2.0
public class ThirdPartyReportGenerator
{
    // Non-virtual method added in v2.0 update
    public string GenerateReport() => "Generic CSV Report";
}

// Our application code written in v1.0
public class ExecutivePdfReportGenerator : ThirdPartyReportGenerator
{
    // Using 'new' suppresses CS0108 warning and explicitly hides base implementation
    public new string GenerateReport() => "Specialized Executive PDF Report";
}

public class Program
{
    public static void Main()
    {
        var generator = new ExecutivePdfReportGenerator();
        Console.WriteLine(generator.GenerateReport()); // Resolves cleanly to PDF report
    }
}
```
**Expected Output:**
```text
Specialized Executive PDF Report
```

**Key Takeaway:**
Use method hiding primarily for resolving unintentional naming collisions caused by upstream library updates and adapting legacy non-virtual APIs.

---

### Q19. Can you extend a sealed class? Discuss composition, wrappers, extension methods, and inheritance restrictions.

**Definition/Answer:**
No, you **cannot extend a sealed class through inheritance**. The C# compiler strictly enforces the `sealed` modifier, preventing derived classes from inheriting it (producing error `CS0509`).

To extend the capabilities of a sealed class in production systems, seasoned developers use three architectural patterns:
1. **Composition over Inheritance ("Has-A"):** Encapsulate the sealed object as a private instance field inside a new class and delegate work to it.
2. **Decorator / Wrapper Pattern:** Wrap the sealed instance inside a class implementing a shared interface, adding cross-cutting concerns (logging, caching, telemetry).
3. **Extension Methods:** Add static methods that appear as instance methods on the sealed class using the `this` modifier.

**Real-World Example:**
`System.String` and `System.Text.StringBuilder` are `sealed` classes. You cannot create `class RichStringBuilder : StringBuilder`. Instead, enterprise libraries create extension methods (e.g., `builder.AppendFormattedLine(...)`) or create wrapper classes that implement custom formatting pipelines.

**Code Example:**
```csharp
namespace SystemExtensions;

// 1. Extension Methods approach on sealed class (e.g., string)
public static class SealedStringExtensions
{
    public static string ToMaskedCardNumber(this string cardNumber)
    {
        if (string.IsNullOrWhiteSpace(cardNumber) || cardNumber.Length < 4)
            return "****";

        return $"{new string('*', cardNumber.Length - 4)}{cardNumber[^4..]}";
    }
}

// 2. Composition / Wrapper Pattern
public sealed class LegacyCryptoService
{
    public byte[] Encrypt(byte[] raw) => raw; // Sealed third-party class
}

public class SecureVaultWrapper
{
    private readonly LegacyCryptoService _cryptoService = new(); // Composition

    public byte[] EncryptWithAudit(byte[] data, string user)
    {
        Console.WriteLine($"[Audit] User '{user}' requested encryption.");
        return _cryptoService.Encrypt(data); // Delegation
    }
}

public class Program
{
    public static void Main()
    {
        string card = "4111222233334444";
        Console.WriteLine($"Masked: {card.ToMaskedCardNumber()}");

        var vault = new SecureVaultWrapper();
        vault.EncryptWithAudit(new byte[] { 1, 2, 3 }, "Alice");
    }
}
```
**Expected Output:**
```text
Masked: ************4444
[Audit] User 'Alice' requested encryption.
```

**Key Takeaway:**
Sealed classes cannot be inherited; extend their behavior using extension methods for fluent syntax or composition and wrappers for behavioral augmentation.

---

### Q20. What are extension methods? What are their limitations and resolution rules?

**Definition/Answer:**
**Extension Methods** allow developers to add new methods to existing types without modifying the source code, creating a derived type, or recompiling the original assembly.

**Syntax Requirements:**
- Defined inside a non-nested, non-generic `static class`.
- The method must be `static`.
- The first parameter must include the `this` modifier indicating the type being extended.

**Resolution Rules & Limitations:**
1. **Instance Methods Always Win:** If an extension method has the exact same name and signature as an instance method, the compiler **always binds to the instance method**. The extension method will never execute.
2. **Namespace Sensitivity:** Extension methods must be imported into the file's scope with a `using` directive.
3. **Encapsulation Boundaries:** Extension methods cannot access `private`, `protected`, or `internal` members of the target type; they are restricted to `public` members.
4. **Compile-Time Static Binding:** Extension methods are resolved at compile time and do **not** participate in dynamic runtime polymorphic dispatch (no vtable).
5. **Null Safety:** Extension methods can be called on `null` instances without throwing a `NullReferenceException` immediately (the exception only occurs if the extension method body dereferences `this`).

**Real-World Example:**
In an HRMS application, validating whether an employee's date of birth qualifies for legal employment is repeatedly needed across multiple controllers and services. An extension method on `DateTime` simplifies this across the domain.

**Code Example:**
```csharp
namespace HRMS.Extensions;

public static class DateTimeExtensions
{
    public static bool IsAdult(this DateTime dateOfBirth, int adultAge = 18)
    {
        return dateOfBirth.AddYears(adultAge) <= DateTime.UtcNow;
    }
}

public class Person
{
    public string Name { get; set; } = string.Empty;
    public DateTime DateOfBirth { get; set; }

    // Instance method
    public void Display() => Console.WriteLine($"Person: {Name}");
}

public static class PersonExtensions
{
    // This will NEVER be called because Person.Display() instance method takes precedence!
    public static void Display(this Person person) =>
        Console.WriteLine($"Extension: {person.Name}");
}

public class Program
{
    public static void Main()
    {
        DateTime dob = DateTime.UtcNow.AddYears(-20);
        Console.WriteLine($"Is Adult: {dob.IsAdult()}");

        var person = new Person { Name = "Sarah" };
        person.Display(); // Calls instance method, NOT the extension method
    }
}
```
**Expected Output:**
```text
Is Adult: True
Person: Sarah
```

**Key Takeaway:**
Extension methods provide compile-time syntactic sugar for static utility methods; they respect encapsulation, cannot override instance methods, and bind statically at compile time.

---
### Q21. What is SOLID, and why is it useful in maintainable software?

**Definition/Answer:**
**SOLID** is a mnemonic acronym for five foundational design principles of object-oriented software engineering formulated by Robert C. Martin ("Uncle Bob"):
- **S** — **Single Responsibility Principle (SRP):** A class should have one, and only one, reason to change.
- **O** — **Open/Closed Principle (OCP):** Software entities should be open for extension, but closed for modification.
- **L** — **Liskov Substitution Principle (LSP):** Subtypes must be substitutable for their base types without altering program correctness.
- **I** — **Interface Segregation Principle (ISP):** Clients should not be forced to depend upon interfaces they do not use.
- **D** — **Dependency Inversion Principle (DIP):** High-level modules should not depend on low-level modules; both should depend on abstractions.

**Why SOLID is Crucial in Enterprise .NET Systems:**
1. **Prevents Software Rot:** Mitigates the four symptoms of bad code:
   - *Rigidity:* Difficult to change because a single change forces cascading modifications.
   - *Fragility:* Breaking unrelated parts of the system when making a change.
   - *Immobility:* Inability to reuse components because they are entangled with concrete dependencies.
   - *Viscosity:* Doing the wrong thing (hacks) is easier than doing the right architectural thing.
2. **Promotes High Cohesion & Loose Coupling:** Keeps business domains separated from infrastructure, databases, and UI frameworks.
3. **Enables Deterministic Unit Testing:** Abstractions allow seamless isolation and mocking using dependency injection containers.

**Real-World Example:**
An enterprise order processing system initially implemented as a 3,000-line `OrderManager` God class (handling validation, SQL database queries, PDF generation, Stripe payments, and SMTP emailing) broke every time an email template or tax rule was updated. Refactoring to SOLID decoupled validation, database access, payments, and messaging into isolated, testable services.

**Key Takeaway:**
SOLID principles prevent architectural decay by ensuring software remains resilient to changing requirements, loosely coupled, and testable throughout its lifecycle.

---

### Q22. Explain each SOLID principle with a C# example.

**Definition/Answer:**
A consolidated look at how all five SOLID principles work together in modern C#:

1. **SRP:** `OrderInvoiceGenerator` only generates invoices; it does not send emails or write to the database.
2. **OCP:** `IDiscountPolicy` allows adding new discount types (`VipDiscount`, `SeasonalDiscount`) without modifying existing checkout code.
3. **LSP:** `StandardCheckout` and `FastTrackCheckout` both implement `ICheckoutProcess` without throwing unexpected runtime exceptions.
4. **ISP:** Segregating `IOrderNotifier` (notification) from `IOrderAuditor` (compliance) so consumers only depend on what they need.
5. **DIP:** High-level `OrderService` depends on `IPaymentProcessor`, not a concrete `StripeClient`.

**Real-World Example:**
A FinTech payment processing engine handling multiple payment gateways and receipt dispatchers.

**Code Example:**
```csharp
namespace FinTech.SOLID;

// 1. Single Responsibility Principle (SRP): Only responsible for domain data
public record PaymentRequest(string AccountId, decimal Amount);

// 2. Open/Closed Principle (OCP): Open for new gateways via interface
public interface IPaymentGateway
{
    Task<bool> ProcessPaymentAsync(PaymentRequest request);
}

public class StripeGateway : IPaymentGateway
{
    public Task<bool> ProcessPaymentAsync(PaymentRequest request) => Task.FromResult(true);
}

public class CryptoGateway : IPaymentGateway
{
    public Task<bool> ProcessPaymentAsync(PaymentRequest request) => Task.FromResult(true);
}

// 3. Interface Segregation Principle (ISP): Split focused interfaces
public interface IReceiptNotifier
{
    Task SendReceiptAsync(string accountId, decimal amount);
}

public interface IAuditLogService
{
    Task LogAuditAsync(string message);
}

// 4. Liskov Substitution Principle (LSP): Fully substitutable implementation
public class EmailReceiptNotifier : IReceiptNotifier
{
    public Task SendReceiptAsync(string accountId, decimal amount)
    {
        Console.WriteLine($"[Email] Receipt sent to {accountId} for {amount:C}");
        return Task.CompletedTask;
    }
}

// 5. Dependency Inversion Principle (DIP): High-level service depends on abstractions
public class PaymentService
{
    private readonly IPaymentGateway _gateway;
    private readonly IReceiptNotifier _notifier;

    public PaymentService(IPaymentGateway gateway, IReceiptNotifier notifier)
    {
        _gateway = gateway;
        _notifier = notifier;
    }

    public async Task ExecuteOrderAsync(PaymentRequest request)
    {
        bool success = await _gateway.ProcessPaymentAsync(request);
        if (success)
        {
            await _notifier.SendReceiptAsync(request.AccountId, request.Amount);
        }
    }
}
```

**Key Takeaway:**
SOLID principles are not isolated rules; they reinforce each other to produce cohesive, decoupled, and highly testable architectures.

---

### Q23. Explain the Liskov Substitution Principle (LSP) with a correct and incorrect example.

**Definition/Answer:**
Formulated by Barbara Liskov in 1987:
> *"If $S$ is a subtype of $T$, then objects of type $T$ may be replaced with objects of type $S$ without altering any of the desirable properties of the program (correctness, task performed, etc.)."*

In C#, a derived class must honor the semantic contract of its base class:
1. **Preconditions cannot be strengthened** in a subtype (child cannot demand more restrictive input parameters).
2. **Postconditions cannot be weakened** in a subtype (child must guarantee at least as much as the base).
3. **Invariants must be preserved** (internal state consistency rules must remain intact).
4. **No throwing unsupported exceptions:** Methods should not throw `NotSupportedException` or `NotImplementedException` for operations supported by the base type.

**Real-World Example:**
The classic **Rectangle vs Square** problem. In mathematics, a Square is a Rectangle. In OOP, if `Square` inherits from `Rectangle` and setting `Width` silently changes `Height`, any algorithm computing `area = width * height` will fail when passed a `Square`.

**Code Example:**
```csharp
namespace Geometry.LSP;

// --- INCORRECT (LSP VIOLATION) ---
public class Rectangle
{
    public virtual int Width { get; set; }
    public virtual int Height { get; set; }

    public int GetArea() => Width * Height;
}

public class Square : Rectangle
{
    // Violates LSP: Modifying Width implicitly changes Height!
    public override int Width
    {
        set { base.Width = value; base.Height = value; }
    }

    public override int Height
    {
        set { base.Width = value; base.Height = value; }
    }
}

// Client expecting base behavior
public class AreaCalculator
{
    public static void ResizeAndVerify(Rectangle rect)
    {
        rect.Width = 5;
        rect.Height = 10;
        // Client expects Area = 5 * 10 = 50.
        // If Square is passed, rect.Height = 10 set BOTH Width and Height to 10!
        // rect.GetArea() becomes 100, violating client expectations!
        Console.WriteLine($"Expected 50, Got: {rect.GetArea()}");
    }
}

// --- CORRECT (HONORING LSP) ---
public interface IShape
{
    int GetArea();
}

public class ValidRectangle : IShape
{
    public int Width { get; }
    public int Height { get; }

    public ValidRectangle(int width, int height)
    {
        Width = width;
        Height = height;
    }

    public int GetArea() => Width * Height;
}

public class ValidSquare : IShape
{
    public int SideLength { get; }

    public ValidSquare(int sideLength) => SideLength = sideLength;

    public int GetArea() => SideLength * SideLength;
}
```
**Expected Output:**
When passing `Square` to `ResizeAndVerify`:
```text
Expected 50, Got: 100
```
*(Demonstrates how LSP violation creates subtle runtime calculation bugs).*

**Key Takeaway:**
LSP demands that derived types must honor all behavioral expectations and invariants established by the base type without unexpected side-effects or unsupported exceptions.

---

### Q24. Difference between Open/Closed Principle (OCP) and LSP.

**Definition/Answer:**
- **Open/Closed Principle (OCP):** Focuses on **system extensibility and architectural evolution**. It dictates that software artifacts (classes, modules, functions) should be open for extension (adding new functionality) but closed for modification (without altering existing tested, audited code). OCP is achieved using abstractions, interfaces, and patterns like Strategy or Decorator.
- **Liskov Substitution Principle (LSP):** Focuses on **correctness and contract fidelity within inheritance/subtyping**. It governs the rules that those extensions must follow so that subclasses remain fully substitutable for their supertypes without breaking client code.

**Summary Comparison:**
- OCP asks: *"How can I introduce new features or behaviors without touching and breaking existing source code?"*
- LSP asks: *"Does my new derived class or interface implementation behave correctly according to the rules and assumptions established by the base type?"*

**Real-World Example:**
In a logistics shipping engine:
- Adding a `DroneDeliveryProvider` class implementing `IShippingProvider` fulfills **OCP** because we did not alter the existing `CheckoutService` code.
- If `DroneDeliveryProvider.CalculateShipping()` throws `NotSupportedException` when an order contains standard parcel items, it violates **LSP** because it fails to honor the contract of `IShippingProvider`.

**Code Example:**
```csharp
namespace Logistics.Comparison;

public interface IShippingProvider
{
    decimal CalculateCost(decimal weightKg);
}

// OCP satisfied: New carrier added without modifying existing code
public class DroneShippingProvider : IShippingProvider
{
    public decimal CalculateCost(decimal weightKg)
    {
        // LSP VIOLATION: Fails contract unexpectedly for valid weight inputs
        if (weightKg > 5.0m)
            throw new NotSupportedException("Drones cannot carry packages over 5kg!");

        return 25.00m;
    }
}
```

**Key Takeaway:**
OCP tells you *where* to use abstraction to allow growth; LSP tells you *how* your subtypes must behave so they don't break consumers relying on that abstraction.

---

### Q25. Difference between LSP and Interface Segregation Principle (ISP).

**Definition/Answer:**
- **Liskov Substitution Principle (LSP):** Focuses on **behavioral consistency across supertypes and subtypes**. A subclass or implementation must faithfully fulfill the promised behavior of its abstraction without throwing unexpected exceptions, weakening postconditions, or violating base invariants.
- **Interface Segregation Principle (ISP):** Focuses on **interface size, scope, and client isolation**. Clients should not be forced to depend on methods they do not use. It advocates for small, cohesive, role-based interfaces over bloated "fat" interfaces.

**The Relationship Between Them:**
A violation of **ISP** frequently precipitates a violation of **LSP**:
When an interface is too broad ("fat"), implementing classes are forced to declare methods they do not support. To satisfy the compiler, developers write `throw new NotImplementedException();` — which directly violates **LSP** at runtime when that object is substituted.

**Real-World Example:**
In an office automation suite, a fat `IMultiFunctionPrinter` interface forces a simple `DeskjetPrinter` to implement `Fax()`, leading to a runtime crash.

**Code Example:**
```csharp
namespace OfficeAutomation;

// --- ISP VIOLATION: Fat Interface ---
public interface IMultiFunctionDevice
{
    void Print(string document);
    void Scan(string document);
    void Fax(string document);
}

// Deskjet is forced to violate LSP because of ISP violation
public class BasicDeskjet : IMultiFunctionDevice
{
    public void Print(string document) => Console.WriteLine("Printing...");
    public void Scan(string document) => throw new NotImplementedException(); // Violates LSP!
    public void Fax(string document) => throw new NotImplementedException();  // Violates LSP!
}

// --- ISP SATISFIED: Segregated Interfaces ---
public interface IPrinter { void Print(string document); }
public interface IScanner { void Scan(string document); }
public interface IFax    { void Fax(string document); }

// Clean implementation honoring both ISP and LSP
public class ModernPrinter : IPrinter
{
    public void Print(string document) => Console.WriteLine($"Printing: {document}");
}
```

**Key Takeaway:**
ISP ensures interfaces are narrow and client-centric; LSP ensures that every class implementing those interfaces adheres strictly to their behavioral contracts.

---

### Q26. How would you implement employee salary calculation by grade using the Strategy pattern?

**Definition/Answer:**
The **Strategy Pattern** defines a family of interchangeable algorithms, encapsulates each one, and makes them interchangeable at runtime. 

To implement salary calculation by employee grade:
1. Define a common strategy interface (`ISalaryCalculationStrategy`).
2. Implement specific strategies for each grade (`JuniorSalaryStrategy`, `SeniorSalaryStrategy`, `DirectorSalaryStrategy`).
3. Create a strategy resolver or register strategies in .NET's `IServiceProvider` to inject and select the appropriate calculation dynamically.

**Real-World Example:**
An enterprise HRMS payroll batch process where an employee's compensation package includes bonuses, equity options, and tax deductions calculated differently based on whether they are Junior, Senior, or Executive level.

**Code Example:**
```csharp
namespace HRMS.Payroll;

public enum EmployeeGrade { Junior, Senior, Director }

public record Employee(Guid Id, string Name, EmployeeGrade Grade, decimal BaseSalary);

// Strategy Interface
public interface ISalaryCalculationStrategy
{
    EmployeeGrade SupportedGrade { get; }
    decimal CalculateMonthlyPayout(Employee employee);
}

// Strategy 1: Junior Employee (Base salary + 5% performance bonus)
public class JuniorSalaryStrategy : ISalaryCalculationStrategy
{
    public EmployeeGrade SupportedGrade => EmployeeGrade.Junior;
    public decimal CalculateMonthlyPayout(Employee employee) =>
        employee.BaseSalary + (employee.BaseSalary * 0.05m);
}

// Strategy 2: Senior Employee (Base salary + 15% bonus + $500 tech allowance)
public class SeniorSalaryStrategy : ISalaryCalculationStrategy
{
    public EmployeeGrade SupportedGrade => EmployeeGrade.Senior;
    public decimal CalculateMonthlyPayout(Employee employee) =>
        employee.BaseSalary + (employee.BaseSalary * 0.15m) + 500m;
}

// Strategy 3: Director (Base salary + 30% executive bonus + $2000 car allowance)
public class DirectorSalaryStrategy : ISalaryCalculationStrategy
{
    public EmployeeGrade SupportedGrade => EmployeeGrade.Director;
    public decimal CalculateMonthlyPayout(Employee employee) =>
        employee.BaseSalary + (employee.BaseSalary * 0.30m) + 2000m;
}

// Context: Payroll Processor
public class PayrollProcessor
{
    private readonly Dictionary<EmployeeGrade, ISalaryCalculationStrategy> _strategies;

    public PayrollProcessor(IEnumerable<ISalaryCalculationStrategy> strategies)
    {
        _strategies = strategies.ToDictionary(s => s.SupportedGrade);
    }

    public decimal ProcessSalary(Employee employee)
    {
        if (_strategies.TryGetValue(employee.Grade, out var strategy))
        {
            return strategy.CalculateMonthlyPayout(employee);
        }

        throw new NotSupportedException($"No strategy configured for grade: {employee.Grade}");
    }
}

public class Program
{
    public static void Main()
    {
        var strategies = new ISalaryCalculationStrategy[]
        {
            new JuniorSalaryStrategy(),
            new SeniorSalaryStrategy(),
            new DirectorSalaryStrategy()
        };

        var processor = new PayrollProcessor(strategies);
        var seniorDev = new Employee(Guid.NewGuid(), "David", EmployeeGrade.Senior, 8000m);

        Console.WriteLine($"Payout for {seniorDev.Name}: {processor.ProcessSalary(seniorDev):C}");
    }
}
```
**Expected Output:**
```text
Payout for David: $9,700.00
```

**Key Takeaway:**
The Strategy pattern replaces brittle, violation-prone `switch/case` statements with open, extensible, and independently testable calculation algorithms.

---

### Q27. What are encapsulation, abstraction, inheritance, and polymorphism? How do they differ?

**Definition/Answer:**
These are the **four fundamental pillars of Object-Oriented Programming (OOP)**:
1. **Encapsulation:** Bundles data (state) and methods (behavior) within a single unit (`class`) while restricting direct external access to internal state using access modifiers (`private`, `protected`). It enforces valid state through boundaries.
2. **Abstraction:** Exposes only the essential features of an object while hiding internal complexities and background mechanics from the caller (e.g., using `interfaces` or `abstract classes`).
3. **Inheritance:** Enables a new class (`derived`) to acquire properties and behaviors from an existing class (`base`), modeling an "Is-A" hierarchy and promoting code reuse.
4. **Polymorphism:** Allows objects of different types to be treated through a uniform interface, with each object reacting according to its specific implementation (compile-time overloading or runtime overriding).

**Key Differences:**
- **Encapsulation vs Abstraction:** Encapsulation is *information hiding* (preventing unauthorized state tampering); Abstraction is *complexity hiding* (focusing on what an object does rather than how).
- **Inheritance vs Polymorphism:** Inheritance is the structural mechanism for sharing code; Polymorphism is the behavioral mechanism for executing varied logic through a shared contract.

**Real-World Example:**
In an Automotive Telematics system:
- Encapsulation: The `Engine` class keeps its cylinder pressure `private`, exposing only `Start()` and `Accelerate()`.
- Abstraction: The driver uses the `IDriveable` interface (steering wheel, brake pedal) without knowing whether the car is electric, hybrid, or combustion.
- Inheritance: `TeslaModelS` inherits from `BaseElectricVehicle`.
- Polymorphism: Calling `vehicle.Accelerate()` responds with silent battery propulsion on an EV and fuel combustion on a petrol sedan.

**Code Example:**
```csharp
namespace Automotive;

// Abstraction
public interface IVehicle
{
    void Accelerate(); // Exposes what, hides how
}

// Encapsulation
public abstract class BaseVehicle : IVehicle
{
    private int _speed; // Encapsulated private state

    public int Speed => _speed;

    protected void SetSpeed(int speed)
    {
        if (speed >= 0) _speed = speed; // Invariant protection
    }

    public abstract void Accelerate(); // Polymorphic hook
}

// Inheritance & Polymorphism
public class ElectricCar : BaseVehicle
{
    public override void Accelerate()
    {
        SetSpeed(Speed + 15);
        Console.WriteLine($"EV silent acceleration. Speed: {Speed} km/h");
    }
}
```

**Key Takeaway:**
Encapsulation protects internal state; abstraction hides external complexity; inheritance shares structural hierarchy; polymorphism provides dynamic behavioral versatility.

---

### Q28. Association vs aggregation vs composition: explain with examples.

**Definition/Answer:**
These three terms define the strength of relationships between collaborating objects:

1. **Association ("Uses-A"):**
   - The weakest relationship.
   - Objects are aware of each other and interact, but their lifetimes are completely independent.
   - Example: A `Doctor` and a `Patient`. A doctor treats a patient; neither owns the other. If the doctor leaves, the patient still exists.

2. **Aggregation ("Has-A" - Weak Ownership):**
   - A specialized whole/part relationship.
   - The container object has child objects, but the child objects can exist independently outside the container.
   - Example: A `Department` and a `Teacher`. If the department is dissolved, the teachers continue to exist and can move to another department.

3. **Composition ("Part-Of" - Strong Ownership):**
   - The strongest relationship.
   - The container owns the child, and the child's lifetime is bound to the parent's lifecycle.
   - If the parent object is destroyed or deleted, the child objects are destroyed with it.
   - Example: An `Order` and its `OrderLineItems`. An order line item cannot exist without its parent order.

**Real-World Example:**
An enterprise E-Commerce architecture:
- `Order` $\rightarrow$ `OrderLineItem` (Composition: deleting the order cascades deletion of line items).
- `Order` $\rightarrow$ `Customer` (Association: order references customer ID; customer exists independently).
- `Category` $\rightarrow$ `Product` (Aggregation: deleting a category does not delete the physical products).

**Code Example:**
```csharp
namespace Retail.Relationships;

// 1. Composition: Order owns OrderLineItem completely
public class OrderLineItem
{
    public string Sku { get; }
    public decimal Price { get; }

    internal OrderLineItem(string sku, decimal price) // Restricted creation
    {
        Sku = sku;
        Price = price;
    }
}

public class Order
{
    private readonly List<OrderLineItem> _items = new();

    public void AddItem(string sku, decimal price)
    {
        // Line items are created, managed, and destroyed strictly with the Order
        _items.Add(new OrderLineItem(sku, price));
    }
}

// 2. Aggregation: Department has Teachers, but Teachers exist independently
public class Teacher
{
    public string Name { get; init; } = string.Empty;
}

public class Department
{
    public string Name { get; init; } = string.Empty;
    public List<Teacher> Faculty { get; set; } = new(); // Injected externally
}

// 3. Association: Doctor uses Patient
public class Doctor
{
    public void PrescribeMedication(Patient patient, string medication)
    {
        Console.WriteLine($"Dr. prescribed {medication} to patient {patient.Name}");
    }
}

public class Patient
{
    public string Name { get; init; } = string.Empty;
}
```

**Key Takeaway:**
Association represents independent peer communication; aggregation represents loose container containment; composition represents strict lifecycle co-dependence.

---

### Q29. Overloading vs overriding vs hiding: compare compile-time and runtime behavior.

**Definition/Answer:**
A side-by-side technical comparison of compile-time and runtime dispatch mechanics:

| Attribute | Method Overloading | Method Overriding | Method Hiding (`new`) |
| :--- | :--- | :--- | :--- |
| **Declaration Scope** | Same class or derived class | Must be across inheritance (Base $\rightarrow$ Derived) | Must be across inheritance (Base $\rightarrow$ Derived) |
| **Signature** | Must differ by parameters | Must be identical | Must be identical |
| **Base Modifier** | None required | Must be `virtual`, `abstract`, or `override` | Any modifier |
| **Derived Modifier** | None | Must use `override` | Uses `new` |
| **Binding Mechanism**| **Compile-time** (Static binding) | **Runtime** (Dynamic vtable dispatch) | **Compile-time** (Static binding) |
| **Resolution Target**| Determined by argument types at compile time | Determined by the **actual instance type** on heap | Determined by the **declared reference type** |
| **Polymorphism Type**| Static polymorphism | Dynamic polymorphism | Static / Pseudo polymorphism |

**Real-World Example:**
A payment terminal driver where overloading adjusts formats, overriding specializes the device communication protocol, and hiding is accidentally used on an audit flush method.

**Code Example:**
```csharp
namespace DispatchComparison;

public class BaseTerminal
{
    public void Process() => Console.WriteLine("Base: Normal Process (Non-virtual)");
    public virtual void Authorize() => Console.WriteLine("Base: Standard Auth (Virtual)");
}

public class SmartTerminal : BaseTerminal
{
    // 1. Method Overload (Different signature, compile-time)
    public void Process(string pin) => Console.WriteLine($"Smart: Process with PIN {pin}");

    // 2. Method Hiding (Same signature, compile-time reference binding)
    public new void Process() => Console.WriteLine("Smart: Hidden Process (new)");

    // 3. Method Overriding (Same signature, runtime dynamic binding)
    public override void Authorize() => Console.WriteLine("Smart: Biometric Auth (override)");
}

public class Program
{
    public static void Main()
    {
        SmartTerminal smart = new();
        BaseTerminal baseRef = smart;

        Console.WriteLine("--- Via Base Reference ---");
        baseRef.Process();   // Prints Base: Normal Process (Hiding binds to reference type)
        baseRef.Authorize(); // Prints Smart: Biometric Auth (Overriding invokes runtime type)

        Console.WriteLine("\n--- Via Derived Reference ---");
        smart.Process();     // Prints Smart: Hidden Process
        smart.Process("1234"); // Prints Smart: Process with PIN 1234 (Overload)
    }
}
```
**Expected Output:**
```text
--- Via Base Reference ---
Base: Normal Process (Non-virtual)
Smart: Biometric Auth (override)

--- Via Derived Reference ---
Smart: Hidden Process (new)
Smart: Process with PIN 1234
```

**Key Takeaway:**
Overloading adds parameter variations at compile-time; overriding updates the runtime vtable for polymorphic dispatch; hiding shadows base methods based purely on compile-time reference types.

---

### Q30. Can constructors, static methods, private methods, and properties be overridden?

**Definition/Answer:**
Here is the precise language specification breakdown for each member type in C#:

1. **Constructors:** **NO.**
   Constructors are not inherited by derived classes. Each class defines its own constructors. A derived constructor can *invoke* a base constructor using `base(...)`, but it cannot override it.
2. **Static Methods:** **NO.**
   Static methods belong to the type itself, not an object instance. They are resolved statically at compile time and do not have an entry in an object's Virtual Method Table (vtable). (They can be shadowed using `new`, but never overridden).
3. **Private Methods:** **NO.**
   Private methods are not visible to derived classes. A method cannot be declared with both `virtual` and `private` (attempting this produces compile error `CS0621: virtual methods cannot be private`).
4. **Properties:** **YES.**
   In C#, properties are syntactic sugar for accessor methods (`get_Prop()` and `set_Prop()`). Properties can be marked with `virtual`, `abstract`, or `override`.

**Real-World Example:**
In a multi-tenant SaaS accounting platform, a base `TenantAccount` defines a virtual property `DailyTransferLimit` that is overridden in a `PremiumTenantAccount`, while its static factory constructor and private hashing methods remain locked.

**Code Example:**
```csharp
namespace SaaS.Accounting;

public class TenantAccount
{
    // Properties CAN be overridden
    public virtual decimal DailyTransferLimit => 5_000m;

    // Constructors CANNOT be overridden (only chained)
    public TenantAccount() { }

    // Static methods CANNOT be overridden
    public static void ShowPlatformNotice() => Console.WriteLine("Platform Notice");

    // Private methods CANNOT be overridden
    private void EncryptLedger() => Console.WriteLine("Encrypting...");
}

public class PremiumTenantAccount : TenantAccount
{
    // Valid: Overriding virtual property
    public override decimal DailyTransferLimit => 100_000m;

    // Derived constructor chains to base
    public PremiumTenantAccount() : base() { }

    // Static method can only be HIDDEN using 'new', NOT overridden
    public new static void ShowPlatformNotice() => Console.WriteLine("Premium Notice");
}

public class Program
{
    public static void Main()
    {
        TenantAccount account = new PremiumTenantAccount();
        Console.WriteLine($"Limit: {account.DailyTransferLimit:C}");
    }
}
```
**Expected Output:**
```text
Limit: $100,000.00
```

**Key Takeaway:**
In C#, only instance members visible to derived classes (such as instance methods, properties, indexers, and events) can be virtual and overridden; constructors, static methods, and private members cannot.

---
### Q31. Can an interface inherit another interface? Can an abstract class implement multiple interfaces?

**Definition/Answer:**
1. **Can an interface inherit another interface?**
   **YES.** In C#, an interface can inherit from one or multiple interfaces. When an interface inherits another, any type that implements the derived interface is obligated to implement all members declared across the entire interface hierarchy.
2. **Can an abstract class implement multiple interfaces?**
   **YES.** While C# restricts classes to single inheritance (a class can have at most one base class), any class—abstract or concrete—can implement **zero, one, or multiple interfaces**. An abstract class can either implement the interface methods directly (concretely or virtually) or leave them unimplemented by declaring them as `abstract` methods for subclasses to fulfill.

**Real-World Example:**
In a cloud architecture, an `IAuditRepository<T>` inherits both `IReadOnlyRepository<T>` and `IWriteOnlyRepository<T>`. An `AbstractSqlRepository<T>` implements `IAuditRepository<T>`, `IDisposable`, and `IAsyncDisposable`.

**Code Example:**
```csharp
namespace Enterprise.Data;

public interface IReadOnlyRepository<T>
{
    Task<T?> GetByIdAsync(Guid id);
}

public interface IWriteOnlyRepository<T>
{
    Task AddAsync(T entity);
}

// Interface inheriting multiple interfaces
public interface IAuditRepository<T> : IReadOnlyRepository<T>, IWriteOnlyRepository<T>
{
    Task LogAuditTrailAsync(Guid entityId, string action);
}

// Abstract class implementing multiple interfaces
public abstract class AbstractSqlRepository<T> : IAuditRepository<T>, IAsyncDisposable
{
    // Concrete implementation of interface member
    public abstract Task<T?> GetByIdAsync(Guid id);
    public abstract Task AddAsync(T entity);

    // Default shared audit behavior
    public virtual async Task LogAuditTrailAsync(Guid entityId, string action)
    {
        Console.WriteLine($"[Audit] Entity {entityId}: Action {action}");
        await Task.CompletedTask;
    }

    // Implementing IAsyncDisposable
    public virtual ValueTask DisposeAsync()
    {
        Console.WriteLine("Cleaning up DB connections asynchronously.");
        return ValueTask.CompletedTask;
    }
}
```

**Key Takeaway:**
C# interfaces support multiple inheritance from other interfaces, and abstract classes can implement multiple interfaces, either providing concrete/virtual implementations or delegating them as abstract hooks to child classes.

---

### Q32. Can an interface contain fields, constructors, or static members? Explain modern C# features and limitations.

**Definition/Answer:**
Here is the precise status of interface members in modern C# (.NET 6+ / C# 10 and C# 11+):

1. **Instance Fields:** **NO.**
   Interfaces **cannot** declare instance fields (e.g., `private int _counter;` is forbidden). Interfaces cannot manage object instance state.
2. **Instance Constructors:** **NO.**
   Interfaces cannot have instance constructors because interfaces are abstract contracts that cannot be instantiated directly via `new`.
3. **Static Members (Allowed since C# 8.0):**
   - **Static fields:** Allowed (e.g., `public static readonly int DefaultTimeoutSeconds = 30;`).
   - **Static methods and properties:** Allowed. Useful for helper logic or fallback implementations.
   - **Static constructors:** Allowed to initialize static interface fields.
4. **Static Abstract Members (Introduced in C# 11.0):**
   - Interfaces can declare `static abstract` or `static virtual` methods, properties, and operators.
   - This breakthrough feature enables **Generic Math** (e.g., `INumber<T>`) and static factory abstractions where generic algorithms can invoke operators (`+`, `-`) or static factory methods (`T.Create(...)`) on generic type parameters without reflection!

**Real-World Example:**
A high-performance financial calculation pipeline utilizing C# 11 Generic Math to calculate compound interest over any numeric type (`decimal`, `double`, `Half`).

**Code Example:**
```csharp
namespace FinTech.GenericMath;

// Modern C# 11: Interface with static members and static abstract factory
public interface IMonetaryAmount<TSelf> where TSelf : IMonetaryAmount<TSelf>
{
    decimal Value { get; }
    string Currency { get; }

    // Static Field in interface (C# 8+)
    public static readonly string DefaultCurrency = "USD";

    // Static Abstract Factory method (C# 11+)
    static abstract TSelf Create(decimal value, string currency);

    // Static Abstract Operator (C# 11+)
    static abstract TSelf operator +(TSelf left, TSelf right);
}

public record UsdAmount(decimal Value, string Currency) : IMonetaryAmount<UsdAmount>
{
    public static UsdAmount Create(decimal value, string currency) => new(value, currency);

    public static UsdAmount operator +(UsdAmount left, UsdAmount right)
    {
        if (left.Currency != right.Currency) throw excitingInvalidOperation();
        return new UsdAmount(left.Value + right.Value, left.Currency);
    }

    private static InvalidOperationException excitingInvalidOperation() =>
        new("Currency mismatch in addition.");
}

public class Program
{
    // Generic method relying on static abstract contract
    public static T AddValues<T>(T a, T b) where T : IMonetaryAmount<T> => a + b;

    public static void Main()
    {
        var m1 = UsdAmount.Create(150.50m, "USD");
        var m2 = UsdAmount.Create(49.50m, "USD");
        var result = AddValues(m1, m2);

        Console.WriteLine($"Result: {result.Value} {result.Currency}");
    }
}
```
**Expected Output:**
```text
Result: 200.00 USD
```

**Key Takeaway:**
Interfaces cannot contain instance fields or constructors, but modern C# supports static fields, static methods, and C# 11 static abstract members for generic math and factories.

---

### Q33. What is dependency inversion, and how does it differ from dependency injection?

**Definition/Answer:**
- **Dependency Inversion Principle (DIP):** An architectural **design principle** (the 'D' in SOLID). It states:
  1. *High-level modules should not depend on low-level modules. Both should depend on abstractions (interfaces or abstract classes).*
  2. *Abstractions should not depend on details. Details should depend on abstractions.*
- **Dependency Injection (DI):** A software **design pattern / implementation technique** used to realize Inversion of Control (IoC). Instead of an object constructing its own dependencies with `new`, the dependencies are passed (injected) into it externally (typically via constructor injection).

**Core Difference:**
- **DIP** is the high-level **architectural philosophy / goal** (decoupling high-level policy from low-level plumbing).
- **DI** is the concrete **plumbing mechanism / tool** used to supply dependencies fulfilling that philosophy.

**Real-World Example:**
In an e-commerce platform:
- DIP dictates that the high-level `CheckoutService` must not depend directly on low-level `TwilioSmsClient` or `SendGridMailClient`; both must depend on an abstraction like `INotificationSender`.
- DI is configuring ASP.NET Core's `IServiceCollection` (`builder.Services.AddTransient<INotificationSender, TwilioSmsClient>()`) and injecting `INotificationSender` through the constructor of `CheckoutService`.

**Code Example:**
```csharp
namespace ECommerce.Decoupling;

// --- THE ABSTRACTION (Fulfills DIP) ---
public interface INotificationSender
{
    Task SendNotificationAsync(string recipient, string message);
}

// --- LOW-LEVEL MODULE (Detail) ---
public class SendGridEmailSender : INotificationSender
{
    public Task SendNotificationAsync(string recipient, string message)
    {
        Console.WriteLine($"[SendGrid] Sending Email to {recipient}: {message}");
        return Task.CompletedTask;
    }
}

// --- HIGH-LEVEL MODULE (Policy) ---
public class CheckoutService
{
    private readonly INotificationSender _notifier;

    // DEPENDENCY INJECTION via Constructor
    public CheckoutService(INotificationSender notifier)
    {
        _notifier = notifier ?? throw new ArgumentNullException(nameof(notifier));
    }

    public async Task CompleteCheckoutAsync(string customerEmail, decimal total)
    {
        // High-level business logic
        Console.WriteLine($"Order completed for {total:C}");
        await _notifier.SendNotificationAsync(customerEmail, $"Receipt for {total:C}");
    }
}
```

**Key Takeaway:**
DIP is the architectural rule mandating reliance on abstractions; DI is the practical technique of providing those abstractions at runtime.

---

### Q34. What is the difference between a tightly coupled and a loosely coupled design?

**Definition/Answer:**
| Dimension | Tightly Coupled Design | Loosely Coupled Design |
| :--- | :--- | :--- |
| **Instantiation** | Uses `new ConcreteClass()` directly inside business logic | Injected via abstractions (`interfaces`, `abstract classes`) |
| **Change Impact** | Modifying a low-level dependency ripples breaking changes into consumers | Internal changes to dependencies are hidden behind contracts |
| **Unit Testing** | Extremely difficult; cannot isolate units without real DBs or APIs | Trivial; dependencies can be mocked using `NSubstitute` or `Moq` |
| **Extensibility** | Violates OCP; requires modifying existing classes to swap behavior | Satisfies OCP; new implementations can be plugged in via DI |
| **Component Lifetime**| Lifetimes are hardwired together | Managed centrally by an IoC Container |

**Real-World Example:**
A payment checkout system:
- **Tightly Coupled:** `OrderController` calls `new SqlServerDatabase()` and `new PayPalSdk()`. When transitioning to Azure SQL and Stripe, the controller must be rewritten, breaking regression tests.
- **Loosely Coupled:** `OrderController` receives `IOrderRepository` and `IPaymentGateway` via constructor injection. Swapping PayPal for Stripe involves registering a new service in `Program.cs` without changing a line of business logic.

**Code Example:**
```csharp
namespace CouplingDemonstration;

// --- TIGHTLY COUPLED (Rigid, un-mockable) ---
public class TightOrderService
{
    private readonly PayPalClient _payPal = new(); // Hardcoded concrete dependency

    public void Checkout(decimal amount) => _payPal.ChargeCreditCard(amount);
}
public class PayPalClient { public void ChargeCreditCard(decimal a) => Console.WriteLine("PayPal Charge"); }

// --- LOOSELY COUPLED (Flexible, testable) ---
public interface IPaymentProvider { void Charge(decimal amount); }

public class StripePaymentProvider : IPaymentProvider
{
    public void Charge(decimal amount) => Console.WriteLine($"Stripe charged {amount:C}");
}

public class LooseOrderService
{
    private readonly IPaymentProvider _provider;

    public LooseOrderService(IPaymentProvider provider) => _provider = provider;

    public void Checkout(decimal amount) => _provider.Charge(amount);
}
```

**Key Takeaway:**
Tightly coupled systems bind directly to implementation details, causing rigidity; loosely coupled systems rely on abstractions, facilitating testability and evolutionary agility.

---

### Q35. What is the difference between an immutable object and a read-only reference?

**Definition/Answer:**
- **Immutable Object:** The state of the object itself **can never be changed by anyone** once it is constructed on the managed heap. Every property and field is permanently read-only. Any operation that appears to mutate the object returns an entirely new instance.
  - Examples: `System.String`, C# `record` with `init`-only properties, `ImmutableArray<T>`, `ReadOnlyCollection<T>` when backing store is frozen.
- **Read-Only Reference:** A restricted **lens or view** through which the current consumer cannot mutate the target object, but the underlying object **may still be modified by another party** holding a mutable reference.
  - Examples: `IReadOnlyList<T>` (casting a `List<T>`), `ReadOnlySpan<T>`, or `in` parameter (`ref readonly`).

**Real-World Example:**
In a FinTech trading exchange:
- An `ExecutedTrade` is an **immutable record**; once saved, neither the engine nor auditors can alter its price or timestamp.
- A trader's `Portfolio` exposes `IReadOnlyList<StockPosition>` to the UI dashboard. The UI cannot invoke `.Add()` or `.Clear()`, but when the background trade engine updates its private `List<StockPosition>`, the UI immediately sees the newly added positions.

**Code Example:**
```csharp
namespace Financial.Ledger;

using System.Collections.Immutable;

public record ImmutableTrade(string Symbol, decimal Price, DateTime ExecutedAtUtc);

public class PortfolioManager
{
    private readonly List<string> _positions = new();

    // Read-only reference: consumer cannot modify, but underlying list can mutate!
    public IReadOnlyList<string> Positions => _positions;

    public void AddPosition(string ticker) => _positions.Add(ticker);
}

public class Program
{
    public static void Main()
    {
        var manager = new PortfolioManager();
        IReadOnlyList<string> view = manager.Positions;

        Console.WriteLine($"Count before: {view.Count}"); // 0

        // External consumer cannot do: view.Add("MSFT") -> COMPILE ERROR

        // Underlying object changes state:
        manager.AddPosition("MSFT");
        Console.WriteLine($"Count after background mutation: {view.Count}"); // 1!

        // Truly Immutable: ImmutableArray cannot change under ANY circumstances
        var immutable = ImmutableArray.Create("AAPL", "GOOGL");
        var updated = immutable.Add("NVDA"); // Returns new array; original remains untouched
        Console.WriteLine($"Original Immutable count: {immutable.Length}, New: {updated.Length}");
    }
}
```
**Expected Output:**
```text
Count before: 0
Count after background mutation: 1
Original Immutable count: 2, New: 3
```

**Key Takeaway:**
Immutable objects guarantee that their state can never change anywhere in memory; read-only references merely restrict mutation through that specific reference while the underlying object may still mutate.

---

### Q36. What are covariance and contravariance in C#? Explain in/out generic variance.

**Definition/Answer:**
**Variance** refers to how subtyping between more complex types (e.g., `IEnumerable<T>`, `Action<T>`) relates to subtyping between their underlying component types.

1. **Covariance (`out T`):**
   - Enables using a **more derived** (more specific) type than originally specified.
   - Preserves assignment compatibility: If `Dog` is an `Animal`, then `IEnumerable<Dog>` is an `IEnumerable<Animal>`.
   - **Restriction:** `T` can only be in **output / return positions** (method returns, get-only properties).
   - Examples: `IEnumerable<out T>`, `IReadOnlyList<out T>`, `Func<out TResult>`.
2. **Contravariance (`in T`):**
   - Enables using a **less derived** (more generic / base) type than originally specified.
   - Reverses assignment compatibility: If `Dog` is an `Animal`, then an `Action<Animal>` can be assigned to an `Action<Dog>` (because an action capable of handling *any* animal can safely handle a dog).
   - **Restriction:** `T` can only be in **input / parameter positions** (method parameters).
   - Examples: `Action<in T>`, `IComparable<in T>`, `IComparer<in T>`.
3. **Invariance:**
   - Requires exact type matching. `List<T>` is invariant: `List<Dog>` cannot be assigned to `List<Animal>`.

**Real-World Example:**
In an HRMS application, `Manager` derives from `Employee`. A payroll report reading employee summaries leverages covariance (`IEnumerable<Employee>`), while an audit sorting routine configured to compare any `Employee` can sort a list of `Manager` objects via contravariance (`IComparer<Manager>`).

**Code Example:**
```csharp
namespace HRMS.Variance;

public class Employee { public string Name { get; init; } = ""; }
public class Manager : Employee { public decimal Budget { get; init; } }

public class Program
{
    public static void Main()
    {
        // 1. COVARIANCE (out T): Derived -> Base assignment
        List<Manager> managers = new() { new Manager { Name = "Alice", Budget = 50000m } };
        
        // IEnumerable<out T> is covariant:
        IEnumerable<Employee> employees = managers;
        foreach (var emp in employees)
        {
            Console.WriteLine($"Employee: {emp.Name}");
        }

        // 2. CONTRAVARIANCE (in T): Base -> Derived assignment
        Action<Employee> logEmployee = emp => Console.WriteLine($"[Audit] Processed: {emp.Name}");

        // Action<in T> is contravariant: Action<Employee> assigned to Action<Manager>
        Action<Manager> logManager = logEmployee;
        logManager(new Manager { Name = "Bob", Budget = 75000m });
    }
}
```
**Expected Output:**
```text
Employee: Alice
[Audit] Processed: Bob
```

**Key Takeaway:**
Covariance (`out`) allows reading more derived types out of an abstraction; Contravariance (`in`) allows passing less derived types into an abstraction.

---

### Q37. What is the difference between a record, class, and struct when modelling domain objects?

**Definition/Answer:**
A strategic technical comparison when designing Domain-Driven Design (DDD) domain models:

| Feature | `class` | `struct` / `readonly struct` | `record class` / `record struct` |
| :--- | :--- | :--- | :--- |
| **Type Category** | Reference Type (Heap allocated) | Value Type (Stack or inline) | Reference Type (`record`) or Value Type (`record struct`) |
| **Equality Semantics**| **Reference Equality** (Compares memory addresses by default) | **Value Equality** (Reflection-based unless overridden) | **Value Equality** (Synthesized fast compiler-generated equality) |
| **Immutability** | Mutable by default | Mutable unless marked `readonly` | Encouraged immutable via positional records & `init` properties |
| **Inheritance** | Single class inheritance | No inheritance (only interfaces) | Record classes inherit record classes; record structs do not |
| **Mutation Syntax** | Manual modification or cloning | Direct mutation or copy | Non-destructive mutation using `with` expressions |
| **DDD Role** | **Entities** (Objects defined by unique Identity/ID, e.g., `Order`) | **Performance Micro-Types** (<16 bytes, e.g., `Coordinate`, `MoneyId`) | **Value Objects & DTOs** (Objects defined strictly by their attributes, e.g., `Address`, `Money`) |

**Real-World Example:**
In a Banking system:
- `Account` is a **class** because two bank accounts with the identical balance are distinct entities with their own unique Account Number identity and lifecycle state transitions.
- `Money` is a **record** because $100 USD is indistinguishable from any other $100 USD; value equality and non-destructive `with` expressions match financial domain semantics.
- `TransactionVector` is a **readonly struct** because high-throughput processing creates millions of transient vectors that must not burden the Garbage Collector.

**Code Example:**
```csharp
namespace Banking.DomainModels;

// 1. DDD Entity: class with identity
public class BankAccount
{
    public Guid Id { get; }
    public decimal Balance { get; private set; }

    public BankAccount(Guid id, decimal balance) => (Id, Balance) = (id, balance);
}

// 2. DDD Value Object: record with value equality and 'with' expressions
public record Money(decimal Amount, string Currency);

// 3. High-Performance value type: readonly struct
public readonly struct GeoLocation
{
    public double Latitude { get; }
    public double Longitude { get; }

    public GeoLocation(double lat, double lon) => (Latitude, Longitude) = (lat, lon);
}

public class Program
{
    public static void Main()
    {
        // Value equality in records:
        var m1 = new Money(100m, "USD");
        var m2 = new Money(100m, "USD");
        Console.WriteLine($"Records Equal: {m1 == m2}"); // True! (Value equality)

        // Non-destructive mutation with 'with':
        var m3 = m1 with { Amount = 150m };
        Console.WriteLine($"Mutated Money: {m3.Amount} {m3.Currency}");

        // Reference equality in classes:
        var a1 = new BankAccount(Guid.NewGuid(), 100m);
        var a2 = new BankAccount(a1.Id, 100m);
        Console.WriteLine($"Classes Equal: {a1 == a2}"); // False! (Reference equality)
    }
}
```
**Expected Output:**
```text
Records Equal: True
Mutated Money: 150 USD
Classes Equal: False
```

**Key Takeaway:**
Use `class` for DDD Entities defined by mutable identity; use `record` for DDD Value Objects, Events, and DTOs defined by value equality; use `struct` for small, short-lived, high-frequency allocations.

---

### Q38. When can inheritance violate SOLID principles, and when is composition preferable?

**Definition/Answer:**
While inheritance is a foundational OOP mechanism, overusing it or using it purely for code reuse (rather than genuine polymorphic subtyping) leads to severe architectural anti-patterns:

1. **How Inheritance Violates SOLID:**
   - **SRP Violation:** Base classes tend to accumulate disparate cross-cutting logic (persistence, logging, validation) that gets forced upon all subclasses.
   - **OCP & Fragile Base Class Problem:** Changing an internal method in a base class unexpectedly breaks assumptions or overrides in derived classes without any compiler warnings.
   - **LSP Violation:** Derived classes frequently inherit operations they cannot support, forcing developers to throw `NotSupportedException` (e.g., `ReadOnlySqlStream` inheriting from `Stream.Write()`).
   - **ISP Violation:** Derived classes inherit the entire public surface of the base class, exposing methods that callers of the derived class should never see.

2. **When Composition is Preferable ("Favor composition over inheritance"):**
   - **"Has-A" instead of "Is-A":** When you need functionality from another class, inject it as a private dependency rather than inheriting it.
   - **Runtime Swappability:** Composition allows swapping behaviors dynamically at runtime (e.g., Strategy pattern). Inheritance locks behavior in at compile time.
   - **Encapsulation Protection:** Composition treats collaborating objects as black boxes through interfaces, eliminating fragile base class coupling.

3. **When Inheritance IS Appropriate:**
   - When modeling a true, permanent "Is-A" conceptual hierarchy where derived types strictly honor all behavioral contracts and invariants of the base (e.g., Framework abstractions like `ControllerBase` or specialized WPF controls).

**Real-World Example:**
In an HRMS system, an engineer creates a `BaseEmployee` with `AccruePaidTimeOff()` and `ContributeTo401k()`. When business requirements introduce `ContractorWorker`, making it inherit from `BaseEmployee` violates LSP and ISP because contractors are legally barred from company benefits. Refactoring to composition with `IBenefitsCalculator` solves the problem cleanly.

**Code Example:**
```csharp
namespace HRMS.ArchitecturalRefactor;

// --- INHERITANCE VIOLATION (Fragile & violates LSP) ---
public class BaseEmployee
{
    public virtual void AccruePaidTimeOff() => Console.WriteLine("Accruing 1.5 vacation days.");
}

public class Contractor : BaseEmployee
{
    public override void AccruePaidTimeOff() =>
        throw new NotSupportedException("Contractors do not accrue PTO!"); // Violates LSP!
}

// --- REFACTORED VIA COMPOSITION (Flexible & SOLID compliant) ---
public interface IPaidTimeOffPolicy
{
    void AccrueTimeOff();
}

public class StandardPtoPolicy : IPaidTimeOffPolicy
{
    public void AccrueTimeOff() => Console.WriteLine("Accruing 1.5 vacation days.");
}

public class NoPtoPolicy : IPaidTimeOffPolicy
{
    public void AccrueTimeOff() => Console.WriteLine("No vacation accrual for this role.");
}

// Composition: Worker HAS-A PtoPolicy rather than IS-A BaseEmployee
public class Worker
{
    public string Name { get; }
    private readonly IPaidTimeOffPolicy _ptoPolicy;

    public Worker(string Name, IPaidTimeOffPolicy ptoPolicy)
    {
        this.Name = Name;
        _ptoPolicy = ptoPolicy;
    }

    public void ProcessMonthlyBenefits() => _ptoPolicy.AccrueTimeOff();
}

public class Program
{
    public static void Main()
    {
        var fullTime = new Worker("Alice", new StandardPtoPolicy());
        var contractor = new Worker("Bob", new NoPtoPolicy());

        Console.Write("FullTime: ");
        fullTime.ProcessMonthlyBenefits();

        Console.Write("Contractor: ");
        contractor.ProcessMonthlyBenefits();
    }
}
```
**Expected Output:**
```text
FullTime: Accruing 1.5 vacation days.
Contractor: No vacation accrual for this role.
```

**Key Takeaway:**
Favor composition over inheritance: inheritance couples classes across the fragile base class boundary and frequently violates LSP; composition isolates responsibilities, enforces boundaries, and enables runtime flexibility.
