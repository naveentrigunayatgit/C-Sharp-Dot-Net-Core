# Part 1C: OOP and SOLID Principles — Coding & Design Interview Guide

> **Author:** Senior C# Developer & Solutions Architect (7+ Years Experience)  
> **Target Audience:** Mid-to-Senior .NET Engineers, Tech Leads, and Interview Candidates  
> **Tech Stack:** C# 10+, .NET 6 / 7 / 8  

---

## Executive Overview

In senior-level C# technical interviews, theoretical definitions of Object-Oriented Programming (OOP) and SOLID principles are rarely enough. Interviewers look for **practical architecture intuition**: can you write maintainable, loosely coupled, and high-performance code? Can you articulate *why* an abstraction exists, *what* happens in the Common Language Runtime (CLR) MethodTable under the hood, and *how* to evolve the design when business requirements pivot?

This guide covers **20 core coding-based interview challenges** spanning constructor hierarchies, polymorphism mechanics, interface nuances, and all five SOLID principles. Each question includes:
1. **Definition / Technical Answer** (Senior Dev perspective)
2. **Real-World Business Scenario** (HRMS, FinTech, E-Commerce, Logistics)
3. **Complete, Runnable C# Code** (Production-grade, modern C# conventions)
4. **Console Output & Deep CLR Execution Flow**
5. **Design Principles Applied**
6. **Senior Dev Insights & Production Considerations** (Pitfalls, memory, testability)
7. **Key Takeaway**

---

### Q1. Implement Employee, Manager, and ContractEmployee with constructors and demonstrate constructor execution order.

**Definition/Answer:**
In C#, when a derived class is instantiated, object construction proceeds in a strictly ordered sequence:
1. **Derived class field initializers** run first (from most derived to base).
2. **Base class constructors** execute next (from base-most `System.Object` down to the derived class).
3. **Derived class constructor body** executes last.

Using `base(...)` allows a derived constructor to explicitly pass arguments to a designated base constructor. If omitted, the C# compiler automatically injects a call to the parameterless `base()` constructor. If the base class lacks an accessible parameterless constructor, derived classes must explicitly chain via `: base(...)`.

**Real-World Example:**
In an enterprise **HRMS (Human Resource Management System)**, every worker shares core audit metadata (Employee ID, Hire Date, System Created Timestamp). A `Manager` adds departmental budget responsibilities and headcount approval limits, while a `ContractEmployee` configures recruitment agency details and contract duration. The base identity must be locked in before domain-specific roles are initialized.

**Code Example:**
```csharp
using System;

namespace InterviewPrep.OOP.Q01
{
    // Base Entity
    public class Employee
    {
        public int Id { get; }
        public string Name { get; }
        public decimal BaseSalary { get; }
        public DateTime CreatedAt { get; } = DateTime.UtcNow; // Field initializer runs before constructor

        // Parameterized constructor
        public Employee(int id, string name, decimal baseSalary)
        {
            Console.WriteLine("[1] Employee (Base) constructor executed.");
            Id = id > 0 ? id : throw new ArgumentException("ID must be positive.", nameof(id));
            Name = name ?? throw new ArgumentNullException(nameof(name));
            BaseSalary = baseSalary;
        }

        public virtual void DisplayInfo() =>
            Console.WriteLine($"ID: {Id} | Name: {Name} | Base Salary: {BaseSalary:C} | Created: {CreatedAt:u}");
    }

    // Derived: Manager
    public class Manager : Employee
    {
        public string Department { get; }
        public decimal BudgetBonus { get; }

        // Constructor chaining using : base(...)
        public Manager(int id, string name, decimal baseSalary, string department, decimal budgetBonus)
            : base(id, name, baseSalary)
        {
            Console.WriteLine("[2] Manager (Derived) constructor executed.");
            Department = department;
            BudgetBonus = budgetBonus;
        }

        public override void DisplayInfo()
        {
            base.DisplayInfo();
            Console.WriteLine($"     -> Role: Manager | Dept: {Department} | Bonus: {BudgetBonus:C}");
        }
    }

    // Derived: ContractEmployee
    public class ContractEmployee : Employee
    {
        public string AgencyName { get; }
        public int ContractDurationMonths { get; }

        public ContractEmployee(int id, string name, decimal baseSalary, string agencyName, int durationMonths)
            : base(id, name, baseSalary)
        {
            Console.WriteLine("[2] ContractEmployee (Derived) constructor executed.");
            AgencyName = agencyName;
            ContractDurationMonths = durationMonths;
        }

        public override void DisplayInfo()
        {
            base.DisplayInfo();
            Console.WriteLine($"     -> Role: Contractor | Agency: {AgencyName} | Term: {ContractDurationMonths} mos");
        }
    }

    public static class Program
    {
        public static void Main()
        {
            Console.WriteLine("--- Instantiating Manager ---");
            var mgr = new Manager(101, "Alice Smith", 95000m, "Engineering", 15000m);
            mgr.DisplayInfo();

            Console.WriteLine("\n--- Instantiating ContractEmployee ---");
            var contractor = new ContractEmployee(201, "Bob Jones", 65000m, "Apex Staffing", 6);
            contractor.DisplayInfo();
        }
    }
}
```

**Output & Explanation:**
```
--- Instantiating Manager ---
[1] Employee (Base) constructor executed.
[2] Manager (Derived) constructor executed.
ID: 101 | Name: Alice Smith | Base Salary: $95,000.00 | Created: 2026-10-27 06:30:00Z
     -> Role: Manager | Dept: Engineering | Bonus: $15,000.00

--- Instantiating ContractEmployee ---
[1] Employee (Base) constructor executed.
[2] ContractEmployee (Derived) constructor executed.
ID: 201 | Name: Bob Jones | Base Salary: $65,000.00 | Created: 2026-10-27 06:30:00Z
     -> Role: Contractor | Agency: Apex Staffing | Term: 6 mos
```
*Explanation:* The runtime calls `Manager`'s constructor. Before executing the opening brace of `Manager`, the runtime delegates to `Employee(int, string, decimal)`. Only after the base class finishes establishing the fundamental state of `Employee` does control return to `Manager`'s constructor body.

**Design Principle Applied:**
- **Encapsulation & DRY (Don't Repeat Yourself):** Core invariants (validation of `Id`, non-null `Name`, `CreatedAt`) are centralized in the base constructor. Derived classes cannot construct an invalid base state.
- **Inheritance Hierarchy ("IS-A"):** A `Manager` is an `Employee`; a `ContractEmployee` is an `Employee`.

**Possible Improvements & Senior Dev Insights:**
- In C# 12+, we can use **Primary Constructors** (`public class Manager(...) : Employee(...)`), which reduces boilerplate significantly.
- *Anti-Pattern Warning:* Never invoke `virtual` methods from within a constructor. In C#, virtual methods dispatched from a base constructor run against the derived override *before* the derived constructor body has executed, which can result in null-reference exceptions on uninitialized derived fields.

**Key Takeaway:**
Base constructors always finish before derived constructor bodies begin; never call virtual methods inside constructors.

---

### Q2. Write a program demonstrating method overloading, overriding, and method hiding. Predict the output when accessed through base-class and derived-class references.

**Definition/Answer:**
- **Method Overloading (Compile-Time / Ad-hoc Polymorphism):** Multiple methods in the same class (or base/derived) sharing the same name but distinct parameter signatures. Resolved statically at compile time.
- **Method Overriding (Runtime Dynamic Dispatch):** A derived class replaces the implementation of a `virtual` or `abstract` base method using the `override` keyword. Dispatch is resolved dynamically at runtime using the object's virtual method table (**vtable** / `MethodTable`).
- **Method Hiding / Shadowing (Compile-Time Static Binding):** A derived class introduces a method with the exact same signature as a base method using the `new` keyword (or implicitly without it). It breaks polymorphic dispatch: the method invoked depends entirely on the **reference variable type**, not the runtime object instance.

**Real-World Example:**
In a **FinTech Payment Processing Pipeline**, the base `PaymentGateway` provides a general `ProcessPayment()` mechanism. An advanced `CryptoPaymentGateway` can *override* the virtual processing logic for runtime dynamic dispatch, provide *overloads* to support different tokens, and inadvertently or intentionally *hide* a legacy compliance validation method.

**Code Example:**
```csharp
using System;

namespace InterviewPrep.OOP.Q02
{
    public class PaymentGateway
    {
        // 1. Virtual Method intended for polymorphic overriding
        public virtual void ProcessPayment(decimal amount)
        {
            Console.WriteLine($"[Base] Processing standard transaction: {amount:C}");
        }

        // 2. Method that will be hidden in the derived class
        public void ValidateCompliance()
        {
            Console.WriteLine("[Base] Running ISO-20022 baseline compliance check.");
        }

        // 3. Method Overloading in Base
        public void Authorize(string transactionToken)
        {
            Console.WriteLine($"[Base] Authorizing with token: {transactionToken}");
        }

        public void Authorize(string transactionToken, int timeoutSeconds)
        {
            Console.WriteLine($"[Base] Authorizing token: {transactionToken} with timeout: {timeoutSeconds}s");
        }
    }

    public class FastTrackPaymentGateway : PaymentGateway
    {
        // 1. Method Overriding (Replaces base implementation dynamically)
        public override void ProcessPayment(decimal amount)
        {
            Console.WriteLine($"[Derived] FastTrack expedited settlement for: {amount:C}");
        }

        // 2. Method Hiding (Hides base method using 'new' keyword)
        public new void ValidateCompliance()
        {
            Console.WriteLine("[Derived] Running High-Frequency AML & Risk heuristics.");
        }

        // 3. Method Overloading (Adding new overload in derived class)
        public void Authorize(string transactionToken, bool biometricVerified)
        {
            Console.WriteLine($"[Derived] Biometric authorization (Verified: {biometricVerified}) for token: {transactionToken}");
        }
    }

    public static class Program
    {
        public static void Main()
        {
            Console.WriteLine("=== SCENARIO 1: Derived Reference ===");
            FastTrackPaymentGateway derivedRef = new FastTrackPaymentGateway();
            derivedRef.ProcessPayment(100m);      // Calls Derived (Override)
            derivedRef.ValidateCompliance();       // Calls Derived (Hidden method via derived ref)
            derivedRef.Authorize("TKN-001");       // Calls Base overload
            derivedRef.Authorize("TKN-002", true); // Calls Derived overload

            Console.WriteLine("\n=== SCENARIO 2: Base Reference pointing to Derived Object ===");
            PaymentGateway baseRef = derivedRef; // Polymorphic reference
            baseRef.ProcessPayment(100m);      // Calls Derived! (Virtual dispatch via vtable)
            baseRef.ValidateCompliance();       // Calls Base! (Static binding based on reference type)
            baseRef.Authorize("TKN-003", 30);   // Calls Base overload
            // baseRef.Authorize("TKN-004", true); // Compile error! Base reference has no knowledge of derived overload
        }
    }
}
```

**Output & Explanation:**
```
=== SCENARIO 1: Derived Reference ===
[Derived] FastTrack expedited settlement for: $100.00
[Derived] Running High-Frequency AML & Risk heuristics.
[Base] Authorizing with token: TKN-001
[Derived] Biometric authorization (Verified: True) for token: TKN-002

=== SCENARIO 2: Base Reference pointing to Derived Object ===
[Derived] FastTrack expedited settlement for: $100.00
[Base] Running ISO-20022 baseline compliance check.
[Base] Authorizing token: TKN-003 with timeout: 30s
```
*Explanation:*
- When `ProcessPayment` is invoked on `baseRef`, the CLR inspects the object's runtime `MethodTable`. Because `ProcessPayment` is `virtual` and overridden, the derived slot in the vtable is executed (`[Derived] FastTrack...`).
- When `ValidateCompliance` is invoked on `baseRef`, the compiler sees that `ValidateCompliance` is non-virtual. It emits a direct `call` IL instruction pointing directly to `PaymentGateway.ValidateCompliance()`, completely ignoring the derived method (`[Base] Running ISO-20022...`).

**Design Principle Applied:**
- **Polymorphism:** Overriding allows open-ended extension where calling code does not need to know the specific sub-type.
- **Liskov Substitution Principle (LSP):** Overriding honors LSP when semantics are preserved. Method hiding (`new`) often breaks LSP because callers expecting base behavior receive inconsistent behavior depending on casting.

**Possible Improvements & Senior Dev Insights:**
- *Senior Rule of Thumb:* Avoid `new` method hiding in production domain models. It causes subtle bugs when instances are passed into generic methods, dependency injection containers, or LINQ pipelines where references are cast up to base interfaces/classes.

**Key Takeaway:**
Virtual method overriding binds at runtime to the actual instance; method hiding binds at compile time to the variable reference type.

---

### Q3. Create an abstract Employee class with a concrete CalculateSalary() method. Override it in a derived class.

**Definition/Answer:**
An `abstract` class cannot be directly instantiated and serves as a blueprint. It can contain:
1. `abstract` methods: declarations with no implementation that derived classes *must* implement.
2. `virtual` or concrete methods: default implementations that derived classes can optionally *override* or use as-is.

When a derived class overrides a concrete or virtual method, it can completely replace the base calculation or extend it using `base.CalculateSalary()`.

**Real-World Example:**
In a **Global Payroll Platform**, all full-time employees share a core baseline salary formula (gross monthly pay minus standard statutory tax and insurance deductions). However, an `ExecutiveEmployee` receives stock options and performance bonus multipliers on top of the standard calculation.

**Code Example:**
```csharp
using System;

namespace InterviewPrep.OOP.Q03
{
    // Abstract base class representing domain entity blueprint
    public abstract class Employee
    {
        public int Id { get; }
        public string Name { get; }
        public decimal BaseMonthlySalary { get; }

        protected Employee(int id, string name, decimal baseMonthlySalary)
        {
            Id = id;
            Name = name;
            BaseMonthlySalary = baseMonthlySalary;
        }

        // Abstract method: Every derived class MUST define its role title
        public abstract string GetJobRole();

        // Concrete virtual method: Provides standard baseline payroll logic
        // Protected virtual allows extension while maintaining baseline formula
        public virtual decimal CalculateSalary()
        {
            const decimal statutoryTaxRate = 0.20m;
            const decimal healthcareDeduction = 250.00m;

            decimal net = BaseMonthlySalary - (BaseMonthlySalary * statutoryTaxRate) - healthcareDeduction;
            return Math.Max(net, 0m);
        }
    }

    // Concrete derived class using base calculation as-is
    public class StaffDeveloper : Employee
    {
        public StaffDeveloper(int id, string name, decimal baseSalary) 
            : base(id, name, baseSalary) { }

        public override string GetJobRole() => "Staff Software Engineer";
        // Inherits CalculateSalary() as-is without overriding
    }

    // Concrete derived class overriding and augmenting CalculateSalary()
    public class ExecutiveDirector : Employee
    {
        public decimal ExecutiveBonusPercentage { get; }

        public ExecutiveDirector(int id, string name, decimal baseSalary, decimal bonusPercentage)
            : base(id, name, baseSalary)
        {
            ExecutiveBonusPercentage = bonusPercentage;
        }

        public override string GetJobRole() => "Executive Managing Director";

        // Overriding the concrete base calculation
        public override decimal CalculateSalary()
        {
            // Call base method to calculate standard net baseline
            decimal standardNetSalary = base.CalculateSalary();

            // Apply executive profit-share addition
            decimal executiveBonus = BaseMonthlySalary * ExecutiveBonusPercentage;

            Console.WriteLine($"[Audit] Executive incentive bonus of {executiveBonus:C} applied to {Name}.");
            return standardNetSalary + executiveBonus;
        }
    }

    public static class Program
    {
        public static void Main()
        {
            Employee dev = new StaffDeveloper(101, "Carlos Mendez", 8000m);
            Employee exec = new ExecutiveDirector(102, "Sarah Connor", 15000m, 0.25m);

            Console.WriteLine($"{dev.Name} ({dev.GetJobRole()}): Net Pay = {dev.CalculateSalary():C}");
            Console.WriteLine("--------------------------------------------------");
            Console.WriteLine($"{exec.Name} ({exec.GetJobRole()}): Net Pay = {exec.CalculateSalary():C}");
        }
    }
}
```

**Output & Explanation:**
```
Carlos Mendez (Staff Software Engineer): Net Pay = $6,150.00
--------------------------------------------------
[Audit] Executive incentive bonus of $3,750.00 applied to Sarah Connor.
Sarah Connor (Executive Managing Director): Net Pay = $15,500.00
```
*Explanation:*
- For `StaffDeveloper`, calling `CalculateSalary()` executes `Employee.CalculateSalary()` directly ($8000 - 20% ($1600) - $250 = $6150).
- For `ExecutiveDirector`, dynamic dispatch triggers the overridden method. It computes standard net ($15000 - 20% ($3000) - $250 = $11750), then appends the 25% bonus ($3750) for a final total of $15,500.

**Design Principle Applied:**
- **Template Method Pattern / Inheritance:** Base class locks in mandatory deductions while allowing derived classes to customize additive earnings.
- **Open/Closed Principle:** New employee types can be added without modifying the base payroll math for existing roles.

**Possible Improvements & Senior Dev Insights:**
- If payroll rules change frequently based on geography (e.g., US vs UK vs India tax laws), embedding `CalculateSalary()` directly inside `Employee` violates SRP. In enterprise architectures, delegate calculation to an injected `ISalaryCalculationStrategy`.

**Key Takeaway:**
Abstract classes allow sharing concrete implementation while enforcing contracts for abstract members; derived classes can augment base behavior via `base.Method()`.

---

### Q4. Create an interface INotificationService with email and SMS implementations. Select the implementation without adding a growing if-else chain.

**Definition/Answer:**
Hardcoding `if-else` or `switch` statements to instantiate or resolve dependencies violates the **Open/Closed Principle (OCP)**: every time a new provider is added (e.g., WhatsApp, Push, Slack), existing code must be modified and retested.

To avoid growing conditional chains in modern C#:
1. Use **Factory Pattern with a Dictionary/Lookup map**.
2. Leverage modern **.NET Keyed Services** (`AddKeyedScoped` / `[FromKeyedServices]`) available in .NET 8+.
3. Register all implementations as `IEnumerable<INotificationService>` where each service advertises its supported channel.

**Real-World Example:**
In an **E-Commerce Checkout & Order Tracking System**, customers select communication preferences (Email, SMS, WhatsApp). The order processing engine must dispatch alerts without coupling to specific communication channels or modifying the dispatch orchestration class.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;

namespace InterviewPrep.OOP.Q04
{
    public enum NotificationChannel
    {
        Email,
        Sms,
        Push,
        WhatsApp
    }

    public record NotificationMessage(string Recipient, string Subject, string Body);

    // Notification interface contract
    public interface INotificationService
    {
        NotificationChannel Channel { get; }
        void Send(NotificationMessage message);
    }

    // Concrete Email implementation
    public class EmailNotificationService : INotificationService
    {
        public NotificationChannel Channel => NotificationChannel.Email;

        public void Send(NotificationMessage message) =>
            Console.WriteLine($"[EMAIL SENT] To: {message.Recipient} | Subject: '{message.Subject}' | Body: {message.Body}");
    }

    // Concrete SMS implementation
    public class SmsNotificationService : INotificationService
    {
        public NotificationChannel Channel => NotificationChannel.Sms;

        public void Send(NotificationMessage message) =>
            Console.WriteLine($"[SMS SENT] To: {message.Recipient} | Body: {message.Body}");
    }

    // Concrete WhatsApp implementation (added easily without touching factory code)
    public class WhatsAppNotificationService : INotificationService
    {
        public NotificationChannel Channel => NotificationChannel.WhatsApp;

        public void Send(NotificationMessage message) =>
            Console.WriteLine($"[WHATSAPP SENT] To: {message.Recipient} | Body: {message.Body}");
    }

    // OCP-Compliant Factory resolving strategy without if-else
    public interface INotificationFactory
    {
        INotificationService GetService(NotificationChannel channel);
    }

    public class NotificationFactory : INotificationFactory
    {
        private readonly IReadOnlyDictionary<NotificationChannel, INotificationService> _services;

        // Injected with all registered notification services via DI container
        public NotificationFactory(IEnumerable<INotificationService> services)
        {
            var dict = new Dictionary<NotificationChannel, INotificationService>();
            foreach (var service in services)
            {
                dict[service.Channel] = service;
            }
            _services = dict;
        }

        public INotificationService GetService(NotificationChannel channel)
        {
            if (_services.TryGetValue(channel, out var service))
            {
                return service;
            }

            throw new NotSupportedException($"Notification channel '{channel}' is not supported.");
        }
    }

    public static class Program
    {
        public static void Main()
        {
            // Simulating Dependency Injection Registration
            var registeredServices = new List<INotificationService>
            {
                new EmailNotificationService(),
                new SmsNotificationService(),
                new WhatsAppNotificationService()
            };

            INotificationFactory factory = new NotificationFactory(registeredServices);

            // Client dispatch simulation
            var channelsToTest = new[] { NotificationChannel.Email, NotificationChannel.Sms, NotificationChannel.WhatsApp };

            foreach (var channel in channelsToTest)
            {
                INotificationService service = factory.GetService(channel);
                service.Send(new NotificationMessage("user@acme.corp", "Order #9921 Shipped", "Your package is on its way!"));
            }
        }
    }
}
```

**Output & Explanation:**
```
[EMAIL SENT] To: user@acme.corp | Subject: 'Order #9921 Shipped' | Body: Your package is on its way!
[SMS SENT] To: user@acme.corp | Body: Your package is on its way!
[WHATSAPP SENT] To: user@acme.corp | Body: Your package is on its way!
```
*Explanation:* The `NotificationFactory` ingests all implementations of `INotificationService` into a read-only dictionary indexed by their respective channel. Adding `PushNotificationService` or `SlackNotificationService` requires zero changes to `NotificationFactory` or client code.

**Design Principle Applied:**
- **Open/Closed Principle (OCP):** Open for extension (registering new channels), closed for modification (no modifying `if-else` chains).
- **Strategy & Factory Patterns:** Decouples notification choice from consumption.

**Possible Improvements & Senior Dev Insights:**
- In **.NET 8+**, use built-in Keyed Services:
  ```csharp
  builder.Services.AddKeyedScoped<INotificationService, EmailNotificationService>("email");
  // In consumer:
  public OrderNotifier([FromKeyedServices("email")] INotificationService emailSvc) { ... }
  ```

**Key Takeaway:**
Replace growing conditional branches with strategy dictionaries, factory lookups, or .NET Keyed Services.

---

### Q5. Implement implicit and explicit implementations of two interfaces that declare the same method name.

**Definition/Answer:**
- **Implicit Interface Implementation:** The implementing class defines a `public` method matching the interface signature. The method is directly accessible on instances of the class and satisfies the interface.
- **Explicit Interface Implementation (EII):** The method is declared with the interface name prefix (e.g. `void IOrderValidator.Validate()`) and **cannot have an access modifier** (it is implicitly private to class consumers). It can only be called through a reference of that specific interface type.

EII is essential when:
1. Two interfaces declare identical member signatures with different semantic meanings.
2. You want to hide technical plumbing methods from the public API of a domain class.

**Real-World Example:**
In a **FinTech E-Commerce Engine**, a `CheckoutService` implements both `IOrderValidator` (validates basket integrity and stock availability) and `IPaymentValidator` (validates credit card balance and risk threshold). Both declare `bool Validate()`. If implemented implicitly, both would share one method, conflating two completely different business operations.

**Code Example:**
```csharp
using System;

namespace InterviewPrep.OOP.Q05
{
    // Interface 1: Domain order checks
    public interface IOrderValidator
    {
        bool Validate();
    }

    // Interface 2: Financial risk & funds check
    public interface IPaymentValidator
    {
        bool Validate();
    }

    public class CheckoutProcessor : IOrderValidator, IPaymentValidator
    {
        public string OrderId { get; }

        public CheckoutProcessor(string orderId)
        {
            OrderId = orderId;
        }

        // Implicit Implementation: General public method exposed on the class
        public bool Validate()
        {
            Console.WriteLine($"[Public Class Validate] Running quick pre-check for Order: {OrderId}");
            return true;
        }

        // Explicit Implementation for IOrderValidator
        bool IOrderValidator.Validate()
        {
            Console.WriteLine($"[IOrderValidator.Validate] Checking item stock, shipping address, and SKUs for Order: {OrderId}");
            return true;
        }

        // Explicit Implementation for IPaymentValidator
        bool IPaymentValidator.Validate()
        {
            Console.WriteLine($"[IPaymentValidator.Validate] Checking payment gateway limits, CVV, and 3D Secure for Order: {OrderId}");
            return true;
        }
    }

    public static class Program
    {
        public static void Main()
        {
            var processor = new CheckoutProcessor("ORD-2026-X81");

            Console.WriteLine("--- 1. Calling via Concrete Class Reference ---");
            // Invokes the implicit public method
            processor.Validate();

            Console.WriteLine("\n--- 2. Calling via IOrderValidator Reference ---");
            IOrderValidator orderValidator = processor;
            orderValidator.Validate(); // Invokes IOrderValidator.Validate()

            Console.WriteLine("\n--- 3. Calling via IPaymentValidator Reference ---");
            IPaymentValidator paymentValidator = processor;
            paymentValidator.Validate(); // Invokes IPaymentValidator.Validate()

            Console.WriteLine("\n--- 4. Direct Interface Casting ---");
            ((IPaymentValidator)processor).Validate();
        }
    }
}
```

**Output & Explanation:**
```
--- 1. Calling via Concrete Class Reference ---
[Public Class Validate] Running quick pre-check for Order: ORD-2026-X81

--- 2. Calling via IOrderValidator Reference ---
[IOrderValidator.Validate] Checking item stock, shipping address, and SKUs for Order: ORD-2026-X81

--- 3. Calling via IPaymentValidator Reference ---
[IPaymentValidator.Validate] Checking payment gateway limits, CVV, and 3D Secure for Order: ORD-2026-X81

--- 4. Direct Interface Casting ---
[IPaymentValidator.Validate] Checking payment gateway limits, CVV, and 3D Secure for Order: ORD-2026-X81
```
*Explanation:*
- Calling `processor.Validate()` invokes the implicit public method.
- Casting `processor` to `IOrderValidator` or `IPaymentValidator` dynamically dispatches to the corresponding explicit implementation.
- This prevents name collisions and prevents clients from accidentally calling payment checks when they only wanted order validation.

**Design Principle Applied:**
- **Interface Segregation Principle (ISP):** Keeps interfaces focused and resolves naming ambiguity gracefully.
- **Encapsulation:** Protects internal interface contracts from polluting the clean public API of a domain service.

**Possible Improvements & Senior Dev Insights:**
- *Memory & Boxing Note:* If a `struct` explicitly implements an interface, calling the explicit method through an interface reference boxes the struct on the managed heap. Use caution when using EII on high-performance value types.

**Key Takeaway:**
Explicit interface implementation resolves member collisions and hides interface-specific plumbing from the class's public surface.

---

### Q6. Create an interface with a default implementation and show how a class can use or replace that behaviour.

**Definition/Answer:**
Introduced in C# 8.0, **Default Interface Methods (DIM)** allow interfaces to define a concrete method body.
- **Purpose:** Allows library authors to evolve interfaces by adding new methods without breaking backwards compatibility for existing implementers.
- **Key Semantic Rule:** Default interface implementations do **not** become members of the implementing class. A class instance cannot invoke the default method directly unless cast to the interface type, unless the class explicitly re-implements or overrides that method.

**Real-World Example:**
In a **Distributed Microservices Architecture**, an `IAuditLogger` interface is deployed across 50+ repositories. When regulatory compliance introduces a new `LogSecurityAlert()` requirement, adding it with a default fallback (formatting to standard stdout) prevents breaking all existing repositories, while mission-critical payment services can override it to dispatch to an immutable Splunk/ELK stream.

**Code Example:**
```csharp
using System;

namespace InterviewPrep.OOP.Q06
{
    public interface IAuditLogger
    {
        // Standard interface method
        void LogInformation(string message);

        // Default Interface Implementation (C# 8.0+)
        void LogSecurityAlert(string alertMessage, int severityLevel)
        {
            // Default fallback behavior: Standard console warning
            Console.WriteLine($"[DEFAULT AUDIT DIM] [Severity: {severityLevel}] {alertMessage} (Timestamp: {DateTime.UtcNow:u})");
        }
    }

    // Class 1: Uses the default interface implementation as-is
    public class CustomerRepository : IAuditLogger
    {
        public void LogInformation(string message)
        {
            Console.WriteLine($"[CustomerRepo] INFO: {message}");
        }
        // Does NOT implement LogSecurityAlert -> picks up default implementation automatically
    }

    // Class 2: Replaces / Overrides the default behavior
    public class PaymentProcessingService : IAuditLogger
    {
        public void LogInformation(string message)
        {
            Console.WriteLine($"[PaymentService] INFO: {message}");
        }

        // Custom implementation replaces interface default
        public void LogSecurityAlert(string alertMessage, int severityLevel)
        {
            Console.WriteLine($"[CRITICAL SIEM SIREN] [Tier-{severityLevel}] DISPATCHING TO SPLUNK: {alertMessage.ToUpper()}!");
        }
    }

    public static class Program
    {
        public static void Main()
        {
            Console.WriteLine("--- CustomerRepository (Using Default Implementation) ---");
            CustomerRepository customerRepo = new CustomerRepository();
            customerRepo.LogInformation("Customer profile #542 updated.");

            // customerRepo.LogSecurityAlert("Unauthorized attempt", 3); 
            // Compile Error! 'CustomerRepository' does not contain a definition for 'LogSecurityAlert'

            // MUST be invoked through interface reference
            IAuditLogger repoAsLogger = customerRepo;
            repoAsLogger.LogSecurityAlert("Unusual bulk export detected", 2);

            Console.WriteLine("\n--- PaymentProcessingService (Replaced Behavior) ---");
            PaymentProcessingService paymentSvc = new PaymentProcessingService();
            paymentSvc.LogInformation("Processed invoice #7821.");
            paymentSvc.LogSecurityAlert("Potential SQL Injection in gateway callback", 1); // Accessible directly

            // Invoking through interface still hits replaced behavior
            IAuditLogger paymentAsLogger = paymentSvc;
            paymentAsLogger.LogSecurityAlert("Revoked API Key used", 1);
        }
    }
}
```

**Output & Explanation:**
```
--- CustomerRepository (Using Default Implementation) ---
[CustomerRepo] INFO: Customer profile #542 updated.
[DEFAULT AUDIT DIM] [Severity: 2] Unusual bulk export detected (Timestamp: 2026-10-27 06:35:00Z)

--- PaymentProcessingService (Replaced Behavior) ---
[PaymentService] INFO: Processed invoice #7821.
[CRITICAL SIEM SIREN] [Tier-1] DISPATCHING TO SPLUNK: POTENTIAL SQL INJECTION IN GATEWAY CALLBACK!
[CRITICAL SIEM SIREN] [Tier-1] DISPATCHING TO SPLUNK: REVOKED API KEY USED!
```
*Explanation:*
- `CustomerRepository` relies on the default implementation. It cannot invoke `LogSecurityAlert()` directly on the `customerRepo` variable because DIM does not inject code into the class's public contract; casting to `IAuditLogger` is required.
- `PaymentProcessingService` defines its own `LogSecurityAlert`, overriding the default implementation completely.

**Design Principle Applied:**
- **Open/Closed Principle:** Interfaces can be extended with non-breaking additions.
- **Traits / Mixin Architecture:** Enables lightweight multiple inheritance of behavior without the complexity of C++ multiple inheritance.

**Possible Improvements & Senior Dev Insights:**
- *Architectural Warning:* Do not use DIM as a lazy substitute for proper composition or abstract base classes. DIM is primarily intended for API/SDK evolution across NuGet packages without breaking existing consumers.

**Key Takeaway:**
Default interface methods allow non-breaking interface evolution; they must be invoked through an interface reference unless explicitly implemented by the class.

---

### Q7. Implement a salary calculator using the Strategy pattern for Grade A, B, and C employees. Make adding Grade D straightforward.

**Definition/Answer:**
The **Strategy Pattern** is a behavioral design pattern that defines a family of algorithms, encapsulates each one into an independent class, and makes them interchangeable at runtime.
- **Why Strategy over Switch/If-Else?** A `switch (grade)` violates the Open/Closed Principle. Adding a new employee grade forces edits to existing files, risking regressions. With the Strategy pattern, adding "Grade D" requires creating a single new class and registering it with zero modifications to existing calculation logic.

**Real-World Example:**
In an **Enterprise Compensation Engine**, different employee tiers receive distinct compensation algorithms:
- Grade A (Executive): Base salary + 35% performance bonus + stock equity allowance.
- Grade B (Senior Specialist): Base salary + 15% bonus.
- Grade C (Junior Associate): Fixed base salary + fixed overtime rate.
- Grade D (Intern/Contractor): Hourly stipend calculation.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;

namespace InterviewPrep.OOP.Q07
{
    public record SalaryContext(decimal BaseAmount, int OvertimeHours, decimal PerformanceScore);

    // 1. Strategy Interface Contract
    public interface ISalaryStrategy
    {
        string GradeCode { get; }
        decimal CalculateCompensation(SalaryContext context);
    }

    // 2. Concrete Strategy: Grade A (Executives)
    public class GradeASalaryStrategy : ISalaryStrategy
    {
        public string GradeCode => "GRADE_A";

        public decimal CalculateCompensation(SalaryContext context)
        {
            decimal bonusMultiplier = context.PerformanceScore >= 4.5m ? 0.35m : 0.20m;
            decimal equityAllowance = 5000m;
            return context.BaseAmount + (context.BaseAmount * bonusMultiplier) + equityAllowance;
        }
    }

    // 3. Concrete Strategy: Grade B (Mid/Senior Staff)
    public class GradeBSalaryStrategy : ISalaryStrategy
    {
        public string GradeCode => "GRADE_B";

        public decimal CalculateCompensation(SalaryContext context)
        {
            decimal bonusMultiplier = context.PerformanceScore >= 4.0m ? 0.15m : 0.05m;
            return context.BaseAmount + (context.BaseAmount * bonusMultiplier);
        }
    }

    // 4. Concrete Strategy: Grade C (Junior Associates)
    public class GradeCSalaryStrategy : ISalaryStrategy
    {
        public string GradeCode => "GRADE_C";

        public decimal CalculateCompensation(SalaryContext context)
        {
            const decimal hourlyOvertimeRate = 45m;
            return context.BaseAmount + (context.OvertimeHours * hourlyOvertimeRate);
        }
    }

    // 5. NEW REQUIREMENT: Grade D (Interns) - Added without altering existing strategies!
    public class GradeDSalaryStrategy : ISalaryStrategy
    {
        public string GradeCode => "GRADE_D";

        public decimal CalculateCompensation(SalaryContext context)
        {
            // Flat stipend with small overtime bonus
            const decimal internOvertimeRate = 20m;
            return context.BaseAmount + (context.OvertimeHours * internOvertimeRate);
        }
    }

    // 6. Context Calculator executing the strategy
    public class SalaryCalculator
    {
        private readonly Dictionary<string, ISalaryStrategy> _strategies = new(StringComparer.OrdinalIgnoreCase);

        public SalaryCalculator(IEnumerable<ISalaryStrategy> strategies)
        {
            foreach (var strategy in strategies)
            {
                _strategies[strategy.GradeCode] = strategy;
            }
        }

        public decimal Calculate(string gradeCode, SalaryContext context)
        {
            if (!_strategies.TryGetValue(gradeCode, out var strategy))
            {
                throw new KeyNotFoundException($"No calculation strategy found for grade: '{gradeCode}'.");
            }

            return strategy.CalculateCompensation(context);
        }
    }

    public static class Program
    {
        public static void Main()
        {
            // Registering strategies (typically configured in ASP.NET Core IServiceCollection)
            var strategies = new ISalaryStrategy[]
            {
                new GradeASalaryStrategy(),
                new GradeBSalaryStrategy(),
                new GradeCSalaryStrategy(),
                new GradeDSalaryStrategy() // Simply included in collection
            };

            var calculator = new SalaryCalculator(strategies);

            var execCtx = new SalaryContext(BaseAmount: 12000m, OvertimeHours: 0, PerformanceScore: 4.8m);
            var devCtx  = new SalaryContext(BaseAmount: 7000m,  OvertimeHours: 10, PerformanceScore: 4.2m);
            var jrCtx   = new SalaryContext(BaseAmount: 3500m,  OvertimeHours: 15, PerformanceScore: 3.5m);
            var internCtx = new SalaryContext(BaseAmount: 1800m, OvertimeHours: 20, PerformanceScore: 3.0m);

            Console.WriteLine($"Grade A Executive Total: {calculator.Calculate("GRADE_A", execCtx):C}");
            Console.WriteLine($"Grade B Senior Total:    {calculator.Calculate("GRADE_B", devCtx):C}");
            Console.WriteLine($"Grade C Junior Total:    {calculator.Calculate("GRADE_C", jrCtx):C}");
            Console.WriteLine($"Grade D Intern Total:    {calculator.Calculate("GRADE_D", internCtx):C}");
        }
    }
}
```

**Output & Explanation:**
```
Grade A Executive Total: $21,200.00
Grade B Senior Total:    $8,050.00
Grade C Junior Total:    $4,175.00
Grade D Intern Total:    $2,200.00
```
*Explanation:*
- Executive: $12000 + 35% ($4200) + $5000 equity = $21,200.
- Senior: $7000 + 15% ($1050) = $8,050.
- Junior: $3500 + (15 hrs * $45 = $675) = $4,175.
- Intern: $1800 + (20 hrs * $20 = $400) = $2,200.
- Adding `GradeDSalaryStrategy` required zero changes to `SalaryCalculator` or existing grade strategies.

**Design Principle Applied:**
- **Open/Closed Principle (OCP):** New grade calculation requirements are handled by writing new classes, never modifying tested code.
- **Single Responsibility Principle (SRP):** Each strategy contains only the calculation formula for its respective band.

**Possible Improvements & Senior Dev Insights:**
- In production, register strategies via assembly scanning (e.g. `services.Scan(...)` via Scrutor) so developers only need to drop a new `ISalaryStrategy` class into the project for it to be auto-discovered.

**Key Takeaway:**
The Strategy pattern encapsulates interchangeable algorithms behind an interface, eliminating fragile switch statements and honoring OCP.

---

### Q8. Refactor a class violating SRP into separate validation, calculation, and persistence responsibilities.

**Definition/Answer:**
The **Single Responsibility Principle (SRP)** states that a class should have **one, and only one, reason to change**.
- A "God Class" that parses inputs, runs financial formulas, sends notifications, and saves records directly to a database violates SRP.
- Refactoring involves decomposing the monolithic class into cohesive, dedicated components:
  1. **Validator:** Enforces business invariants and inputs.
  2. **Calculator:** Pure business logic and mathematical transformations.
  3. **Repository:** Persistence and data access.
  4. **Coordinator / Orchestrator:** Glues the components together.

**Real-World Example:**
In a **Billing & Invoicing Microservice**, an incoming raw invoice must be validated, discounted/tax-calculated, and stored in a PostgreSQL database. Bundling all three responsibilities inside `InvoiceManager` makes unit testing impossible without setting up a real database connection.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;

namespace InterviewPrep.OOP.Q08
{
    public record InvoiceItem(string Description, decimal UnitPrice, int Quantity);
    public record Invoice(string InvoiceNumber, string CustomerEmail, List<InvoiceItem> Items);
    public record ProcessedInvoice(string InvoiceNumber, decimal Subtotal, decimal TaxAmount, decimal TotalAmount);

    #region BEFORE: Monolithic SRP Violation (Anti-Pattern)
    /*
    public class BadInvoiceManager
    {
        public void ProcessAndSave(Invoice invoice)
        {
            // 1. Validation Logic
            if (string.IsNullOrEmpty(invoice.InvoiceNumber) || invoice.Items.Count == 0)
                throw new Exception("Invalid invoice");

            // 2. Calculation Logic
            decimal subtotal = 0;
            foreach (var item in invoice.Items) subtotal += item.UnitPrice * item.Quantity;
            decimal tax = subtotal * 0.10m;
            decimal total = subtotal + tax;

            // 3. Database Persistence Logic
            Console.WriteLine($"INSERT INTO Invoices VALUES ('{invoice.InvoiceNumber}', {total});");
            
            // 4. Notification Logic
            Console.WriteLine($"Sending email to {invoice.CustomerEmail}...");
        }
    }
    */
    #endregion

    #region AFTER: Clean Refactored Design adhering to SRP

    // 1. Single Responsibility: Validation
    public interface IInvoiceValidator
    {
        void Validate(Invoice invoice);
    }

    public class InvoiceValidator : IInvoiceValidator
    {
        public void Validate(Invoice invoice)
        {
            ArgumentNullException.ThrowIfNull(invoice);

            if (string.IsNullOrWhiteSpace(invoice.InvoiceNumber))
                throw new ArgumentException("Invoice number is mandatory.", nameof(invoice));

            if (string.IsNullOrWhiteSpace(invoice.CustomerEmail) || !invoice.CustomerEmail.Contains('@'))
                throw new ArgumentException("Valid customer email is required.", nameof(invoice));

            if (invoice.Items == null || invoice.Items.Count == 0)
                throw new ArgumentException("Invoice must contain at least one line item.", nameof(invoice));
        }
    }

    // 2. Single Responsibility: Financial Calculation
    public interface IInvoiceCalculator
    {
        ProcessedInvoice Calculate(Invoice invoice);
    }

    public class InvoiceCalculator : IInvoiceCalculator
    {
        private const decimal StandardVatRate = 0.15m; // 15%

        public ProcessedInvoice Calculate(Invoice invoice)
        {
            decimal subtotal = 0m;
            foreach (var item in invoice.Items)
            {
                subtotal += item.UnitPrice * item.Quantity;
            }

            decimal tax = Math.Round(subtotal * StandardVatRate, 2);
            decimal total = subtotal + tax;

            return new ProcessedInvoice(invoice.InvoiceNumber, subtotal, tax, total);
        }
    }

    // 3. Single Responsibility: Data Persistence
    public interface IInvoiceRepository
    {
        void Save(ProcessedInvoice invoice);
    }

    public class InvoiceRepository : IInvoiceRepository
    {
        public void Save(ProcessedInvoice invoice)
        {
            // Simulating database transaction persistence
            Console.WriteLine($"[DB Persistence] Saved Invoice '{invoice.InvoiceNumber}' | Total: {invoice.TotalAmount:C} to PostgreSQL.");
        }
    }

    // 4. Coordinator / Facade Orchestrator
    public class InvoiceProcessingOrchestrator
    {
        private readonly IInvoiceValidator _validator;
        private readonly IInvoiceCalculator _calculator;
        private readonly IInvoiceRepository _repository;

        public InvoiceProcessingOrchestrator(
            IInvoiceValidator validator,
            IInvoiceCalculator calculator,
            IInvoiceRepository repository)
        {
            _validator = validator;
            _calculator = calculator;
            _repository = repository;
        }

        public ProcessedInvoice Process(Invoice invoice)
        {
            _validator.Validate(invoice);
            var result = _calculator.Calculate(invoice);
            _repository.Save(result);
            return result;
        }
    }

    #endregion

    public static class Program
    {
        public static void Main()
        {
            // Setup decoupled dependencies
            IInvoiceValidator validator = new InvoiceValidator();
            IInvoiceCalculator calculator = new InvoiceCalculator();
            IInvoiceRepository repository = new InvoiceRepository();

            var orchestrator = new InvoiceProcessingOrchestrator(validator, calculator, repository);

            var sampleInvoice = new Invoice("INV-2026-901", "billing@enterprise.com", new List<InvoiceItem>
            {
                new("Cloud Infrastructure Compute", 1200m, 2),
                new("Dedicated SSL Certificate", 150m, 1)
            });

            var processed = orchestrator.Process(sampleInvoice);
            Console.WriteLine($"[Orchestrator Result] Complete! Subtotal: {processed.Subtotal:C}, Tax: {processed.TaxAmount:C}, Total: {processed.TotalAmount:C}");
        }
    }
}
```

**Output & Explanation:**
```
[DB Persistence] Saved Invoice 'INV-2026-901' | Total: $2,932.50 to PostgreSQL.
[Orchestrator Result] Complete! Subtotal: $2,550.00, Tax: $382.50, Total: $2,932.50
```
*Explanation:*
- Subtotal: (1200 * 2) + 150 = $2,550.00. Tax (15%): $382.50. Total: $2,932.50.
- Each class now has a single reason to change: `InvoiceValidator` changes only if business validation rules change; `InvoiceCalculator` changes only if tax policies change; `InvoiceRepository` changes only if the database schema/engine changes.

**Design Principle Applied:**
- **Single Responsibility Principle (SRP):** High cohesion within classes, loose coupling between components.
- **Dependency Inversion Principle (DIP):** The orchestrator depends on abstractions (`IInvoiceValidator`, etc.), not concrete classes.

**Possible Improvements & Senior Dev Insights:**
- `InvoiceValidator` can be implemented using standard FluentValidation for rich error collections.
- `InvoiceCalculator` is now a pure function without I/O side effects, enabling rapid unit testing without mock setups.

**Key Takeaway:**
Deconstruct monolithic classes into dedicated validation, computation, and persistence services; coordinate them via an orchestrator.

---

### Q9. Refactor a design violating ISP into smaller interfaces that clients implement only when needed.

**Definition/Answer:**
The **Interface Segregation Principle (ISP)** states: **Clients should not be forced to depend upon interfaces that they do not use.**
- "Fat" or monolithic interfaces force implementers to write stub methods that throw `NotImplementedException` or return dummy values.
- Refactoring involves breaking broad interfaces into focused, role-specific interfaces that can be composed as needed.

**Real-World Example:**
In an **Office Automation & IoT Management System**, an interface named `IMultiFunctionDevice` might declare `Print()`, `Scan()`, `Fax()`, and `Staple()`. While an Enterprise Xerox machine supports all four, a basic desktop printer cannot fax or staple. Forcing the desktop printer to throw `NotImplementedException` violates ISP and risks runtime crashes.

**Code Example:**
```csharp
using System;

namespace InterviewPrep.OOP.Q09
{
    #region BEFORE: Monolithic "Fat" Interface Violating ISP
    /*
    public interface IMultiFunctionDevice
    {
        void Print(string document);
        void Scan(string document);
        void Fax(string document, string recipientNumber);
        void Staple();
    }

    public class BasicDeskjetPrinter : IMultiFunctionDevice
    {
        public void Print(string doc) => Console.WriteLine($"Printing: {doc}");
        public void Scan(string doc) => throw new NotImplementedException("No scanner hardware!");
        public void Fax(string doc, string num) => throw new NotImplementedException("No telephone module!");
        public void Staple() => throw new NotImplementedException("No stapler finisher!");
    }
    */
    #endregion

    #region AFTER: Segregated, Role-Focused Interfaces Adhering to ISP

    public interface IPrinter
    {
        void Print(string document);
    }

    public interface IScanner
    {
        void Scan(string document);
    }

    public interface IFaxMachine
    {
        void Fax(string document, string recipientNumber);
    }

    public interface IFinisher
    {
        void StapleDocument();
    }

    // Role composition: Modern enterprise multi-function printer
    public class EnterprisePhotocopier : IPrinter, IScanner, IFaxMachine, IFinisher
    {
        public void Print(string document) => 
            Console.WriteLine($"[EnterprisePhotocopier] High-speed laser printing: '{document}'");

        public void Scan(string document) => 
            Console.WriteLine($"[EnterprisePhotocopier] Duplex scanning: '{document}' to cloud PDF.");

        public void Fax(string document, string recipientNumber) => 
            Console.WriteLine($"[EnterprisePhotocopier] Faxing '{document}' to {recipientNumber}.");

        public void StapleDocument() => 
            Console.WriteLine("[EnterprisePhotocopier] Heavy-duty staple finisher engaged.");
    }

    // Small desktop printer implements ONLY what it physically supports
    public class BasicDeskjetPrinter : IPrinter
    {
        public void Print(string document) => 
            Console.WriteLine($"[BasicDeskjet] Inkjet printing: '{document}'");
    }

    // Document Scanning Kiosk implements ONLY scanning
    public class DocumentScannerStation : IScanner
    {
        public void Scan(string document) => 
            Console.WriteLine($"[ScannerStation] OCR Flatbed scanning: '{document}'");
    }

    #endregion

    public static class Program
    {
        // Client consumer 1: Only needs printing capability
        public static void PrintDailyReport(IPrinter printer, string reportName)
        {
            Console.WriteLine("-> Client requesting print job...");
            printer.Print(reportName);
        }

        // Client consumer 2: Only needs scanning capability
        public static void ArchivePaperContract(IScanner scanner, string contractName)
        {
            Console.WriteLine("-> Client requesting scan job...");
            scanner.Scan(contractName);
        }

        public static void Main()
        {
            var officeXerox = new EnterprisePhotocopier();
            var personalDeskjet = new BasicDeskjetPrinter();
            var receptionScanner = new DocumentScannerStation();

            Console.WriteLine("=== Testing Print Consumer ===");
            PrintDailyReport(officeXerox, "Quarterly-Financials.pdf");
            PrintDailyReport(personalDeskjet, "Board-Meeting-Agenda.docx");

            Console.WriteLine("\n=== Testing Scan Consumer ===");
            ArchivePaperContract(officeXerox, "Vendor-Agreement.pdf");
            ArchivePaperContract(receptionScanner, "Passport-Identification.png");
        }
    }
}
```

**Output & Explanation:**
```
=== Testing Print Consumer ===
-> Client requesting print job...
[EnterprisePhotocopier] High-speed laser printing: 'Quarterly-Financials.pdf'
-> Client requesting print job...
[BasicDeskjet] Inkjet printing: 'Board-Meeting-Agenda.docx'

=== Testing Scan Consumer ===
-> Client requesting scan job...
[EnterprisePhotocopier] Duplex scanning: 'Vendor-Agreement.pdf' to cloud PDF.
-> Client requesting scan job...
[ScannerStation] OCR Flatbed scanning: 'Passport-Identification.png'
```
*Explanation:*
- `BasicDeskjetPrinter` implements only `IPrinter`. It contains no dead code and cannot throw `NotImplementedException`.
- Consumers accept fine-grained interfaces (`IPrinter`, `IScanner`) rather than monolithic ones, making the system modular and testable.

**Design Principle Applied:**
- **Interface Segregation Principle (ISP):** Small, cohesive interfaces tailored to specific consumer needs.
- **Liskov Substitution Principle (LSP):** No client is surprised by unexpected runtime `NotImplementedException` faults.

**Possible Improvements & Senior Dev Insights:**
- If you need a consolidated interface for convenience in DI, you can combine interfaces using inheritance:
  `public interface IMultiFunctionDevice : IPrinter, IScanner, IFaxMachine { }`

**Key Takeaway:**
Segregate broad interfaces into atomic contracts so implementers only take dependencies on methods they genuinely support.

---

### Q10. Demonstrate an LSP violation using Rectangle and Square, then redesign the example.

**Definition/Answer:**
The **Liskov Substitution Principle (LSP)** states: **Subtypes must be substitutable for their base types without altering the correctness of the program.**
- The classic `Square` inheriting from `Rectangle` is the canonical LSP violation. Mathematically, a square is a rectangle. However, in OOP behavioral modeling, a `Rectangle` guarantees that changing its `Width` does not modify its `Height`. A `Square` breaks this post-condition invariant because modifying `Width` forces `Height` to change simultaneously, corrupting caller assumptions.
- **Redesign Solution:** Separate the types into an abstraction that models invariants correctly (e.g. an immutable design or an `IShape` interface exposing area calculation without mutable dimensions).

**Real-World Example:**
In a **CAD / Architecture Floorplan Engine**, calculating room layout bounds must maintain predictable geometric dimensions. If an algorithm adjusts a wall width expecting length to remain constant, substituting a derived `Square` silently distorts the room's proportions, producing architectural errors.

**Code Example:**
```csharp
using System;

namespace InterviewPrep.OOP.Q10
{
    #region THE VIOLATION: Classic Rectangle/Square Anti-Pattern

    public class BadRectangle
    {
        public virtual int Width { get; set; }
        public virtual int Height { get; set; }

        public int CalculateArea() => Width * Height;
    }

    public class BadSquare : BadRectangle
    {
        // Violates LSP: Modifying Width modifies Height behind the scenes
        public override int Width
        {
            get => base.Width;
            set { base.Width = value; base.Height = value; }
        }

        public override int Height
        {
            get => base.Height;
            set { base.Height = value; base.Width = value; }
        }
    }

    #endregion

    #region THE FIX: Proper Abstraction honoring LSP

    // Clean abstraction focusing only on common behavioral capabilities
    public interface IShape
    {
        int CalculateArea();
    }

    // Concrete Rectangle: Dimensions independently mutable or immutable
    public readonly record struct Rectangle(int Width, int Height) : IShape
    {
        public int CalculateArea() => Width * Height;
    }

    // Concrete Square: Single dimension invariant enforced naturally
    public readonly record struct Square(int SideLength) : IShape
    {
        public int CalculateArea() => SideLength * SideLength;
    }

    #endregion

    public static class Program
    {
        // Client method assuming standard Rectangle behavior
        private static void VerifyRectangleArea(BadRectangle rect)
        {
            rect.Width = 5;
            rect.Height = 10;

            // Invariant expectation: Area MUST be 50 (5 * 10)
            int expectedArea = 50;
            int actualArea = rect.CalculateArea();

            Console.WriteLine($"Rectangle expected area: {expectedArea}, Actual: {actualArea}");
            if (actualArea != expectedArea)
            {
                Console.WriteLine(">>> CRITICAL BUG: LSP VIOLATION! Derived type altered base behavior!");
            }
        }

        public static void Main()
        {
            Console.WriteLine("=== 1. Demonstrating the LSP Violation ===");
            BadRectangle standardRect = new BadRectangle();
            VerifyRectangleArea(standardRect); // Passes: 50 == 50

            BadRectangle squareAsRect = new BadSquare();
            VerifyRectangleArea(squareAsRect); // FAILS! Setting Height=10 secretly overwrote Width=10 -> Area=100

            Console.WriteLine("\n=== 2. Demonstrating the Clean Redesign ===");
            IShape validRect = new Rectangle(5, 10);
            IShape validSquare = new Square(10);

            Console.WriteLine($"Clean Rectangle Area: {validRect.CalculateArea()}");
            Console.WriteLine($"Clean Square Area:    {validSquare.CalculateArea()}");
        }
    }
}
```

**Output & Explanation:**
```
=== 1. Demonstrating the LSP Violation ===
Rectangle expected area: 50, Actual: 50
Rectangle expected area: 50, Actual: 100
>>> CRITICAL BUG: LSP VIOLATION! Derived type altered base behavior!

=== 2. Demonstrating the Clean Redesign ===
Clean Rectangle Area: 50
Clean Square Area:    100
```
*Explanation:*
- When `VerifyRectangleArea` sets `rect.Height = 10` on `BadSquare`, it silently alters `Width` to 10 as well. The function expected an area of 50, but received 100. The derived type broke the base type's contract.
- In the redesign, `Rectangle` and `Square` are separate immutable structures implementing `IShape`. Neither inherits dimension mutators from the other, preserving mathematical and programming invariants.

**Design Principle Applied:**
- **Liskov Substitution Principle (LSP):** Subtypes must preserve the invariants and behavioral contracts of their parent types.
- **Composition / Abstraction over Inheritance:** "Is-a" relationship in real-world taxonomy does not always translate cleanly to OOP inheritance when mutation semantics differ.

**Possible Improvements & Senior Dev Insights:**
- Using C# `readonly record struct` provides value semantics, automatic immutability, zero heap allocation, and thread-safety out of the box.

**Key Takeaway:**
If a derived type weakens post-conditions or alters base invariants, it violates LSP; favor clean interface abstractions or immutability instead.

---

### Q11. Create a class with a private constructor and expose controlled instance creation through a factory.

**Definition/Answer:**
A **private constructor** prevents external code from directly using the `new` keyword to instantiate a class. Instance creation is routed exclusively through:
1. **Static Factory Methods** on the class itself.
2. An external dedicated Factory class (often nested or declared as a friend builder).

**Why use private constructors?**
- **Invariant Enforcement:** Guarantees that an object can *never* exist in an unvalidated, half-initialized state.
- **Intent-Revealing Semantics:** Constructors cannot have descriptive names. Static factory methods (e.g., `FromUtc()`, `FromEncryptedString()`, `CreateGuestUser()`) clarify developer intent.
- **Instance Control & Caching:** Enables caching, Flyweight pattern, or returning specialized sub-types or `Result<T>` wrappers.

**Real-World Example:**
In a **Banking & Financial Core Ledger**, a `Money` or `CurrencyExchangeRate` value object cannot be instantiated with a negative amount, an invalid 3-letter ISO-4217 currency code, or mismatched decimal precision. Routing construction through static factories guarantees that every `Money` instance on the heap is valid.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;

namespace InterviewPrep.OOP.Q11
{
    public sealed class BankAccount
    {
        private static readonly HashSet<string> AllowedCurrencies = new(StringComparer.OrdinalIgnoreCase) 
        { 
            "USD", "EUR", "GBP", "JPY", "CAD" 
        };

        public string AccountNumber { get; }
        public string AccountHolderName { get; }
        public string Currency { get; }
        public decimal Balance { get; }
        public bool IsOverdraftEnabled { get; }

        // PRIVATE Constructor: Accessible ONLY inside this class
        private BankAccount(string accountNumber, string holderName, string currency, decimal initialDeposit, bool overdraft)
        {
            AccountNumber = accountNumber;
            AccountHolderName = holderName;
            Currency = currency;
            Balance = initialDeposit;
            IsOverdraftEnabled = overdraft;
        }

        // Static Factory Method 1: Standard Retail Account
        public static BankAccount CreateStandardAccount(string holderName, string currency, decimal initialDeposit)
        {
            ValidateCommonParameters(holderName, currency);

            if (initialDeposit < 50m)
                throw new ArgumentException("Standard accounts require a minimum initial deposit of $50.", nameof(initialDeposit));

            string generatedAccNum = $"STD-{Guid.NewGuid().ToString()[..8].ToUpper()}";
            return new BankAccount(generatedAccNum, holderName, currency.ToUpper(), initialDeposit, overdraft: false);
        }

        // Static Factory Method 2: Premium Corporate Account with Overdraft
        public static BankAccount CreateCorporateAccount(string corporateEntityName, string currency, decimal initialDeposit)
        {
            ValidateCommonParameters(corporateEntityName, currency);

            if (initialDeposit < 10000m)
                throw new ArgumentException("Corporate accounts require a minimum opening liquidity of $10,000.", nameof(initialDeposit));

            string generatedAccNum = $"CORP-{Guid.NewGuid().ToString()[..8].ToUpper()}";
            return new BankAccount(generatedAccNum, corporateEntityName, currency.ToUpper(), initialDeposit, overdraft: true);
        }

        private static void ValidateCommonParameters(string holderName, string currency)
        {
            if (string.IsNullOrWhiteSpace(holderName))
                throw new ArgumentException("Account holder name cannot be empty.", nameof(holderName));

            if (string.IsNullOrWhiteSpace(currency) || !AllowedCurrencies.Contains(currency))
                throw new ArgumentException($"Currency '{currency}' is not supported by clearing house.", nameof(currency));
        }

        public void PrintStatement() =>
            Console.WriteLine($"[Account: {AccountNumber}] Holder: {AccountHolderName} | Balance: {Balance:C} {Currency} | Overdraft: {IsOverdraftEnabled}");
    }

    public static class Program
    {
        public static void Main()
        {
            // Direct instantiation is blocked at compile time:
            // var bad = new BankAccount(...); // COMPILE ERROR: 'BankAccount.BankAccount(...)' is inaccessible due to its protection level

            // Controlled creation via static factories:
            BankAccount retail = BankAccount.CreateStandardAccount("John Doe", "USD", 250m);
            retail.PrintStatement();

            BankAccount enterprise = BankAccount.CreateCorporateAccount("Acme Global Logistics Inc.", "EUR", 50000m);
            enterprise.PrintStatement();

            // Demonstrating validation failure:
            try
            {
                BankAccount.CreateStandardAccount("Jane Doe", "INVALID_CURR", 100m);
            }
            catch (Exception ex)
            {
                Console.WriteLine($"[Expected Validation Rejection]: {ex.Message}");
            }
        }
    }
}
```

**Output & Explanation:**
```
[Account: STD-A3B91C4F] Holder: John Doe | Balance: $250.00 USD | Overdraft: False
[Account: CORP-F8E7D6C5] Holder: Acme Global Logistics Inc. | Balance: €50,000.00 EUR | Overdraft: True
[Expected Validation Rejection]: Currency 'INVALID_CURR' is not supported by clearing house. (Parameter 'currency')
```
*Explanation:*
- Clients cannot bypass business rules because the `new` operator is inaccessible.
- Named static factories make calling code readable (`CreateCorporateAccount` vs generic constructor overloads with boolean flags).

**Design Principle Applied:**
- **Encapsulation & Domain-Driven Design (DDD):** Enforces entity invariants.
- **Factory Method Pattern:** Centralizes creation logic and hides complex instantiation workflows.

**Possible Improvements & Senior Dev Insights:**
- Combine static factory methods with a C# `Result<BankAccount, ValidationError>` return type to eliminate exception-throwing overhead during high-throughput validation pipelines.

**Key Takeaway:**
Private constructors paired with static factory methods prevent invalid object initialization and provide clear, intention-revealing creation semantics.

---

### Q12. Demonstrate why a sealed class cannot be inherited, then extend its functionality using composition or an extension method.

**Definition/Answer:**
- The `sealed` modifier prevents a class from being inherited. If any class attempts to use a sealed class as a base, the C# compiler produces error `CS0509: cannot derive from sealed type`.
- **Why seal a class?**
  1. **Security & Invariant Protection:** Prevents malicious or erroneous overrides from compromising core domain integrity.
  2. **JIT Devirtualization Performance:** The .NET JIT compiler knows no derived classes exist, allowing it to bypass vtable lookups and inline method calls for higher throughput.
- **How to extend without inheritance?**
  1. **Composition (Decorator / Wrapper Pattern):** Hold a private instance of the sealed class and wrap or augment its behavior.
  2. **Extension Methods:** Add compile-time syntactic sugar that appears to attach new methods to the sealed class.

**Real-World Example:**
In a **FinTech Compliance Gateway**, a third-party proprietary library provides a `sealed class SecureTokenGenerator`. We cannot inherit from it to add audit trails or token caching. We use composition to build an `AuditedTokenService` wrapper and an extension method for token validation.

**Code Example:**
```csharp
using System;

namespace InterviewPrep.OOP.Q12
{
    // Sealed vendor-provided infrastructure class
    public sealed class SecureTokenGenerator
    {
        public string GenerateToken(string userId)
        {
            return $"SEC-{userId.ToUpper()}-{Guid.NewGuid().ToString("N")[..12]}";
        }
    }

    #region ATTEMPTING INHERITANCE (Compiler Error)
    /*
    public class SubvertedTokenGenerator : SecureTokenGenerator
    {
        // COMPILE ERROR CS0509: 'SubvertedTokenGenerator': cannot derive from sealed type 'SecureTokenGenerator'
    }
    */
    #endregion

    #region APPROACH 1: Extension Method (Syntactic Extension)
    public static class SecureTokenGeneratorExtensions
    {
        public static bool IsTokenFormatValid(this SecureTokenGenerator _, string token)
        {
            return !string.IsNullOrEmpty(token) && token.StartsWith("SEC-", StringComparison.Ordinal);
        }
    }
    #endregion

    #region APPROACH 2: Composition / Wrapper Pattern (Structural Extension)
    public interface ITokenService
    {
        string GenerateAuditedToken(string userId, string ipAddress);
    }

    public class AuditedTokenService : ITokenService
    {
        // HAS-A relationship (Composition)
        private readonly SecureTokenGenerator _innerGenerator;

        public AuditedTokenService(SecureTokenGenerator innerGenerator)
        {
            _innerGenerator = innerGenerator ?? throw new ArgumentNullException(nameof(innerGenerator));
        }

        public string GenerateAuditedToken(string userId, string ipAddress)
        {
            // Pre-execution audit logging
            Console.WriteLine($"[SECURITY AUDIT] Requesting security token for User '{userId}' from IP '{ipAddress}' at {DateTime.UtcNow:u}");

            // Delegate to sealed inner component
            string token = _innerGenerator.GenerateToken(userId);

            // Post-execution augmentation
            Console.WriteLine($"[SECURITY AUDIT] Token generated successfully: {token[..8]}***");
            return token;
        }
    }
    #endregion

    public static class Program
    {
        public static void Main()
        {
            var rawGenerator = new SecureTokenGenerator();

            Console.WriteLine("--- 1. Using Extension Method ---");
            string testToken = rawGenerator.GenerateToken("usr_771");
            bool isValid = rawGenerator.IsTokenFormatValid(testToken);
            Console.WriteLine($"Token: {testToken} | Is Valid Format: {isValid}");

            Console.WriteLine("\n--- 2. Using Composition (Wrapper Pattern) ---");
            ITokenService auditedService = new AuditedTokenService(rawGenerator);
            string activeToken = auditedService.GenerateAuditedToken("usr_771", "192.168.1.105");
            Console.WriteLine($"Returned Active Token: {activeToken}");
        }
    }
}
```

**Output & Explanation:**
```
--- 1. Using Extension Method ---
Token: SEC-USR_771-a1b2c3d4e5f6 | Is Valid Format: True

--- 2. Using Composition (Wrapper Pattern) ---
[SECURITY AUDIT] Requesting security token for User 'usr_771' from IP '192.168.1.105' at 2026-10-27 06:40:00Z
[SECURITY AUDIT] Token generated successfully: SEC-USR_***
Returned Active Token: SEC-USR_771-a1b2c3d4e5f6
```
*Explanation:*
- Extension methods allow adding utility behaviors without modifying the target class.
- Composition (the Wrapper pattern) encapsulates the sealed instance and adds cross-cutting concerns (auditing, caching, metrics) while adhering to the **Composition over Inheritance** principle.

**Design Principle Applied:**
- **Composition over Inheritance:** Flexible and decoupled.
- **Open/Closed Principle:** Extends behavior without modifying the sealed source.

**Possible Improvements & Senior Dev Insights:**
- In .NET 6/7/8, Microsoft seals many internal framework classes (like `String`, or specific middleware handlers) for JIT devirtualization performance. Design your own domain models as `sealed` by default, unsealing them only when inheritance is explicitly required.

**Key Takeaway:**
When inheritance is blocked by `sealed`, use composition (Decorator/Wrapper) for behavioral expansion and extension methods for utility enhancements.

---

### Q13. Write an extension method for an employee type and explain when it is preferable to modifying the original class.

**Definition/Answer:**
An **extension method** is a static method in a static class with the `this` modifier applied to its first parameter. It enables developers to "add" methods to existing types without modifying the original source code, recompiling the containing assembly, or creating derived subclasses.

**When is an extension method preferable to modifying the original class?**
1. **Third-Party / Unmodifiable Types:** The class resides in an external NuGet package or the .NET Base Class Library (BCL).
2. **Separation of Concerns & Layering:** Core domain entities should not be polluted with context-specific presentation, export formatting, or UI concerns (e.g. `ToExcelRow()`, `ToCsv()`, `ToClaimsPrincipal()`).
3. **Open/Closed Principle:** Adding consumer-specific helper utilities without bloating the core domain model for other consumers.

**Real-World Example:**
In an **Enterprise HRMS Core**, the `Employee` entity represents business data and state. The payroll reporting service needs to compute specialized tax slip headers and net hourly take-home approximations. Modifying the domain entity directly would pollute the domain model with presentation logic. Extension methods in the reporting layer provide this separation cleanly.

**Code Example:**
```csharp
using System;

namespace InterviewPrep.OOP.Q13
{
    // Core Domain Entity (Kept pure, cohesive, and free of formatting logic)
    public class Employee
    {
        public int Id { get; init; }
        public string FirstName { get; init; } = string.Empty;
        public string LastName { get; init; } = string.Empty;
        public decimal AnnualSalary { get; init; }
        public DateTime HireDate { get; init; }
    }

    // Presentation / Payroll Layer Extension Methods
    public static class EmployeeReportingExtensions
    {
        // Extension 1: Presentation formatting helper
        public static string GetFullName(this Employee employee)
        {
            ArgumentNullException.ThrowIfNull(employee);
            return $"{employee.LastName}, {employee.FirstName}";
        }

        // Extension 2: Computed analytical metric
        public static decimal EstimateHourlyRate(this Employee employee, int annualWorkingWeeks = 52, int weeklyHours = 40)
        {
            ArgumentNullException.ThrowIfNull(employee);
            int totalHours = annualWorkingWeeks * weeklyHours;
            if (totalHours <= 0) return 0m;

            return Math.Round(employee.AnnualSalary / totalHours, 2);
        }

        // Extension 3: Tenured status evaluator
        public static bool IsEligibleForLongServiceLeave(this Employee employee, int tenureThresholdYears = 5)
        {
            ArgumentNullException.ThrowIfNull(employee);
            var yearsOfService = (DateTime.UtcNow - employee.HireDate).TotalDays / 365.25;
            return yearsOfService >= tenureThresholdYears;
        }
    }

    public static class Program
    {
        public static void Main()
        {
            var emp = new Employee
            {
                Id = 1042,
                FirstName = "Maria",
                LastName = "Garcia",
                AnnualSalary = 104000m,
                HireDate = new DateTime(2019, 04, 15, 0, 0, 0, DateTimeKind.Utc)
            };

            // Invoking extension methods as if they were instance methods:
            Console.WriteLine($"Full Name:           {emp.GetFullName()}");
            Console.WriteLine($"Est. Hourly Rate:    {emp.EstimateHourlyRate():C}/hr");
            Console.WriteLine($"Long Service Leave:  {(emp.IsEligibleForLongServiceLeave() ? "Eligible" : "Not Yet Eligible")}");

            // Extension methods can also be invoked as traditional static methods:
            // EmployeeReportingExtensions.GetFullName(emp);
        }
    }
}
```

**Output & Explanation:**
```
Full Name:           Garcia, Maria
Est. Hourly Rate:    $50.00/hr
Long Service Leave:  Eligible
```
*Explanation:*
- Extension methods are purely compile-time syntactic sugar. The C# compiler transforms `emp.GetFullName()` into `EmployeeReportingExtensions.GetFullName(emp)`.
- If `emp` is null, an extension method can still be called without immediately throwing a `NullReferenceException` until the method dereferences the parameter internally. Using `ArgumentNullException.ThrowIfNull(employee)` safeguards against this.

**Design Principle Applied:**
- **Single Responsibility Principle:** Domain entities remain focused on business rules; formatting and reporting logic reside in appropriate boundary layers.
- **Open/Closed Principle:** Extends functionality without modifying tested core entities.

**Possible Improvements & Senior Dev Insights:**
- If an instance method on `Employee` shares the exact same signature as an extension method, the **instance method always wins**. The compiler resolves instance methods first and falls back to extension methods only if no match is found.

**Key Takeaway:**
Use extension methods to keep domain entities clean and decouple infrastructure, presentation, or export logic from core models.

---

### Q14. Demonstrate the difference between calling a virtual method and a hidden method through a base reference.

**Definition/Answer:**
- **Virtual Method (`virtual` / `override`):** Resolves at runtime via the object instance's **Virtual Method Table (vtable)**. Calling through a base-class reference dispatches down to the most-derived override.
- **Hidden Method (`new`):** Resolves at compile time based on the **static reference type** of the variable. Calling through a base-class reference executes the base implementation, while calling through a derived reference executes the derived implementation.

**Real-World Example:**
In a **Banking Reporting Engine**, a base `AccountReportGenerator` defines how statements are prepared. If a derived `EncryptedPdfReportGenerator` overrides a virtual formatting method, base polymorphic references use the encryption format. However, if it mistakenly hides a base `Export()` method with `new`, batch processors calling through `AccountReportGenerator` references execute the unencrypted base method, creating a compliance and security issue.

**Code Example:**
```csharp
using System;

namespace InterviewPrep.OOP.Q14
{
    public class DocumentReport
    {
        // 1. Virtual method: Dynamic dispatch intended
        public virtual void RenderHeader()
        {
            Console.WriteLine("[Base Document] === STANDARD PLAINTEXT HEADER ===");
        }

        // 2. Non-virtual method: Will be hidden in child class
        public void PrintSecurityNotice()
        {
            Console.WriteLine("[Base Document] Notice: Standard internal company classification.");
        }
    }

    public class EncryptedFinancialReport : DocumentReport
    {
        // Overrides virtual base method
        public override void RenderHeader()
        {
            Console.WriteLine("[Derived Encrypted] === ENCRYPTED SHA-256 SIGNED HEADER ===");
        }

        // Hides base non-virtual method using 'new'
        public new void PrintSecurityNotice()
        {
            Console.WriteLine("[Derived Encrypted] Notice: TOP SECRET STRICT COMPLIANCE ONLY.");
        }
    }

    public static class Program
    {
        public static void Main()
        {
            // Create instance of derived class
            EncryptedFinancialReport derivedInstance = new EncryptedFinancialReport();

            // Cast to base reference
            DocumentReport baseReference = derivedInstance;

            Console.WriteLine("==================================================");
            Console.WriteLine("1. INVOCATION VIA DERIVED REFERENCE TYPE");
            Console.WriteLine("==================================================");
            derivedInstance.RenderHeader();         // Derived override executed
            derivedInstance.PrintSecurityNotice();  // Derived hidden method executed

            Console.WriteLine("\n==================================================");
            Console.WriteLine("2. INVOCATION VIA BASE REFERENCE TYPE");
            Console.WriteLine("==================================================");
            baseReference.RenderHeader();         // VIRTUAL DISPATCH: Executes Derived override!
            baseReference.PrintSecurityNotice();  // STATIC BINDING: Executes Base method!
        }
    }
}
```

**Output & Explanation:**
```
==================================================
1. INVOCATION VIA DERIVED REFERENCE TYPE
==================================================
[Derived Encrypted] === ENCRYPTED SHA-256 SIGNED HEADER ===
[Derived Encrypted] Notice: TOP SECRET STRICT COMPLIANCE ONLY.

==================================================
2. INVOCATION VIA BASE REFERENCE TYPE
==================================================
[Derived Encrypted] === ENCRYPTED SHA-256 SIGNED HEADER ===
[Base Document] Notice: Standard internal company classification.
```
*Explanation:*
- For `RenderHeader()`, the method is marked `virtual` and `override`. The CLR consults the runtime object's `MethodTable`, executing the derived override regardless of whether the variable is typed as `DocumentReport` or `EncryptedFinancialReport`.
- For `PrintSecurityNotice()`, the derived class hid the method using `new`. When called via `baseReference`, the compiler emits direct static IL calling `DocumentReport.PrintSecurityNotice()`. The runtime derived method is completely bypassed.

**Design Principle Applied:**
- **Polymorphism vs Shadowing:** Illustrates why polymorphic dynamic dispatch is critical for consistent behavioral contracts.
- **Liskov Substitution Principle:** Method hiding with `new` frequently introduces subtle bugs because clients holding a base reference get different behavior than those holding a derived reference.

**Possible Improvements & Senior Dev Insights:**
- If you intend for a method to be polymorphic, always declare it `virtual` in the base and `override` in the derived. Avoid `new` for method declarations unless working around an unmodifiable third-party base class that introduced a conflicting member name in an update.

**Key Takeaway:**
Virtual methods dispatch based on the runtime instance type via the vtable; hidden methods bind at compile time based on the variable's reference type.

---

### Q15. Implement a decorator that adds logging to an existing salary calculation service without changing the original class.

**Definition/Answer:**
The **Decorator Pattern** is a structural design pattern that dynamically attaches additional responsibilities to an object by wrapping it inside a decorator class that implements the same interface.
- It adheres strictly to the **Open/Closed Principle**: new capabilities (logging, caching, metrics, resilience retries) are added without altering or touching the original, tested service code.

**Real-World Example:**
In a **Core Payroll Engine**, an existing `SalaryCalculatorService` contains audited tax logic. A new security compliance requirement mandates logging calculation inputs, execution time, and generated totals. Modifying the original class risks breaking calculations and introduces logging dependencies into core business logic. A logging decorator wraps the service seamlessly.

**Code Example:**
```csharp
using System;
using System.Diagnostics;

namespace InterviewPrep.OOP.Q15
{
    public record SalaryBreakdown(decimal Gross, decimal Net, decimal TotalDeductions);

    // 1. Shared Service Interface Contract
    public interface ISalaryCalculatorService
    {
        SalaryBreakdown CalculateMonthlySalary(int employeeId, decimal grossMonthlyPay);
    }

    // 2. Concrete Core Service (Completely untouched & free of logging concerns)
    public class CoreSalaryCalculatorService : ISalaryCalculatorService
    {
        public SalaryBreakdown CalculateMonthlySalary(int employeeId, decimal grossMonthlyPay)
        {
            // Core business math
            decimal taxDeduction = grossMonthlyPay * 0.22m;
            decimal pensionDeduction = grossMonthlyPay * 0.05m;
            decimal totalDeductions = taxDeduction + pensionDeduction;
            decimal net = grossMonthlyPay - totalDeductions;

            return new SalaryBreakdown(grossMonthlyPay, net, totalDeductions);
        }
    }

    // 3. Decorator Class (Wraps ISalaryCalculatorService and appends cross-cutting logging)
    public class LoggingSalaryCalculatorDecorator : ISalaryCalculatorService
    {
        private readonly ISalaryCalculatorService _inner;

        public LoggingSalaryCalculatorDecorator(ISalaryCalculatorService inner)
        {
            _inner = inner ?? throw new ArgumentNullException(nameof(inner));
        }

        public SalaryBreakdown CalculateMonthlySalary(int employeeId, decimal grossMonthlyPay)
        {
            Console.WriteLine($"[AUDIT LOG - START] Calculating payroll for EmployeeId: {employeeId} | Input Gross: {grossMonthlyPay:C}");
            var stopwatch = Stopwatch.StartNew();

            try
            {
                // Delegate core execution to wrapped instance
                SalaryBreakdown result = _inner.CalculateMonthlySalary(employeeId, grossMonthlyPay);
                stopwatch.Stop();

                Console.WriteLine($"[AUDIT LOG - SUCCESS] Calculated Net: {result.Net:C} | Deductions: {result.TotalDeductions:C} (Elapsed: {stopwatch.ElapsedTicks} ticks)");
                return result;
            }
            catch (Exception ex)
            {
                stopwatch.Stop();
                Console.WriteLine($"[AUDIT LOG - ERROR] Calculation failed for EmployeeId: {employeeId}: {ex.Message}");
                throw;
            }
        }
    }

    public static class Program
    {
        public static void Main()
        {
            // Direct core service without decorator
            ISalaryCalculatorService coreService = new CoreSalaryCalculatorService();

            // Decorate core service transparently
            ISalaryCalculatorService decoratedService = new LoggingSalaryCalculatorDecorator(coreService);

            Console.WriteLine("--- Executing via Logging Decorator ---");
            SalaryBreakdown slip = decoratedService.CalculateMonthlySalary(4092, 10000m);
            Console.WriteLine($"[Client Received] Final Net Pay: {slip.Net:C}");
        }
    }
}
```

**Output & Explanation:**
```
--- Executing via Logging Decorator ---
[AUDIT LOG - START] Calculating payroll for EmployeeId: 4092 | Input Gross: $10,000.00
[AUDIT LOG - SUCCESS] Calculated Net: $7,300.00 | Deductions: $2,700.00 (Elapsed: 145 ticks)
[Client Received] Final Net Pay: $7,300.00
```
*Explanation:*
- Gross: $10,000. Deductions: 22% ($2,200) + 5% ($500) = $2,700. Net: $7,300.
- The client consumes `ISalaryCalculatorService` without knowing or caring whether it is the raw service or wrapped with logging, caching, or profiling.

**Design Principle Applied:**
- **Open/Closed Principle (OCP):** New cross-cutting behaviors are introduced without modifying the core service.
- **Single Responsibility Principle (SRP):** Core service manages math; decorator manages logging and diagnostics.

**Possible Improvements & Senior Dev Insights:**
- In ASP.NET Core DI, decorators can be cleanly registered using the Scrutor library:
  `services.Decorate<ISalaryCalculatorService, LoggingSalaryCalculatorDecorator>();`
- You can chain multiple decorators: `MetricsDecorator(LoggingDecorator(CachingDecorator(CoreService)))`.

**Key Takeaway:**
The Decorator pattern wraps an object behind its interface to append cross-cutting concerns without modifying core logic.

---

### Q16. Refactor a class that directly constructs its dependencies to accept abstractions through constructor injection.

**Definition/Answer:**
Directly instantiating concrete dependencies via the `new` keyword creates tight coupling, prevents unit testing with mocks, and violates the **Dependency Inversion Principle (DIP)**.
- **Refactoring Steps:**
  1. Extract interfaces from concrete dependencies.
  2. Inject those abstractions through the consuming class's constructor.
  3. Store injected dependencies in `private readonly` fields.

**Real-World Example:**
In an **E-Commerce Order Processing Workflow**, the `OrderService` needs to save customer orders to SQL Server and dispatch confirmation emails via SMTP. If `OrderService` does `new SqlDatabaseClient()` and `new SmtpEmailSender()` in its constructor, you cannot run automated unit tests without a live database and SMTP server.

**Code Example:**
```csharp
using System;

namespace InterviewPrep.OOP.Q16
{
    public record Order(int OrderId, string CustomerEmail, decimal Amount);

    #region BEFORE: Tightly Coupled Violation (Anti-Pattern)
    /*
    public class BadOrderService
    {
        private readonly SqlDatabaseClient _database;
        private readonly SmtpEmailSender _mailer;

        public BadOrderService()
        {
            // Tightly coupled to concrete implementations!
            // Impossible to mock in unit tests or swap storage engines.
            _database = new SqlDatabaseClient("Server=prod-sql;Database=Orders;");
            _mailer = new SmtpEmailSender("smtp.sendgrid.net");
        }

        public void ProcessOrder(Order order)
        {
            _database.InsertOrder(order);
            _mailer.Send(order.CustomerEmail, "Order Confirmed");
        }
    }
    */
    #endregion

    #region AFTER: Refactored with Abstractions and Constructor Injection

    // 1. Storage Abstraction
    public interface IOrderRepository
    {
        void InsertOrder(Order order);
    }

    // 2. Messaging Abstraction
    public interface IEmailNotificationService
    {
        void SendOrderConfirmation(string recipientEmail, int orderId);
    }

    // 3. Concrete Implementations
    public class SqlOrderRepository : IOrderRepository
    {
        public void InsertOrder(Order order) => 
            Console.WriteLine($"[SQL DB] Inserted Order #{order.OrderId} for {order.Amount:C} into SQL Server.");
    }

    public class SmtpEmailNotificationService : IEmailNotificationService
    {
        public void SendOrderConfirmation(string recipientEmail, int orderId) => 
            Console.WriteLine($"[SMTP Client] Dispatched email to '{recipientEmail}' for Order #{orderId}.");
    }

    // 4. Test Mock / Stub Implementation for unit testing
    public class InMemoryOrderRepository : IOrderRepository
    {
        public void InsertOrder(Order order) => 
            Console.WriteLine($"[Test InMemory DB] Stored Order #{order.OrderId} safely in RAM.");
    }

    // 5. Decoupled Service adhering to DIP
    public class OrderService
    {
        private readonly IOrderRepository _repository;
        private readonly IEmailNotificationService _emailService;

        // Constructor Injection: Dependencies are explicitly provided from outside
        public OrderService(IOrderRepository repository, IEmailNotificationService emailService)
        {
            _repository = repository ?? throw new ArgumentNullException(nameof(repository));
            _emailService = emailService ?? throw new ArgumentNullException(nameof(emailService));
        }

        public void ProcessOrder(Order order)
        {
            ArgumentNullException.ThrowIfNull(order);

            Console.WriteLine($"[OrderService] Processing business workflow for Order #{order.OrderId}...");
            _repository.InsertOrder(order);
            _emailService.SendOrderConfirmation(order.CustomerEmail, order.OrderId);
            Console.WriteLine("[OrderService] Order processed successfully.");
        }
    }

    #endregion

    public static class Program
    {
        public static void Main()
        {
            Console.WriteLine("=== SCENARIO 1: Production Runtime Environment ===");
            IOrderRepository prodRepo = new SqlOrderRepository();
            IEmailNotificationService prodMailer = new SmtpEmailNotificationService();
            var prodOrderService = new OrderService(prodRepo, prodMailer);

            prodOrderService.ProcessOrder(new Order(8801, "customer@domain.com", 249.99m));

            Console.WriteLine("\n=== SCENARIO 2: Unit Testing Simulation (No DB or SMTP needed) ===");
            IOrderRepository testRepo = new InMemoryOrderRepository();
            // Using a mock/stub lambda for email
            IEmailNotificationService mockMailer = new MockEmailService();
            var testOrderService = new OrderService(testRepo, mockMailer);

            testOrderService.ProcessOrder(new Order(8802, "test@domain.com", 19.99m));
        }

        private class MockEmailService : IEmailNotificationService
        {
            public void SendOrderConfirmation(string recipientEmail, int orderId) =>
                Console.WriteLine($"[Mock Email] Verified: SendOrderConfirmation called for Order #{orderId}");
        }
    }
}
```

**Output & Explanation:**
```
=== SCENARIO 1: Production Runtime Environment ===
[OrderService] Processing business workflow for Order #8801...
[SQL DB] Inserted Order #8801 for $249.99 into SQL Server.
[SMTP Client] Dispatched email to 'customer@domain.com' for Order #8801.
[OrderService] Order processed successfully.

=== SCENARIO 2: Unit Testing Simulation (No DB or SMTP needed) ===
[OrderService] Processing business workflow for Order #8802...
[Test InMemory DB] Stored Order #8802 safely in RAM.
[Mock Email] Verified: SendOrderConfirmation called for Order #8802
[OrderService] Order processed successfully.
```
*Explanation:*
- `OrderService` no longer controls the creation of its dependencies.
- In production, real SQL and SMTP instances are supplied. In tests, lightweight in-memory stubs or Moq/NSubstitute mocks can be injected without spinning up infrastructure.

**Design Principle Applied:**
- **Dependency Inversion Principle (DIP):** High-level modules (`OrderService`) do not depend on low-level modules (`SqlDatabaseClient`); both depend on abstractions (`IOrderRepository`).
- **Inversion of Control (IoC):** Control of dependency lifecycle is shifted to the caller or DI container.

**Possible Improvements & Senior Dev Insights:**
- Use primary constructors in C# 12 to make constructor injection concise:
  `public class OrderService(IOrderRepository repository, IEmailNotificationService emailService)`

**Key Takeaway:**
Inject abstractions via constructors rather than instantiating concrete classes internally to achieve loose coupling and testability.

---

### Q17. Implement a generic repository interface and explain where a generic abstraction is useful and where it becomes too restrictive.

**Definition/Answer:**
A **Generic Repository Interface** (`IRepository<T, TId>`) abstracts common CRUD (Create, Read, Update, Delete) persistence operations across multiple domain entities using C# generics and constraints.
- **Where it is useful:** Rapid prototyping, administrative microservices, or standard CRUD workflows where operations are homogeneous across entities.
- **Where it becomes too restrictive / an anti-pattern:** Complex enterprise domains where queries require eager-loading graphs, projections (`.Select()`), batch operations, full-text search, or transactional unit-of-work boundaries. A generic repository often ends up either leaking `IQueryable` (defeating the repository's purpose) or exploding with specialized methods (`GetByCustomerWithOrdersAndLinesAsync`), becoming a maintenance bottleneck.

**Real-World Example:**
In an **E-Commerce Architecture**, `Product` and `Customer` entities share basic ID lookups and inserts. However, `Order` requires complex aggregate root operations that do not fit a generic interface.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace InterviewPrep.OOP.Q17
{
    // Domain entity contract
    public interface IEntity<TId>
    {
        TId Id { get; }
    }

    public record Product(int Id, string Sku, string Title, decimal Price) : IEntity<int>;
    public record Customer(Guid Id, string Email, string FullName) : IEntity<Guid>;

    // 1. Generic Repository Abstraction with Type Constraints
    public interface IRepository<T, TId> where T : class, IEntity<TId>
    {
        T? GetById(TId id);
        IReadOnlyList<T> GetAll();
        void Add(T entity);
        void Delete(TId id);
    }

    // 2. In-Memory Generic Repository Implementation
    public class InMemoryRepository<T, TId> : IRepository<T, TId> where T : class, IEntity<TId>
    {
        protected readonly Dictionary<TId, T> Storage = new();

        public virtual T? GetById(TId id) => 
            Storage.TryGetValue(id, out var entity) ? entity : null;

        public virtual IReadOnlyList<T> GetAll() => 
            Storage.Values.ToList().AsReadOnly();

        public virtual void Add(T entity)
        {
            ArgumentNullException.ThrowIfNull(entity);
            Storage[entity.Id] = entity;
        }

        public virtual void Delete(TId id) => Storage.Remove(id);
    }

    // 3. Specialized Repository extending generic base when domain requirements grow
    public interface IProductRepository : IRepository<Product, int>
    {
        // Specialized domain query that doesn't fit standard CRUD
        IReadOnlyList<Product> SearchByPriceRange(decimal minPrice, decimal maxPrice);
    }

    public class ProductRepository : InMemoryRepository<Product, int>, IProductRepository
    {
        public IReadOnlyList<Product> SearchByPriceRange(decimal minPrice, decimal maxPrice)
        {
            return Storage.Values
                .Where(p => p.Price >= minPrice && p.Price <= maxPrice)
                .OrderBy(p => p.Price)
                .ToList();
        }
    }

    public static class Program
    {
        public static void Main()
        {
            Console.WriteLine("--- 1. Using Standard Generic Repository for Customers ---");
            IRepository<Customer, Guid> customerRepo = new InMemoryRepository<Customer, Guid>();
            var custId = Guid.NewGuid();
            customerRepo.Add(new Customer(custId, "sarah@tech.org", "Sarah Jenkins"));
            Console.WriteLine($"Retrieved Customer: {customerRepo.GetById(custId)?.FullName}");

            Console.WriteLine("\n--- 2. Using Specialized Repository for Products ---");
            IProductRepository productRepo = new ProductRepository();
            productRepo.Add(new Product(1, "SKU-LAPTOP", "Workstation Pro Laptop", 1899.99m));
            productRepo.Add(new Product(2, "SKU-MOUSE", "Wireless Ergonomic Mouse", 49.99m));
            productRepo.Add(new Product(3, "SKU-MONITOR", "4K Ultra-Wide Monitor", 799.99m));

            var affordableGear = productRepo.SearchByPriceRange(20m, 800m);
            Console.WriteLine($"Products matching budget ($20-$800): {affordableGear.Count} items found.");
            foreach (var prod in affordableGear)
            {
                Console.WriteLine($" -> {prod.Title} - {prod.Price:C}");
            }
        }
    }
}
```

**Output & Explanation:**
```
--- 1. Using Standard Generic Repository for Customers ---
Retrieved Customer: Sarah Jenkins

--- 2. Using Specialized Repository for Products ---
Products matching budget ($20-$800): 2 items found.
 -> Wireless Ergonomic Mouse - $49.99
 -> 4K Ultra-Wide Monitor - $799.99
```
*Explanation:*
- Generic repositories work well for standard CRUD operations across multiple entities.
- When entity requirements expand (e.g. price range search, graph queries), extend the generic contract into a dedicated interface (`IProductRepository`) rather than overloading the base generic repository.

**Design Principle Applied:**
- **DRY (Don't Repeat Yourself):** Centralizes recurring CRUD patterns across entities.
- **Interface Segregation:** Base generic operations are segregated from specialized domain queries.

**Possible Improvements & Senior Dev Insights:**
- *Architectural Consideration:* In modern Entity Framework Core projects, `DbContext` is already a Unit of Work and `DbSet<T>` is already a Generic Repository. Wrapping EF Core in another generic repository often adds an unnecessary layer of abstraction. For complex queries, consider CQRS with MediatR instead.

**Key Takeaway:**
Generic repositories reduce CRUD boilerplate for simple entities, but specialized domain queries require dedicated interfaces or CQRS handlers.

---

### Q18. Design a promotion/discount policy using polymorphism instead of a long switch statement.

**Definition/Answer:**
Using a `switch` statement on discount or customer types violates the **Open/Closed Principle**:
```csharp
// Fragile Anti-Pattern:
switch(discountType) { case DiscountType.Vip: ... case DiscountType.BlackFriday: ... }
```
Every new marketing campaign requires modifying the switch statement, with risk of missing cases.
- **Polymorphic Redesign:** Define an `IDiscountPolicy` interface. Each promotion strategy implements the interface as an independent, testable class. A composite discount evaluator applies policies dynamically.

**Real-World Example:**
In a **Retail Checkout & Promotion Engine**, different discount rules apply:
1. `PercentageDiscountPolicy` (e.g., 20% off for VIP members).
2. `ThresholdDiscountPolicy` (e.g., $50 off orders over $300).
3. `BuyOneGetOnePolicy` (BOGO seasonal flash sales).
The checkout engine evaluates all active policies polymorphically without knowing their underlying formulas.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

namespace InterviewPrep.OOP.Q18
{
    public record OrderSummary(string OrderId, decimal Subtotal, int TotalItems, bool IsVipCustomer);

    // 1. Polymorphic Policy Contract
    public interface IDiscountPolicy
    {
        string PromotionName { get; }
        decimal CalculateDiscount(OrderSummary order);
    }

    // 2. Concrete Policy: VIP Tier Percentage
    public class VipTierDiscountPolicy : IDiscountPolicy
    {
        private readonly decimal _percentage;
        public string PromotionName => $"VIP {_percentage:P0} Loyalty Discount";

        public VipTierDiscountPolicy(decimal percentage = 0.15m) => _percentage = percentage;

        public decimal CalculateDiscount(OrderSummary order) =>
            order.IsVipCustomer ? Math.Round(order.Subtotal * _percentage, 2) : 0m;
    }

    // 3. Concrete Policy: Big Spender Threshold
    public class BulkSpendThresholdDiscountPolicy : IDiscountPolicy
    {
        private readonly decimal _threshold;
        private readonly decimal _flatDiscount;
        public string PromotionName => $"Bulk Spend (${_threshold}+ save ${_flatDiscount})";

        public BulkSpendThresholdDiscountPolicy(decimal threshold = 200m, decimal flatDiscount = 30m)
        {
            _threshold = threshold;
            _flatDiscount = flatDiscount;
        }

        public decimal CalculateDiscount(OrderSummary order) =>
            order.Subtotal >= _threshold ? _flatDiscount : 0m;
    }

    // 4. Concrete Policy: Flash Sale Percentage
    public class SeasonalFlashSaleDiscountPolicy : IDiscountPolicy
    {
        public string PromotionName => "Black Friday 10% Storewide";

        public decimal CalculateDiscount(OrderSummary order) =>
            Math.Round(order.Subtotal * 0.10m, 2);
    }

    // 5. Checkout Engine evaluating policies polymorphically
    public class PromotionEngine
    {
        private readonly IEnumerable<IDiscountPolicy> _policies;

        public PromotionEngine(IEnumerable<IDiscountPolicy> policies)
        {
            _policies = policies ?? throw new ArgumentNullException(nameof(policies));
        }

        public (IDiscountPolicy? BestPolicy, decimal DiscountAmount, decimal FinalTotal) ApplyBestDiscount(OrderSummary order)
        {
            IDiscountPolicy? bestPolicy = null;
            decimal maxDiscount = 0m;

            foreach (var policy in _policies)
            {
                decimal discount = policy.CalculateDiscount(order);
                Console.WriteLine($"[Policy Check] '{policy.PromotionName}' yields discount: {discount:C}");

                if (discount > maxDiscount)
                {
                    maxDiscount = discount;
                    bestPolicy = policy;
                }
            }

            decimal finalTotal = Math.Max(order.Subtotal - maxDiscount, 0m);
            return (bestPolicy, maxDiscount, finalTotal);
        }
    }

    public static class Program
    {
        public static void Main()
        {
            var activePolicies = new IDiscountPolicy[]
            {
                new VipTierDiscountPolicy(0.15m),
                new BulkSpendThresholdDiscountPolicy(threshold: 250m, flatDiscount: 45m),
                new SeasonalFlashSaleDiscountPolicy()
            };

            var engine = new PromotionEngine(activePolicies);

            var sampleOrder = new OrderSummary("ORD-5541", Subtotal: 300m, TotalItems: 4, IsVipCustomer: true);
            Console.WriteLine($"Evaluating Order {sampleOrder.OrderId} (Subtotal: {sampleOrder.Subtotal:C}, VIP: {sampleOrder.IsVipCustomer}):\n");

            var result = engine.ApplyBestDiscount(sampleOrder);

            Console.WriteLine("\n--------------------------------------------------");
            Console.WriteLine($"Selected Best Policy: {result.BestPolicy?.PromotionName}");
            Console.WriteLine($"Discount Applied:     {result.DiscountAmount:C}");
            Console.WriteLine($"Final Amount Due:     {result.FinalTotal:C}");
        }
    }
}
```

**Output & Explanation:**
```
Evaluating Order ORD-5541 (Subtotal: $300.00, VIP: True):

[Policy Check] 'VIP 15% Loyalty Discount' yields discount: $45.00
[Policy Check] 'Bulk Spend ($250+ save $45)' yields discount: $45.00
[Policy Check] 'Black Friday 10% Storewide' yields discount: $30.00

--------------------------------------------------
Selected Best Policy: VIP 15% Loyalty Discount
Discount Applied:     $45.00
Final Amount Due:     $255.00
```
*Explanation:*
- Subtotal: $300. VIP discount (15%): $45. Bulk threshold ($250+): $45. Flash sale (10%): $30.
- The engine iterates over registered `IDiscountPolicy` implementations polymorphically, selecting the best promotion for the customer.
- Adding a `FirstTimeCustomerPolicy` or `CouponCodePolicy` requires zero modifications to `PromotionEngine`.

**Design Principle Applied:**
- **Open/Closed Principle (OCP):** New promotions are added by writing new policy classes, without modifying existing logic.
- **Polymorphism & Strategy Pattern:** Decouples discount evaluation from checkout orchestration.

**Possible Improvements & Senior Dev Insights:**
- Combine policies using a **Composite Specification Pattern** (e.g. `CompoundDiscountPolicy` that stacks eligible discounts according to business rules).

**Key Takeaway:**
Replace complex conditional branching with polymorphic strategy policies to keep business rules extensible and testable.

---

### Q19. Demonstrate object composition by creating an Employee that contains separate salary and notification services.

**Definition/Answer:**
**Composition over Inheritance** is an OOP architectural tenet stating that classes should achieve polymorphic behavior and code reuse by **containing instances of other classes ("HAS-A")** rather than inheriting behavior from a base class ("IS-A").
- **Why composition over inheritance?**
  1. Inheritance is rigid and compile-time bound; composition can be reconfigured dynamically at runtime.
  2. Inheritance exposes derived classes to the base class's internal state ("fragile base class problem"); composition respects encapsulation boundaries.
  3. Avoids deep class hierarchies (e.g. `ContractorManagerWithSmsAlerts`).

**Real-World Example:**
In an **HRMS Enterprise Platform**, an `Employee` has an identity and profile data. However, their salary calculation rules and alert preferences vary by worker type. Instead of inheriting from multiple base classes, `Employee` is composed of an `ISalaryCalculator` and an `INotificationService`.

**Code Example:**
```csharp
using System;

namespace InterviewPrep.OOP.Q19
{
    // Abstraction 1: Salary computation behavior
    public interface ISalaryCalculator
    {
        decimal CalculatePay(decimal hoursWorked, decimal baseRate);
    }

    // Abstraction 2: Notification dispatch behavior
    public interface INotificationDispatcher
    {
        void Notify(string recipient, string message);
    }

    // Concrete Salary Strategies
    public class SalariedCompensationCalculator : ISalaryCalculator
    {
        public decimal CalculatePay(decimal hoursWorked, decimal baseRate) => baseRate; // Fixed monthly salary
    }

    public class HourlyContractCompensationCalculator : ISalaryCalculator
    {
        public decimal CalculatePay(decimal hoursWorked, decimal baseRate) => hoursWorked * baseRate;
    }

    // Concrete Notification Dispatchers
    public class EmailDispatcher : INotificationDispatcher
    {
        public void Notify(string recipient, string message) => 
            Console.WriteLine($"[EMAIL -> {recipient}]: {message}");
    }

    public class SmsDispatcher : INotificationDispatcher
    {
        public void Notify(string recipient, string message) => 
            Console.WriteLine($"[SMS -> {recipient}]: {message}");
    }

    // Composed Domain Class ("HAS-A" SalaryCalculator, "HAS-A" NotificationDispatcher)
    public class Employee
    {
        public int Id { get; }
        public string Name { get; }
        public string ContactAddress { get; }
        public decimal Rate { get; }

        // Composed dependencies
        private ISalaryCalculator _salaryCalculator;
        private INotificationDispatcher _notificationDispatcher;

        public Employee(
            int id, 
            string name, 
            string contactAddress, 
            decimal rate, 
            ISalaryCalculator salaryCalculator, 
            INotificationDispatcher notificationDispatcher)
        {
            Id = id;
            Name = name;
            ContactAddress = contactAddress;
            Rate = rate;
            _salaryCalculator = salaryCalculator ?? throw new ArgumentNullException(nameof(salaryCalculator));
            _notificationDispatcher = notificationDispatcher ?? throw new ArgumentNullException(nameof(notificationDispatcher));
        }

        // Behavior can be swapped dynamically at runtime
        public void ChangeCompensationPlan(ISalaryCalculator newCalculator)
        {
            _salaryCalculator = newCalculator ?? throw new ArgumentNullException(nameof(newCalculator));
            Console.WriteLine($"[HR Audit] Compensation plan updated for {Name}.");
        }

        public void ChangeNotificationPreference(INotificationDispatcher newDispatcher)
        {
            _notificationDispatcher = newDispatcher ?? throw new ArgumentNullException(nameof(newDispatcher));
            Console.WriteLine($"[HR Audit] Notification preference updated for {Name}.");
        }

        public void ProcessPayroll(decimal hoursWorked)
        {
            decimal totalPay = _salaryCalculator.CalculatePay(hoursWorked, Rate);
            Console.WriteLine($"[Payroll Processed] {Name} earned: {totalPay:C}");
            _notificationDispatcher.Notify(ContactAddress, $"Your payslip of {totalPay:C} has been credited to your account.");
        }
    }

    public static class Program
    {
        public static void Main()
        {
            // Worker 1: Salaried Executive with Email alerts
            var executive = new Employee(
                101, 
                "Arthur Pendelton", 
                "arthur@corp.com", 
                rate: 9500m, 
                new SalariedCompensationCalculator(), 
                new EmailDispatcher());

            executive.ProcessPayroll(hoursWorked: 160);

            Console.WriteLine("\n--------------------------------------------------");

            // Worker 2: Hourly Contractor with SMS alerts
            var contractor = new Employee(
                202, 
                "Elena Rostova", 
                "+1-555-0199", 
                rate: 85m, 
                new HourlyContractCompensationCalculator(), 
                new SmsDispatcher());

            contractor.ProcessPayroll(hoursWorked: 40);

            Console.WriteLine("\n--- Runtime Behavior Modification via Composition ---");
            // Contractor transitions to full-time salaried employee
            contractor.ChangeCompensationPlan(new SalariedCompensationCalculator());
            contractor.ChangeNotificationPreference(new EmailDispatcher());
            contractor.ProcessPayroll(hoursWorked: 160);
        }
    }
}
```

**Output & Explanation:**
```
[Payroll Processed] Arthur Pendelton earned: $9,500.00
[EMAIL -> arthur@corp.com]: Your payslip of $9,500.00 has been credited to your account.

--------------------------------------------------
[Payroll Processed] Elena Rostova earned: $3,400.00
[SMS -> +1-555-0199]: Your payslip of $3,400.00 has been credited to your account.

--- Runtime Behavior Modification via Composition ---
[HR Audit] Compensation plan updated for Elena Rostova.
[HR Audit] Notification preference updated for Elena Rostova.
[Payroll Processed] Elena Rostova earned: $85.00
[EMAIL -> +1-555-0199]: Your payslip of $85.00 has been credited to your account.
```
*Explanation:*
- Elena earns $3,400 for 40 hours at $85/hr. When transitioned to the salaried plan, her compensation strategy switches dynamically at runtime without reinstantiating the object.
- Achieving this flexibility through inheritance would require instantiating a completely new class hierarchy branch.

**Design Principle Applied:**
- **Composition over Inheritance:** Flexible and decoupled.
- **Single Responsibility Principle:** `Employee` manages state; calculators and dispatchers handle computation and messaging.

**Possible Improvements & Senior Dev Insights:**
- In domain-driven design, entity objects like `Employee` typically manage business state, while services like `PayrollDomainService` coordinate external dependencies rather than storing services as entity fields.

**Key Takeaway:**
Favor composition over inheritance to allow swapping behaviors at runtime while avoiding rigid class hierarchies.

---

### Q20. Write unit-test-friendly salary calculation code and explain how dependency inversion helps testing.

**Definition/Answer:**
Writing **unit-test-friendly code** requires isolating the business logic under test from external side-effects (databases, network calls, clock/time dependencies, third-party APIs).
- **How Dependency Inversion Principle (DIP) enables testing:**
  DIP mandates that high-level modules depend on abstractions, not concrete implementations.
  1. We can inject lightweight in-memory **stubs, fakes, or mocks** during unit tests.
  2. Tests run entirely in-memory in microseconds, without needing a database connection or network access.
  3. Edge cases (timeouts, API failures, leap years) can be simulated easily by configuring mock responses.

**Real-World Example:**
In a **Global Tax Compliance Engine**, calculating year-end net pay requires:
1. Real-time tax bracket rates from a government REST API (`ITaxRateService`).
2. The current business execution date (`IDateTimeProvider`) to determine whether year-end holiday bonuses apply.
If these dependencies are hardcoded with `DateTime.UtcNow` and `new HttpClient()`, writing deterministic, repeatable unit tests is impossible.

**Code Example:**
```csharp
using System;

namespace InterviewPrep.OOP.Q20
{
    // 1. Dependency Abstraction: External Tax Authority API
    public interface ITaxRateService
    {
        decimal GetApplicableTaxRate(int employeeId, string countryCode);
    }

    // 2. Dependency Abstraction: Clock provider for deterministic time
    public interface IDateTimeProvider
    {
        DateTime UtcNow { get; }
    }

    // 3. Domain Model
    public record PayrollCalculationResult(int EmployeeId, decimal Gross, decimal TaxDeduction, decimal NetPay, bool BonusApplied);

    // 4. System Under Test (SUT): Fully testable payroll calculator
    public class PayrollProcessor
    {
        private readonly ITaxRateService _taxRateService;
        private readonly IDateTimeProvider _dateTimeProvider;

        public PayrollProcessor(ITaxRateService taxRateService, IDateTimeProvider dateTimeProvider)
        {
            _taxRateService = taxRateService ?? throw new ArgumentNullException(nameof(taxRateService));
            _dateTimeProvider = dateTimeProvider ?? throw new ArgumentNullException(nameof(dateTimeProvider));
        }

        public PayrollCalculationResult ProcessMonthlyPayroll(int employeeId, string countryCode, decimal grossPay)
        {
            if (grossPay < 0m)
                throw new ArgumentException("Gross pay cannot be negative.", nameof(grossPay));

            // Fetch dynamic external tax bracket
            decimal taxRate = _taxRateService.GetApplicableTaxRate(employeeId, countryCode);

            // Time-dependent logic: December qualifies for annual 10% holiday incentive
            bool isDecemberYearEnd = _dateTimeProvider.UtcNow.Month == 12;
            decimal bonusAmount = isDecemberYearEnd ? Math.Round(grossPay * 0.10m, 2) : 0m;

            decimal totalTaxable = grossPay + bonusAmount;
            decimal taxDeduction = Math.Round(totalTaxable * taxRate, 2);
            decimal netPay = totalTaxable - taxDeduction;

            return new PayrollCalculationResult(employeeId, grossPay, taxDeduction, netPay, isDecemberYearEnd);
        }
    }

    #region UNIT TEST SUITE (Simulating xUnit / NUnit without external packages)

    public static class PayrollProcessorTests
    {
        // Fake / Stub implementations for testing
        private class StubTaxRateService : ITaxRateService
        {
            public decimal RateToReturn { get; set; } = 0.20m;
            public decimal GetApplicableTaxRate(int employeeId, string countryCode) => RateToReturn;
        }

        private class StubDateTimeProvider : IDateTimeProvider
        {
            public DateTime CurrentTime { get; set; } = new DateTime(2026, 06, 15, 0, 0, 0, DateTimeKind.Utc);
            public DateTime UtcNow => CurrentTime;
        }

        // Test 1: Standard month without year-end bonus
        public static void Should_Calculate_Correct_Net_In_Standard_Month()
        {
            // Arrange
            var taxStub = new StubTaxRateService { RateToReturn = 0.25m }; // 25% tax
            var timeStub = new StubDateTimeProvider { CurrentTime = new DateTime(2026, 05, 10, 0, 0, 0, DateTimeKind.Utc) }; // May
            var sut = new PayrollProcessor(taxStub, timeStub);

            // Act
            var result = sut.ProcessMonthlyPayroll(101, "US", 1000m);

            // Assert: Gross 1000, Tax 250 (25%), Net 750, No bonus
            bool pass = result.NetPay == 750m && !result.BonusApplied;
            Console.WriteLine($"[TEST 1] Standard Month Net Calculation: {(pass ? "PASS" : "FAIL")} (Net: {result.NetPay:C})");
        }

        // Test 2: December bonus triggers correctly
        public static void Should_Apply_Bonus_When_Processed_In_December()
        {
            // Arrange
            var taxStub = new StubTaxRateService { RateToReturn = 0.20m }; // 20% tax
            var timeStub = new StubDateTimeProvider { CurrentTime = new DateTime(2026, 12, 24, 0, 0, 0, DateTimeKind.Utc) }; // December!
            var sut = new PayrollProcessor(taxStub, timeStub);

            // Act: Gross 2000 + 10% bonus (200) = 2200 total taxable. Tax 20% of 2200 = 440. Net = 1760.
            var result = sut.ProcessMonthlyPayroll(102, "US", 2000m);

            // Assert
            bool pass = result.NetPay == 1760m && result.BonusApplied;
            Console.WriteLine($"[TEST 2] December Holiday Bonus Trigger:   {(pass ? "PASS" : "FAIL")} (Net: {result.NetPay:C}, Bonus: {result.BonusApplied})");
        }
    }

    #endregion

    public static class Program
    {
        public static void Main()
        {
            Console.WriteLine("=== Running In-Memory Unit Tests with Dependency Inversion ===");
            PayrollProcessorTests.Should_Calculate_Correct_Net_In_Standard_Month();
            PayrollProcessorTests.Should_Apply_Bonus_When_Processed_In_December();
        }
    }
}
```

**Output & Explanation:**
```
=== Running In-Memory Unit Tests with Dependency Inversion ===
[TEST 1] Standard Month Net Calculation: PASS (Net: $750.00)
[TEST 2] December Holiday Bonus Trigger:   PASS (Net: $1,760.00, Bonus: True)
```
*Explanation:*
- In Test 1, the time stub simulates May. Net pay is computed without the bonus ($1000 - 25% = $750).
- In Test 2, the time stub simulates December. The calculation correctly applies the 10% holiday bonus ($2000 + $200 = $2200; $2200 - 20% ($440) = $1760).
- Both tests execute in memory without calling a live tax API or waiting for the calendar to reach December.

**Design Principle Applied:**
- **Dependency Inversion Principle (DIP):** `PayrollProcessor` depends on `ITaxRateService` and `IDateTimeProvider`, not concrete HTTP clients or system clocks.
- **Testability & Inversion of Control:** Dependencies are provided externally, allowing full control over test preconditions.

**Possible Improvements & Senior Dev Insights:**
- In .NET 8+, Microsoft introduced the built-in `TimeProvider` class (`System.TimeProvider`), eliminating the need to write custom `IDateTimeProvider` interfaces. Use `TimeProvider.System` in production and `FakeTimeProvider` from `Microsoft.Extensions.TimeProvider.Testing` in tests.

**Key Takeaway:**
Abstract external boundaries behind interfaces so you can inject deterministic test stubs and test business logic reliably in isolation.

---

## Senior Developer OOP & SOLID Cheatsheet

| Concept | Key Question Asked by Interviewers | Senior Rule of Thumb |
| :--- | :--- | :--- |
| **Constructor Execution Order** | *What is the order of execution between base and derived classes?* | Field initializers run derived-to-base; constructor bodies run base-to-derived. Never call virtual methods inside constructors. |
| **Overriding vs Hiding** | *What is the difference between `override` and `new`?* | `override` uses dynamic runtime dispatch via the vtable; `new` statically binds at compile time based on the reference type. |
| **Default Interface Methods** | *When should you use DIM (C# 8+)?* | Primarily for non-breaking API evolution across library versions. Must be called through an interface reference. |
| **Single Responsibility (SRP)** | *How do you know a class violates SRP?* | It has more than one reason to change (e.g. data validation, financial formulas, and database access in one class). |
| **Open/Closed (OCP)** | *How do you eliminate switch/if-else ladders?* | Use the Strategy or Specification pattern combined with a dictionary lookup or DI container registration. |
| **Liskov Substitution (LSP)** | *Why is Square inheriting from Rectangle an LSP violation?* | A Square breaks the behavioral invariants of a Rectangle by linking Width and Height mutations together. |
| **Interface Segregation (ISP)** | *What is the symptom of an ISP violation?* | Implementers throwing `NotImplementedException` or providing empty stub bodies for irrelevant methods. |
| **Dependency Inversion (DIP)** | *How does DIP differ from Dependency Injection?* | DIP is the architectural principle (depend on abstractions); Dependency Injection is the design pattern / plumbing technique used to achieve it. |
| **Composition vs Inheritance** | *When should you favor composition?* | Almost always. "HAS-A" allows dynamic runtime behavioral swapping and avoids the fragile base class problem. |
| **Testability & Mocking** | *How do you handle `DateTime.UtcNow` in unit tests?* | Abstract time behind `TimeProvider` (.NET 8+) or a custom clock interface so tests can control time deterministically. |
