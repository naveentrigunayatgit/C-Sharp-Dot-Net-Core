# Part 1B: OOP & SOLID Scenario-Based Interview Guide

> **Target Audience:** Mid-to-Senior C#/.NET Developers  
> **Perspective:** 7-Year Experienced Senior C# Developer & Technical Lead  
> **Focus:** Architectural Design Thinking, SOLID Principles in Practice, Real-World Scenarios, and Production-Grade C# Implementation

---

### Q1. Your HRMS application calculates salaries differently for Grade A, B, and C. A new grade is added every few months. How would you design the calculation engine to follow OCP?

**Definition/Answer:**
To follow the Open/Closed Principle (OCP)—where a system is open for extension but closed for modification—we eliminate monolithic switch statements and conditional cascades (`if-else`) by implementing the **Strategy Pattern** paired with **Dependency Injection (DI)**. Each salary grade gets its own encapsulated calculation strategy implementing a common interface (`ISalaryCalculator`). When a new grade is introduced, we simply add a new class implementing the interface and register it in the DI container. The core execution engine remains untouched.

**Real-World Example:**
In an enterprise HRMS (like Workday or SAP SuccessFactors), base salary calculation varies across Grade A (executive with stock grants and performance bonuses), Grade B (salaried with standard health allowances), and Grade C (hourly with overtime multipliers). When HR introduces "Grade D (Gig-Contractor)", we deploy a new strategy assembly without risking regressions in Grade A, B, or C payroll logic.

**Code Example:**
```csharp
// Strategy Abstraction
public interface ISalaryCalculator
{
    string Grade { get; }
    decimal CalculateSalary(Employee employee, decimal baseRate, int hoursOrUnits);
}

// Concrete Strategy for Grade A (Executive)
public class GradeASalaryCalculator : ISalaryCalculator
{
    public string Grade => "A";
    public decimal CalculateSalary(Employee employee, decimal baseRate, int hoursOrUnits)
    {
        // Executive: Base + 30% allowance + management incentive
        return (baseRate * 1.30m) + (hoursOrUnits * 50m);
    }
}

// Concrete Strategy for Grade B (Full-Time Salaried)
public class GradeBSalaryCalculator : ISalaryCalculator
{
    public string Grade => "B";
    public decimal CalculateSalary(Employee employee, decimal baseRate, int hoursOrUnits)
    {
        // Standard: Base + 10% allowance
        return baseRate * 1.10m;
    }
}

// Newly added Grade C without modifying existing classes
public class GradeCSalaryCalculator : ISalaryCalculator
{
    public string Grade => "C";
    public decimal CalculateSalary(Employee employee, decimal baseRate, int hoursOrUnits)
    {
        // Hourly: Direct hourly rate * hours worked
        return baseRate * hoursOrUnits;
    }
}

// Engine closed for modification, open to new strategies via DI
public class PayrollEngine
{
    private readonly Dictionary<string, ISalaryCalculator> _calculators;

    public PayrollEngine(IEnumerable<ISalaryCalculator> calculators)
    {
        _calculators = calculators.ToDictionary(c => c.Grade, StringComparer.OrdinalIgnoreCase);
    }

    public decimal ProcessSalary(Employee emp, decimal baseRate, int hoursOrUnits)
    {
        if (!_calculators.TryGetValue(emp.Grade, out var calculator))
        {
            throw new NotSupportedException($"Salary calculation for grade '{emp.Grade}' is not configured.");
        }

        return calculator.CalculateSalary(emp, baseRate, hoursOrUnits);
    }
}

public record Employee(string Id, string Name, string Grade);

// Program demonstration
public class Program
{
    public static void Main()
    {
        var strategies = new ISalaryCalculator[]
        {
            new GradeASalaryCalculator(),
            new GradeBSalaryCalculator(),
            new GradeCSalaryCalculator()
        };

        var engine = new PayrollEngine(strategies);
        var exec = new Employee("E101", "Sophia", "A");
        var salary = engine.ProcessSalary(exec, baseRate: 10000m, hoursOrUnits: 40);

        Console.WriteLine($"{exec.Name} (Grade {exec.Grade}) Salary: ${salary:N2}");
    }
}
```

*Expected Output:*
```text
Sophia (Grade A) Salary: $15,000.00
```

**Key Takeaway:**
OCP is achieved when adding new business rules requires writing *new classes*, not altering existing, battle-tested execution engines.

---

### Q2. You have Employee, Manager, and ContractEmployee classes. A method accepts Employee but crashes when it receives a particular subtype. How would you investigate an LSP violation?

**Definition/Answer:**
A Liskov Substitution Principle (LSP) violation occurs when a derived class cannot be substituted for its base class without breaking the program's correctness or throwing unexpected exceptions. 

To investigate:
1. **Analyze the Call Stack & Exception:** Identify whether the derived class throws `NotImplementedException`, `NotSupportedException`, or has stricter preconditions (e.g., throwing on null fields that the base class permits).
2. **Examine Contract Invariants:** Check if the derived class alters expectations (postconditions) or rejects operations (preconditions) established by the base class.
3. **Audit Type Checking / Downcasting:** Look for `if (emp is ContractEmployee)` or `as` checks in client code—a textbook sign that the abstraction is leaking.
4. **Remedy:** Break the faulty inheritance hierarchy. Model behaviors using composition or segregated role interfaces (`IBonusEligible`, `IPermanentStaff`) rather than an all-encompassing base class.

**Real-World Example:**
In payroll processing, `Employee` has a method `CalculateAnnualBonus()`. A `ContractEmployee` inherits from `Employee`, but company policy prohibits bonuses for third-party contractors. The author of `ContractEmployee` wrote `throw new NotSupportedException("Contractors don't get bonuses")`. When the annual bonus batch job processes `List<Employee>`, it crashes halfway through when encountering a contractor.

**Code Example:**
```csharp
// LSP VIOLATION (Before):
public class Employee
{
    public string Name { get; set; } = string.Empty;
    public decimal BaseSalary { get; set; }
    public virtual decimal CalculateBonus() => BaseSalary * 0.15m;
}

public class ContractEmployee : Employee
{
    // Breaks LSP: client expecting Employee gets an unhandled crash
    public override decimal CalculateBonus() => 
        throw new NotSupportedException("Contractors are not eligible for corporate bonuses.");
}

// LSP COMPLIANT (After Refactoring):
public abstract class EmployeeBase
{
    public string Id { get; init; } = string.Empty;
    public string Name { get; init; } = string.Empty;
    public decimal HourlyOrBaseRate { get; init; }

    public abstract decimal CalculateBasePay();
}

// Explicit capability interface
public interface IBonusEligible
{
    decimal CalculateBonus();
}

public class PermanentEmployee : EmployeeBase, IBonusEligible
{
    public decimal AnnualSalary { get; init; }

    public override decimal CalculateBasePay() => AnnualSalary / 12m;
    public decimal CalculateBonus() => AnnualSalary * 0.10m;
}

public class ContractWorker : EmployeeBase
{
    public int HoursBilled { get; init; }

    public override decimal CalculateBasePay() => HourlyOrBaseRate * HoursBilled;
    // ContractWorker does NOT implement IBonusEligible, preventing runtime crashes
}

public class BonusDisbursementService
{
    public void DistributeBonuses(IEnumerable<IBonusEligible> eligibleEmployees)
    {
        foreach (var employee in eligibleEmployees)
        {
            Console.WriteLine($"Disbursed Bonus: ${employee.CalculateBonus():N2}");
        }
    }
}

public class Program
{
    public static void Main()
    {
        var staff = new List<EmployeeBase>
        {
            new PermanentEmployee { Id = "P1", Name = "Alice", AnnualSalary = 120000m },
            new ContractWorker { Id = "C1", Name = "Bob", HourlyOrBaseRate = 75m, HoursBilled = 160 }
        };

        var bonusService = new BonusDisbursementService();
        // Only bonus-eligible staff can be supplied: compile-time safety replaces runtime crashes
        bonusService.DistributeBonuses(staff.OfType<IBonusEligible>());
    }
}
```

*Expected Output:*
```text
Disbursed Bonus: $12,000.00
```

**Key Takeaway:**
Subtypes must preserve behavior and contracts; if a child class must throw `NotSupportedException` to reject base class behavior, inheritance is the wrong abstraction.

---

### Q3. A Worker interface contains Work(), Eat(), and Sleep(). An automated worker cannot implement Eat(). How would you redesign it using ISP?

**Definition/Answer:**
The Interface Segregation Principle (ISP) dictates that clients should not be forced to depend on methods they do not use. The original `IWorker` is a "fat" or "polluted" interface that bundles operational work duties with biological human requirements. 

To redesign:
1. Split the bloated interface into cohesive, single-purpose role interfaces: `IWorkable`, `IFeedable`, and `ISleepable` (or `IRestable`).
2. Have human workers implement all relevant interfaces.
3. Have automated workers (such as background workers, robotic arms, AI processing bots) implement only `IWorkable`.
4. High-level orchestrators depend strictly on `IWorkable`.

**Real-World Example:**
In a warehouse logistics and fulfillment system (e.g., Amazon robotics), work tickets are assigned to both human warehouse pickers and autonomous mobile robots (AMRs). The task scheduler must instruct workers to execute picking jobs (`Work()`), but health-and-safety break management (`Eat()`, `Sleep()`) applies strictly to human staff.

**Code Example:**
```csharp
// Role-based Segregated Interfaces
public interface IWorkable
{
    void ExecuteTask(string taskName);
}

public interface IFeedable
{
    void TakeLunchBreak();
}

public interface IRestable
{
    void TakeRestShift();
}

// Human implements work and biological needs
public class HumanOperator : IWorkable, IFeedable, IRestable
{
    public string Name { get; init; } = string.Empty;

    public void ExecuteTask(string taskName) => Console.WriteLine($"{Name} manually processing: {taskName}");
    public void TakeLunchBreak() => Console.WriteLine($"{Name} is taking a 45-minute lunch break.");
    public void TakeRestShift() => Console.WriteLine($"{Name} clocked out for daily rest.");
}

// Automated Robot implements only work
public class AutomatedRobot : IWorkable
{
    public string UnitSerial { get; init; } = string.Empty;

    public void ExecuteTask(string taskName) => Console.WriteLine($"Robot [{UnitSerial}] executing automated task: {taskName}");
}

// Work dispatcher is cleanly decoupled from human biological concerns
public class TaskDispatcher
{
    public void DispatchWork(IWorkable worker, string task)
    {
        worker.ExecuteTask(task);
    }
}

public class Program
{
    public static void Main()
    {
        var dispatcher = new TaskDispatcher();
        IWorkable human = new HumanOperator { Name = "Dave" };
        IWorkable robot = new AutomatedRobot { UnitSerial = "KUKA-XR9" };

        dispatcher.DispatchWork(human, "Audit Pallet #402");
        dispatcher.DispatchWork(robot, "Transport Pallet #402 to Bay 3");
    }
}
```

*Expected Output:*
```text
Dave manually processing: Audit Pallet #402
Robot [KUKA-XR9] executing automated task: Transport Pallet #402 to Bay 3
```

**Key Takeaway:**
Keep interfaces lean and focused on specific consumer roles; small, cohesive contracts prevent dummy stub implementations and runtime `NotImplementedException` faults.

---

### Q4. A salary service directly creates SqlSalaryRepository using new. You now need an API-based repository for another client. How would you apply DIP?

**Definition/Answer:**
The Dependency Inversion Principle (DIP) states that high-level modules (business logic) should not depend on low-level modules (data access mechanisms). Both should depend on abstractions. Furthermore, abstractions should not depend on details; details must depend on abstractions.

To apply DIP:
1. Define a domain-level abstraction: `ISalaryRepository`.
2. Move the concrete SQL data access into `SqlSalaryRepository : ISalaryRepository`.
3. Create the new client's API data access in `ApiSalaryRepository : ISalaryRepository`.
4. Refactor `SalaryService` to accept `ISalaryRepository` through **Constructor Injection**.
5. Bind the appropriate implementation in the application's Composition Root (`Program.cs`) via .NET's built-in dependency injection container.

**Real-World Example:**
A multi-tenant payroll SaaS is deployed in two environments: On-premise enterprise clients store salary data in local SQL Server databases, whereas modern cloud-based clients connect to an external Workday/SAP REST API to fetch and persist compensation records.

**Code Example:**
```csharp
// Domain model
public record SalaryRecord(string EmployeeId, decimal Amount, DateTime PayDate);

// Abstraction owned by high-level business layer
public interface ISalaryRepository
{
    Task<SalaryRecord?> GetSalaryAsync(string employeeId);
    Task SaveSalaryAsync(SalaryRecord record);
}

// Low-level Detail 1: SQL Data Access
public class SqlSalaryRepository : ISalaryRepository
{
    public async Task<SalaryRecord?> GetSalaryAsync(string employeeId)
    {
        await Task.Yield(); // Simulating EF Core / ADO.NET query
        return new SalaryRecord(employeeId, 8500m, DateTime.UtcNow);
    }

    public async Task SaveSalaryAsync(SalaryRecord record)
    {
        await Task.Yield();
        Console.WriteLine($"[SQL DB] Persisted salary for {record.EmployeeId} via EF Core.");
    }
}

// Low-level Detail 2: REST API Data Access
public class ApiSalaryRepository : ISalaryRepository
{
    private readonly HttpClient _httpClient;

    public ApiSalaryRepository(HttpClient httpClient) => _httpClient = httpClient;

    public async Task<SalaryRecord?> GetSalaryAsync(string employeeId)
    {
        await Task.Yield(); // Simulating HttpClient GET
        return new SalaryRecord(employeeId, 9200m, DateTime.UtcNow);
    }

    public async Task SaveSalaryAsync(SalaryRecord record)
    {
        await Task.Yield(); // Simulating HttpClient POST
        Console.WriteLine($"[REST API] POST /api/salaries for {record.EmployeeId} completed.");
    }
}

// High-level Business Service depends purely on abstraction
public class SalaryService
{
    private readonly ISalaryRepository _repository;

    public SalaryService(ISalaryRepository repository)
    {
        _repository = repository ?? throw new ArgumentNullException(nameof(repository));
    }

    public async Task DisburseMonthlySalaryAsync(string empId, decimal amount)
    {
        var record = new SalaryRecord(empId, amount, DateTime.UtcNow);
        await _repository.SaveSalaryAsync(record);
    }
}

public class Program
{
    public static async Task Main()
    {
        // In ASP.NET Core Program.cs:
        // builder.Services.AddScoped<ISalaryRepository, ApiSalaryRepository>();
        ISalaryRepository repo = new ApiSalaryRepository(new HttpClient());
        var service = new SalaryService(repo);

        await service.DisburseMonthlySalaryAsync("EMP-770", 9500m);
    }
}
```

*Expected Output:*
```text
[REST API] POST /api/salaries for EMP-770 completed.
```

**Key Takeaway:**
Decouple domain business logic from storage mechanics by programming to interfaces; instantiating dependencies with `new` glues your business logic to database infrastructure.

---

### Q5. Five services independently calculate employee bonuses. How would you remove duplicated business logic without creating an overly generic design?

**Definition/Answer:**
To eliminate duplicated business logic without succumbing to the "God Utility/CommonHelper" anti-pattern, apply **Domain-Driven Design (DDD)** principles:
1. **Identify the Core Domain Concept:** Recognize bonus calculation as a discrete business policy, not an arbitrary utility.
2. **Encapsulate in a Dedicated Domain Service or Policy Object:** Create a cohesive `IBonusCalculationPolicy` or `BonusCalculator` domain service with strong domain models (`PerformanceRating`, `Tenure`, `SalaryComponent`).
3. **Avoid Over-Engineering:** Do not create a dynamic rules engine parsing JSON/expressions unless requirements demand it. Keep inputs strongly typed and business rules explicit.
4. **Inject into Dependent Services:** All five services inject the same single-purpose domain service via DI.

**Real-World Example:**
In a core corporate banking platform, five distinct services calculate bonuses: `AnnualPerformanceReviewService`, `ContractRenewalService`, `PromotionReviewService`, `SeveranceSettlementService`, and `QuarterlyDividendService`. Each previously had slightly divergent copies of the company's tenure-and-rating bonus formula.

**Code Example:**
```csharp
// Value Objects / Domain Models
public enum PerformanceRating { NeedsImprovement = 1, MeetsExpectations = 2, ExceedsExpectations = 3, Outstanding = 4 }

public readonly record struct BonusCalculationContext(
    decimal BaseAnnualSalary,
    PerformanceRating Rating,
    int YearsOfService,
    bool HasCompanyDisciplinaryRecord
);

// Cohesive Domain Policy Abstraction
public interface IBonusCalculationPolicy
{
    decimal CalculateBonus(BonusCalculationContext context);
}

// Standard Corporate Implementation
public class StandardCorporateBonusPolicy : IBonusCalculationPolicy
{
    public decimal CalculateBonus(BonusCalculationContext context)
    {
        if (context.HasCompanyDisciplinaryRecord || context.Rating == PerformanceRating.NeedsImprovement)
        {
            return 0m;
        }

        decimal multiplier = context.Rating switch
        {
            PerformanceRating.MeetsExpectations => 0.05m,
            PerformanceRating.ExceedsExpectations => 0.12m,
            PerformanceRating.Outstanding => 0.20m,
            _ => 0m
        };

        // Extra 0.5% per year of service, capped at 5%
        decimal loyaltyAddon = Math.Min(context.YearsOfService * 0.005m, 0.05m);

        return context.BaseAnnualSalary * (multiplier + loyaltyAddon);
    }
}

// Example of one of the 5 consuming services
public class PromotionReviewService
{
    private readonly IBonusCalculationPolicy _bonusPolicy;

    public PromotionReviewService(IBonusCalculationPolicy bonusPolicy)
    {
        _bonusPolicy = bonusPolicy;
    }

    public decimal EvaluatePromotionBonus(decimal salary, int tenureYears, PerformanceRating rating)
    {
        var context = new BonusCalculationContext(salary, rating, tenureYears, HasCompanyDisciplinaryRecord: false);
        return _bonusPolicy.CalculateBonus(context);
    }
}

public class Program
{
    public static void Main()
    {
        var policy = new StandardCorporateBonusPolicy();
        var promoService = new PromotionReviewService(policy);

        var bonus = promoService.EvaluatePromotionBonus(
            salary: 100000m, 
            tenureYears: 4, 
            rating: PerformanceRating.Outstanding
        );

        Console.WriteLine($"Calculated Bonus: ${bonus:N2}");
    }
}
```

*Expected Output:*
```text
Calculated Bonus: $22,000.00
```

**Key Takeaway:**
Never hide duplicated business logic in generic `CommonUtils` classes; elevate it to a first-class, strongly typed Domain Service with explicit contracts.

---

### Q6. Your interface is implemented by 20 classes. Adding one method forces changes to all 20. How would you redesign the abstraction?

**Definition/Answer:**
Breaking 20 classes to support a new method indicates an evolving contract that violates the Interface Segregation Principle and the Open/Closed Principle. 

To redesign:
1. **Segregation via New Role Interface (Recommended):** Create a separate interface (e.g., `ICancellablePayment`, `IExtendedRepository`) inheriting from or living alongside the base interface. Only the classes requiring the new behavior implement it.
2. **Extension Methods:** If the new behavior can be composed using existing interface methods, implement it as an extension method without touching the interface or any implementer.
3. **Default Interface Methods (DIM - C# 8+):** If you control the interface and a sensible fallback exists, define a default implementation directly within the interface definition.

**Real-World Example:**
An e-commerce payment framework has `IPaymentGateway` implemented by 20 regional providers (Stripe, PayPal, Adyen, Razorpay, Pix, iDEAL, etc.). Adding a `CancelRecurringSubscriptionAsync()` method breaks 12 gateways that only process one-time transactions and have no concept of subscriptions.

**Code Example:**
```csharp
// Base Interface: Shared by all 20 providers
public interface IPaymentGateway
{
    Task<string> ProcessPaymentAsync(decimal amount, string currency);
}

// Approach 1: Role Interface for advanced capability (Segregation)
public interface IRecurringSubscriptionSupport
{
    Task CancelSubscriptionAsync(string subscriptionId);
}

// Approach 2: Extension Method for composed behavior
public static class PaymentGatewayExtensions
{
    // Synthesizes new functionality without modifying any of the 20 implementers
    public static async Task<string> ProcessPaymentInUsdAsync(this IPaymentGateway gateway, decimal amount)
    {
        return await gateway.ProcessPaymentAsync(amount, "USD");
    }
}

// Implementation A: Standard one-time provider
public class OneTimePixGateway : IPaymentGateway
{
    public async Task<string> ProcessPaymentAsync(decimal amount, string currency)
    {
        await Task.Yield();
        return $"[Pix] Processed {amount} {currency}";
    }
}

// Implementation B: Full-featured subscription provider
public class StripeGateway : IPaymentGateway, IRecurringSubscriptionSupport
{
    public async Task<string> ProcessPaymentAsync(decimal amount, string currency)
    {
        await Task.Yield();
        return $"[Stripe] Processed {amount} {currency}";
    }

    public async Task CancelSubscriptionAsync(string subscriptionId)
    {
        await Task.Yield();
        Console.WriteLine($"[Stripe] Subscription {subscriptionId} cancelled.");
    }
}

public class Program
{
    public static async Task Main()
    {
        IPaymentGateway gateway = new StripeGateway();

        // 1. Calling extension method
        var result = await gateway.ProcessPaymentInUsdAsync(250m);
        Console.WriteLine(result);

        // 2. Feature detection via role interface pattern matching
        if (gateway is IRecurringSubscriptionSupport subscriptionGateway)
        {
            await subscriptionGateway.CancelSubscriptionAsync("sub_99218");
        }
    }
}
```

*Expected Output:*
```text
[Stripe] Processed 250 USD
[Stripe] Subscription sub_99218 cancelled.
```

**Key Takeaway:**
Don't pollute existing interfaces for a subset of implementers; use role interface segregation, extension methods, or C# default interface methods to preserve backwards compatibility.

---

### Q7. A developer uses `new` to hide a virtual method and expects runtime polymorphism. The wrong implementation executes. Explain why and fix it.

**Definition/Answer:**
The `new` modifier in C# performs **method hiding**, not method overriding. It instructs the compiler to create a completely new, unrelated method in the derived class that shares the same signature, breaking the virtual dispatch table (vtable) chain.

- **Why the wrong method runs:** Method resolution for hidden methods is bound at **compile time** based on the declared type of the reference variable. If the instance is accessed through a base class reference (`Base b = new Derived()`), the runtime invokes `Base.Method()`, completely ignoring the derived method.
- **Fix:** Mark the base method `virtual` and the derived method `override`. This ensures dynamic runtime dispatch via the object's vtable.

**Real-World Example:**
In a financial tax compliance engine, a base `TaxCalculator` has a virtual method `CalculateTax()`. A developer wrote `UkTaxCalculator` using `public new decimal CalculateTax()`. During the quarterly payroll batch run, instances are iterated over a `List<TaxCalculator>`. Every UK employee was charged standard baseline tax instead of UK HMRC rates, causing severe regulatory compliance fines.

**Code Example:**
```csharp
public class TaxCalculator
{
    public virtual decimal CalculateTax(decimal income)
    {
        Console.WriteLine("Executing Base Tax Calculation (Flat 20%)");
        return income * 0.20m;
    }
}

// BUGGY: Method hiding breaks runtime polymorphism
public class BuggyUkTaxCalculator : TaxCalculator
{
    public new decimal CalculateTax(decimal income)
    {
        Console.WriteLine("Executing UK Tiered Tax Calculation");
        return income * 0.40m;
    }
}

// FIXED: True Polymorphism using override
public class FixedUkTaxCalculator : TaxCalculator
{
    public override decimal CalculateTax(decimal income)
    {
        Console.WriteLine("Executing Fixed UK Tiered Tax Calculation (40%)");
        return income * 0.40m;
    }
}

public class Program
{
    public static void Main()
    {
        Console.WriteLine("--- Demonstrating Bug with 'new' ---");
        TaxCalculator buggyRef = new BuggyUkTaxCalculator();
        // Compile-time type is TaxCalculator -> executes Base method!
        buggyRef.CalculateTax(10000m);

        Console.WriteLine("\n--- Demonstrating Fix with 'override' ---");
        TaxCalculator fixedRef = new FixedUkTaxCalculator();
        // Runtime dispatch checks vtable -> executes Derived method!
        fixedRef.CalculateTax(10000m);
    }
}
```

*Expected Output:*
```text
--- Demonstrating Bug with 'new' ---
Executing Base Tax Calculation (Flat 20%)

--- Demonstrating Fix with 'override' ---
Executing Fixed UK Tiered Tax Calculation (40%)
```

**Key Takeaway:**
`override` hooks into runtime polymorphic dispatch (vtable); `new` creates a compile-time shadowed method that will be bypassed when accessed via a base reference.

---

### Q8. An existing class is sealed and comes from a third-party library. You need to add behaviour without modifying it. What options would you consider?

**Definition/Answer:**
When a third-party class is marked `sealed`, inheritance is explicitly prohibited by the compiler. To add behavior, we evaluate three primary architectural patterns:
1. **Adapter / Wrapper Pattern (Preferred):** Create our own domain interface and wrap the sealed class via composition. This allows adding pre/post-processing, error translation, and makes the component unit-testable and mockable.
2. **Decorator Pattern:** If the third-party sealed class already implements an interface, wrap the instance in another class implementing the same interface to add cross-cutting behavior (e.g., caching, telemetry, retries).
3. **Extension Methods:** If the required behavior only needs public members and requires no additional state or mocking, extension methods provide clean syntax.

**Real-World Example:**
An enterprise banking application consumes a certified vendor library containing `public sealed class FastWireTransferClient`. We need to add Polly-based automatic retries, execution metrics, and circuit-breaking before sending wire transfers, and we must mock the wire transfer service in unit tests.

**Code Example:**
```csharp
// Third-party certified SDK (cannot be inherited, cannot be modified)
namespace ThirdPartyVendor
{
    public sealed class FastWireTransferClient
    {
        public bool ExecuteTransfer(string iban, decimal amount)
        {
            Console.WriteLine($"[ThirdParty SDK] Wire transfer of ${amount} to {iban} executed.");
            return true;
        }
    }
}

// Domain abstraction for testability & dependency inversion
public interface IWireTransferService
{
    Task<bool> TransferWithRetryAndAuditAsync(string iban, decimal amount);
}

// Solution 1: Adapter Pattern via Composition
public class WireTransferAdapter : IWireTransferService
{
    private readonly ThirdPartyVendor.FastWireTransferClient _sdkClient;

    public WireTransferAdapter(ThirdPartyVendor.FastWireTransferClient sdkClient)
    {
        _sdkClient = sdkClient;
    }

    public async Task<bool> TransferWithRetryAndAuditAsync(string iban, decimal amount)
    {
        Console.WriteLine($"[Audit] Initiating wire transfer of ${amount} to {iban}");
        
        // Add custom resilience/retry behaviour around the sealed class
        int retryCount = 0;
        while (retryCount < 3)
        {
            try
            {
                await Task.Yield();
                bool success = _sdkClient.ExecuteTransfer(iban, amount);
                Console.WriteLine("[Audit] Wire transfer completed successfully.");
                return success;
            }
            catch (Exception ex)
            {
                retryCount++;
                Console.WriteLine($"[Warning] Retry #{retryCount} due to: {ex.Message}");
            }
        }
        return false;
    }
}

// Solution 2: Extension Method for lightweight, stateless syntactic sugar
public static class SealedClientExtensions
{
    public static void LogTransferSummary(this ThirdPartyVendor.FastWireTransferClient client, string iban, decimal amount)
    {
        Console.WriteLine($"[Extension] Summary: Target {iban}, Amount: ${amount:N2}");
    }
}

public class Program
{
    public static async Task Main()
    {
        var sdkClient = new ThirdPartyVendor.FastWireTransferClient();
        
        // Extension method invocation
        sdkClient.LogTransferSummary("US99CHAS12345678", 50000m);

        // Adapter pattern invocation
        IWireTransferService service = new WireTransferAdapter(sdkClient);
        await service.TransferWithRetryAndAuditAsync("US99CHAS12345678", 50000m);
    }
}
```

*Expected Output:*
```text
[Extension] Summary: Target US99CHAS12345678, Amount: $50,000.00
[Audit] Initiating wire transfer of $50000 to US99CHAS12345678
[ThirdParty SDK] Wire transfer of $50000 to US99CHAS12345678 executed.
[Audit] Wire transfer completed successfully.
```

**Key Takeaway:**
Favor composition over inheritance; wrapping a sealed class inside an Adapter interface gives you complete architectural control, testability, and resilience.

---

### Q9. A class has 15 constructor parameters and depends on many unrelated services. Which design problems might exist, and how would you refactor it?

**Definition/Answer:**
A constructor with 15 parameters is a major code smell known as **Constructor Over-Injection**. It manifests the following design pathologies:
- **Violation of Single Responsibility Principle (SRP):** The class has become a "God Class" orchestrating disparate domains (billing, email, PDF generation, security, database persistence).
- **High Coupling & Low Cohesion:** The class knows too much about the overall system and cannot be tested without extensive, brittle mocking setups.
- **Hidden Workflow Logic:** It often indicates procedural scripts disguised as object-oriented classes.

**Refactoring Strategy:**
1. **Segregate by Domain Boundaries:** Group the 15 dependencies into 2–3 cohesive sub-services or Facades.
2. **Apply CQRS / Vertical Slice Architecture:** Replace bloated services with isolated command/query handlers (e.g., using MediatR). A command handler only injects the 2–3 dependencies required for its single action.
3. **Parameter Objects / Contexts:** If dependencies represent shared contextual state (e.g., user context, tenant context), pass an ambient context object instead of multiple discrete services.

**Real-World Example:**
An `OrderFulfillmentService` in an e-commerce platform injected `IOrderRepo`, `ICustomerRepo`, `IInventoryService`, `ITaxService`, `IDiscountService`, `IPaymentGateway`, `IShipmentTracker`, `IEmailService`, `ISmsService`, `IPdfInvoiceGenerator`, `IAuditLogger`, `IFraudDetector`, `ILoyaltyPointService`, `IEventBus`, and `IMetricsCollector`. Testing `CompleteOrder()` required 100+ lines of mock setup.

**Code Example:**
```csharp
// BEFORE: God Object with Constructor Over-Injection (Code Smell)
// public class OrderService(IRepo1, IRepo2, ITax, IDiscount, IPayment, IShipping, 
//                           IEmail, ISms, IPdf, IAudit, IFraud, ILoyalty, IBus, IMetric, IConfig) { ... }

// AFTER REFACTORING: Cohesive Sub-Components
public interface IOrderValidationSubsystem
{
    Task ValidateOrderAsync(Order order);
}

public interface IPaymentProcessingSubsystem
{
    Task ProcessPaymentAsync(Order order);
}

public interface IOrderDispatchSubsystem
{
    Task DispatchAndNotifyAsync(Order order);
}

public record Order(string Id, string CustomerEmail, decimal TotalAmount);

// Clean Orchestrator: High cohesion, low coupling (3 dependencies instead of 15)
public class OrderFulfillmentOrchestrator
{
    private readonly IOrderValidationSubsystem _validator;
    private readonly IPaymentProcessingSubsystem _payment;
    private readonly IOrderDispatchSubsystem _dispatch;

    public OrderFulfillmentOrchestrator(
        IOrderValidationSubsystem validator,
        IPaymentProcessingSubsystem payment,
        IOrderDispatchSubsystem dispatch)
    {
        _validator = validator;
        _payment = payment;
        _dispatch = dispatch;
    }

    public async Task FulfillAsync(Order order)
    {
        await _validator.ValidateOrderAsync(order);
        await _payment.ProcessPaymentAsync(order);
        await _dispatch.DispatchAndNotifyAsync(order);
        Console.WriteLine($"Order {order.Id} successfully fulfilled.");
    }
}

// Alternative (CQRS): An isolated MediatR Command Handler
public record FulfillOrderCommand(Order Order);

public class FulfillOrderCommandHandler
{
    // A single command handler only needs the direct services required for that specific task
    private readonly IPaymentProcessingSubsystem _payment;

    public FulfillOrderCommandHandler(IPaymentProcessingSubsystem payment) => _payment = payment;

    public async Task Handle(FulfillOrderCommand command)
    {
        await _payment.ProcessPaymentAsync(command.Order);
    }
}
```

*Expected Output:*
```text
Order ORD-8921 successfully fulfilled.
```

**Key Takeaway:**
Constructor over-injection is a symptom of SRP violation; decompose God classes into cohesive subsystems, Facades, or isolated CQRS command handlers.

---

### Q10. Your EmployeeService validates employees, calculates salaries, sends emails, generates PDFs, and saves records. Which SOLID principle is at risk, and how would you split responsibilities?

**Definition/Answer:**
The **Single Responsibility Principle (SRP)** is severely violated. SRP states that a class should have *one, and only one, reason to change*. 

In this scenario, `EmployeeService` has **five reasons to change**:
1. Business validation rules change (e.g., required identity fields).
2. Salary and tax calculation logic changes.
3. PDF layout and corporate branding change.
4. Email communication providers or template engines change.
5. Database schema or persistence ORM changes.

**How to Split:**
Decompose into discrete, single-purpose classes orchestrated by a workflow coordinator or mediator:
- `IEmployeeValidator`: Pure domain validation (e.g., using FluentValidation).
- `ISalaryCalculator`: Pure domain business logic.
- `IPayslipPdfGenerator`: Document rendering.
- `IEmployeeNotificationService`: Communication dispatch.
- `IEmployeeRepository`: Persistence.
- `EmployeeOnboardingWorkflow`: Coordinates the pipeline.

**Real-World Example:**
During a corporate rebrand, changing the company logo in the payslip PDF caused a regression bug in the SQL persistence transaction because both concerns shared the same monolithic `EmployeeService` class and unit tests.

**Code Example:**
```csharp
public record EmployeeDto(string Id, string Name, string Email, decimal BaseRate);

// 1. Validation Responsibility
public interface IEmployeeValidator
{
    void Validate(EmployeeDto dto);
}

// 2. Salary Calculation Responsibility
public interface ISalaryCalculator
{
    decimal CalculateNetSalary(decimal baseRate);
}

// 3. Document Generation Responsibility
public interface IPayslipDocumentService
{
    byte[] GeneratePayslipPdf(EmployeeDto employee, decimal netSalary);
}

// 4. Notification Responsibility
public interface INotificationService
{
    Task SendOnboardingEmailAsync(string email, byte[] attachment);
}

// 5. Data Persistence Responsibility
public interface IEmployeeRepository
{
    Task SaveAsync(EmployeeDto employee);
}

// Clean Workflow Coordinator
public class EmployeeOnboardingCoordinator
{
    private readonly IEmployeeValidator _validator;
    private readonly ISalaryCalculator _calculator;
    private readonly IPayslipDocumentService _pdfService;
    private readonly INotificationService _notifier;
    private readonly IEmployeeRepository _repository;

    public EmployeeOnboardingCoordinator(
        IEmployeeValidator validator,
        ISalaryCalculator calculator,
        IPayslipDocumentService pdfService,
        INotificationService notifier,
        IEmployeeRepository repository)
    {
        _validator = validator;
        _calculator = calculator;
        _pdfService = pdfService;
        _notifier = notifier;
        _repository = repository;
    }

    public async Task OnboardEmployeeAsync(EmployeeDto dto)
    {
        // 1. Validate
        _validator.Validate(dto);

        // 2. Calculate
        var netSalary = _calculator.CalculateNetSalary(dto.BaseRate);

        // 3. Persist
        await _repository.SaveAsync(dto);

        // 4. Generate Document
        var pdf = _pdfService.GeneratePayslipPdf(dto, netSalary);

        // 5. Notify
        await _notifier.SendOnboardingEmailAsync(dto.Email, pdf);

        Console.WriteLine($"[Success] Employee {dto.Name} onboarded cleanly adhering to SRP.");
    }
}
```

*Expected Output:*
```text
[Success] Employee Marcus Vance onboarded cleanly adhering to SRP.
```

**Key Takeaway:**
A class should represent a single conceptual responsibility; splitting formatting, communication, calculation, and storage isolates regressions to their respective files.

---

### Q11. A payment-processing system has UPI, card, and bank-transfer implementations. How would you make it easy to add a new payment type without repeatedly modifying existing logic?

**Definition/Answer:**
Combine the **Strategy Pattern** with **Factory / Registry Discovery** (or .NET 8+ Keyed Dependency Injection). 

By abstracting payment operations behind an `IPaymentProcessor` interface that declares its supported payment method type (or using keyed DI), the checkout service dynamically resolves the matching processor at runtime. Adding a new payment type (e.g., Apple Pay, Crypto, Klarna BNPL) requires only creating a new class and registering it in DI—zero edits to the checkout orchestrator or existing payment classes (OCP).

**Real-World Example:**
An international e-commerce site processes payments via Card, UPI, and Bank Transfer. To expand to Latin America, the team must support **Pix** and **Boleto**. With a registry/keyed architecture, the team deploys a new `PixPaymentProcessor` without touching existing Card or UPI checkout flows.

**Code Example:**
```csharp
public enum PaymentType { CreditCard, Upi, BankTransfer, Pix }

public record PaymentRequest(string TransactionId, decimal Amount, string CustomerInfo);
public record PaymentResponse(bool Success, string TransactionId, string Message);

// 1. Common Strategy Interface
public interface IPaymentProcessor
{
    PaymentType SupportedType { get; }
    Task<PaymentResponse> ProcessAsync(PaymentRequest request);
}

// 2. Concrete Implementations
public class CreditCardProcessor : IPaymentProcessor
{
    public PaymentType SupportedType => PaymentType.CreditCard;
    public async Task<PaymentResponse> ProcessAsync(PaymentRequest request)
    {
        await Task.Yield();
        return new PaymentResponse(true, request.TransactionId, $"Card charged ${request.Amount}");
    }
}

public class UpiProcessor : IPaymentProcessor
{
    public PaymentType SupportedType => PaymentType.Upi;
    public async Task<PaymentResponse> ProcessAsync(PaymentRequest request)
    {
        await Task.Yield();
        return new PaymentResponse(true, request.TransactionId, $"UPI VPA debited ${request.Amount}");
    }
}

// 3. Newly added payment type without changing existing processors
public class PixProcessor : IPaymentProcessor
{
    public PaymentType SupportedType => PaymentType.Pix;
    public async Task<PaymentResponse> ProcessAsync(PaymentRequest request)
    {
        await Task.Yield();
        return new PaymentResponse(true, request.TransactionId, $"Pix QR code verified for ${request.Amount}");
    }
}

// 4. Extensible Checkout Service
public class CheckoutService
{
    private readonly Dictionary<PaymentType, IPaymentProcessor> _processors;

    public CheckoutService(IEnumerable<IPaymentProcessor> processors)
    {
        _processors = processors.ToDictionary(p => p.SupportedType);
    }

    public async Task<PaymentResponse> CompleteCheckoutAsync(PaymentType type, PaymentRequest request)
    {
        if (!_processors.TryGetValue(type, out var processor))
        {
            throw new NotSupportedException($"Payment type '{type}' is not supported.");
        }

        return await processor.ProcessAsync(request);
    }
}

public class Program
{
    public static async Task Main()
    {
        var processors = new IPaymentProcessor[]
        {
            new CreditCardProcessor(),
            new UpiProcessor(),
            new PixProcessor()
        };

        var checkout = new CheckoutService(processors);
        var response = await checkout.CompleteCheckoutAsync(
            PaymentType.Pix, 
            new PaymentRequest("TX-501", 120.50m, "user@bank")
        );

        Console.WriteLine($"Status: {response.Success} | Details: {response.Message}");
    }
}
```

*Expected Output:*
```text
Status: True | Details: Pix QR code verified for $120.50
```

**Key Takeaway:**
Injecting `IEnumerable<TStrategy>` and indexing by type or key removes hardcoded switch statements and makes your payment pipeline completely extensible.

---

### Q12. A notification interface has email, SMS, and push implementations, but some providers do not support attachments. How would you model the capabilities?

**Definition/Answer:**
Do not force non-supporting providers to implement attachment methods with `throw new NotSupportedException()` (violating ISP and LSP). 

Instead, model this using **Capability (Role) Interfaces** or **Feature Composition**:
1. Base contract (`INotificationSender`): Contains core messaging capabilities (`SendAsync(recipient, message)`).
2. Specialized contract (`IAttachmentNotificationSender : INotificationSender`): Adds `SendWithAttachmentAsync(...)`.
3. Email implements `IAttachmentNotificationSender`, while SMS and Push implement only `INotificationSender`.
4. High-level services query capabilities using C# pattern matching or fall back gracefully (e.g., uploading the attachment to blob storage and embedding a secure download link into the SMS).

**Real-World Example:**
A digital banking alert engine sends transaction receipts. An Email alert attaches the official signed PDF receipt. An SMS alert cannot support binary attachments; instead of crashing, the system detects lack of native attachment capability and converts the attachment into an S3 presigned URL link appended to the SMS body.

**Code Example:**
```csharp
public record Attachment(string FileName, byte[] Content, string ContentType);

// Base Capability: Every provider supports this
public interface INotificationSender
{
    string ChannelName { get; }
    Task SendAsync(string recipient, string message);
}

// Specialized Capability: Only attachment-capable providers implement this
public interface IAttachmentNotificationSender : INotificationSender
{
    Task SendWithAttachmentAsync(string recipient, string message, IEnumerable<Attachment> attachments);
}

// Email provider implements both
public class EmailNotificationSender : IAttachmentNotificationSender
{
    public string ChannelName => "Email";

    public async Task SendAsync(string recipient, string message)
    {
        await Task.Yield();
        Console.WriteLine($"[Email] Sent to {recipient}: {message}");
    }

    public async Task SendWithAttachmentAsync(string recipient, string message, IEnumerable<Attachment> attachments)
    {
        await Task.Yield();
        var files = string.Join(", ", attachments.Select(a => a.FileName));
        Console.WriteLine($"[Email] Sent to {recipient}: {message} with attachments: [{files}]");
    }
}

// SMS provider implements only base
public class SmsNotificationSender : INotificationSender
{
    public string ChannelName => "SMS";

    public async Task SendAsync(string recipient, string message)
    {
        await Task.Yield();
        Console.WriteLine($"[SMS] Sent to {recipient}: {message}");
    }
}

// Dispatcher using capability detection & graceful degradation
public class NotificationDispatcher
{
    public async Task DispatchAlertAsync(
        INotificationSender sender, 
        string recipient, 
        string message, 
        List<Attachment>? attachments = null)
    {
        if (attachments is { Count: > 0 })
        {
            if (sender is IAttachmentNotificationSender attachmentCapableSender)
            {
                // Native attachment support
                await attachmentCapableSender.SendWithAttachmentAsync(recipient, message, attachments);
                return;
            }

            // Graceful degradation: upload to cloud and append link
            string mockCloudLink = "https://cdn.bank.com/receipts/doc_441.pdf";
            string fallbackMessage = $"{message} View your receipt: {mockCloudLink}";
            await sender.SendAsync(recipient, fallbackMessage);
            return;
        }

        await sender.SendAsync(recipient, message);
    }
}

public class Program
{
    public static async Task Main()
    {
        var dispatcher = new NotificationDispatcher();
        var attachments = new List<Attachment> { new("Receipt.pdf", new byte[10], "application/pdf") };

        INotificationSender email = new EmailNotificationSender();
        INotificationSender sms = new SmsNotificationSender();

        await dispatcher.DispatchAlertAsync(email, "alice@company.com", "Salary credited.", attachments);
        await dispatcher.DispatchAlertAsync(sms, "+1-555-0199", "Salary credited.", attachments);
    }
}
```

*Expected Output:*
```text
[Email] Sent to alice@company.com: Salary credited. with attachments: [Receipt.pdf]
[SMS] Sent to +1-555-0199: Salary credited. View your receipt: https://cdn.bank.com/receipts/doc_441.pdf
```

**Key Takeaway:**
Segregate capabilities into distinct interfaces; never force implementations to throw `NotSupportedException` when a capability check or fallback strategy provides clean degradation.

---

### Q13. A base class constructor calls a virtual method that a child class overrides. What can go wrong during object construction?

**Definition/Answer:**
In C#, when a derived class is instantiated, constructors execute in order from **base class down to derived class**. However, virtual method calls are resolved dynamically via the runtime vtable from the very start.

If a base class constructor calls a virtual method that the derived class overrides:
- The derived class's overridden method executes **before** the derived class's constructor body has run.
- Any fields, properties, or injected dependencies initialized inside the derived class constructor will still be in their uninitialized, default state (`null`, `0`, or `false`).
- Accessing these derived members causes sudden `NullReferenceException`s or corrupts object state.

**Remedy:**
Never invoke virtual or abstract methods from constructors. Use **Static Factory Methods**, explicit `Initialize()` methods, or the **Builder Pattern** for post-construction initialization.

**Real-World Example:**
A `BaseRepository<T>` calls virtual `InitializeCache()` in its constructor. A derived `CustomerRepository` overrides `InitializeCache()` to connect to Redis using `_redisClient`. Because `_redisClient` was injected and assigned in the derived constructor, it is still `null` when the base constructor triggers `InitializeCache()`, crashing the entire application during startup.

**Code Example:**
```csharp
// FLAWED DESIGN: Base constructor calls virtual method
public class BaseRepository
{
    public BaseRepository()
    {
        Console.WriteLine("1. Base constructor starts.");
        // DANGEROUS: Invokes derived virtual method before derived constructor runs!
        InitializeCache(); 
        Console.WriteLine("3. Base constructor finishes.");
    }

    public virtual void InitializeCache()
    {
        Console.WriteLine("Base cache initialization.");
    }
}

public class DerivedRepository : BaseRepository
{
    private readonly string _cacheKeyPrefix;

    public DerivedRepository(string prefix)
    {
        _cacheKeyPrefix = prefix;
        Console.WriteLine("4. Derived constructor completes.");
    }

    public override void InitializeCache()
    {
        // BUG: _cacheKeyPrefix is NULL here because Derived constructor hasn't executed yet!
        Console.WriteLine($"2. Derived InitializeCache: Prefix length is '{_cacheKeyPrefix?.Length ?? -1}' (Field is null!)");
    }
}

// SAFE ALTERNATIVE: Factory Method Pattern
public class SafeRepository
{
    private readonly string _cacheKeyPrefix;

    private SafeRepository(string prefix)
    {
        _cacheKeyPrefix = prefix;
    }

    public static async Task<SafeRepository> CreateAsync(string prefix)
    {
        var repo = new SafeRepository(prefix);
        await repo.InitializeInternalAsync();
        return repo;
    }

    private Task InitializeInternalAsync()
    {
        Console.WriteLine($"Safe Init: Prefix '{_cacheKeyPrefix}' is guaranteed initialized.");
        return Task.CompletedTask;
    }
}

public class Program
{
    public static async Task Main()
    {
        Console.WriteLine("--- Flawed Constructor Virtual Call ---");
        var flawed = new DerivedRepository("USER_DATA_");

        Console.WriteLine("\n--- Safe Async Factory Method ---");
        var safe = await SafeRepository.CreateAsync("CUSTOMER_");
    }
}
```

*Expected Output:*
```text
--- Flawed Constructor Virtual Call ---
1. Base constructor starts.
2. Derived InitializeCache: Prefix length is '-1' (Field is null!)
3. Base constructor finishes.
4. Derived constructor completes.

--- Safe Async Factory Method ---
Safe Init: Prefix 'CUSTOMER_' is guaranteed initialized.
```

**Key Takeaway:**
Virtual method calls inside constructors run against uninitialized derived state; use static factory methods to guarantee objects are fully constructed before invoking polymorphic logic.

---

### Q14. Two interfaces contain a method with the same signature, but the implementations must behave differently. How would explicit interface implementation help?

**Definition/Answer:**
When a class implements two interfaces that declare identical method signatures (`name`, `parameter types`, and `return type`), an implicit implementation would bind a single shared method body to both interfaces. 

**Explicit Interface Implementation (EII)** resolves this ambiguity by qualifying the method name with the interface name (e.g., `void IInterfaceA.Method()`).
- EII creates two distinct method bodies within the same class.
- Explicitly implemented methods are **private** to the concrete class and cannot be called directly from a concrete instance variable.
- They can only be invoked by casting the instance to the respective interface reference.

**Real-World Example:**
An enterprise audit adapter for a hospital records system implements `IInternalAuditStream` and `IExternalRegulatoryStream`. Both declare `void Export(string destination)`. The internal audit writes unmasked employee debug telemetry, while the regulatory export masks all patient PII and encrypts the output with SHA-256. Sharing one method would cause data breaches or compliance failure.

**Code Example:**
```csharp
public interface IInternalAuditStream
{
    void Export(string destination);
}

public interface IExternalRegulatoryStream
{
    void Export(string destination);
}

public class ComplianceDataExporter : IInternalAuditStream, IExternalRegulatoryStream
{
    // Explicit Implementation for Internal Audit
    void IInternalAuditStream.Export(string destination)
    {
        Console.WriteLine($"[Internal Audit] Exported full raw logs to: {destination}");
    }

    // Explicit Implementation for External Regulatory Stream
    void IExternalRegulatoryStream.Export(string destination)
    {
        Console.WriteLine($"[Regulatory Compliance] Exported PII-masked, encrypted logs to: {destination}");
    }
}

public class Program
{
    public static void Main()
    {
        var exporter = new ComplianceDataExporter();

        // exporter.Export("path"); // Compile Error: Export is not directly visible on concrete type!

        // Invocation via specific interface reference
        IInternalAuditStream internalStream = exporter;
        internalStream.Export("/var/log/audit_internal.log");

        IExternalRegulatoryStream regulatoryStream = exporter;
        regulatoryStream.Export("/secure/compliance_2026.enc");
    }
}
```

*Expected Output:*
```text
[Internal Audit] Exported full raw logs to: /var/log/audit_internal.log
[Regulatory Compliance] Exported PII-masked, encrypted logs to: /secure/compliance_2026.enc
```

**Key Takeaway:**
Explicit interface implementation isolates colliding method signatures, guaranteeing that different interface contracts maintain independent, safe business logic.

---

### Q15. Your team uses an abstract base class for every shared behaviour. New requirements make unrelated classes inherit from it. When would interfaces or composition be better?

**Definition/Answer:**
Inheritance establishes a rigid **"is-a"** relationship. When an abstract base class is used merely as a mechanism for code reuse, it leads to the **Fragile Base Class problem** and breaks domain modeling. Because C# supports only single class inheritance, using a base class consumes the class's only inheritance slot.

**When to prefer Interfaces or Composition:**
1. **Composition ("has-a"):** Prefer when sharing behavioral capabilities (such as auditing, caching, retry logic, or change tracking). Inject the behavior as a dependency rather than inheriting it.
2. **Interfaces ("can-do"):** Prefer when unrelated domain models share a capability (e.g., `IAuditable`, `IExportable`, `ITenantScoped`) but have no genuine taxonomy relationship.
3. **Cross-Hierarchy Boundaries:** When classes across different conceptual tiers (e.g., a `Customer` domain entity and a `CloudBlobDescriptor`) both need audit logging, composition keeps them decoupled.

**Real-World Example:**
A team created an abstract base class `AuditableDbEntity` containing DB connection state, validation hooks, and auditing. When a new requirement demanded that a temporary in-memory queue message (`OrderDispatchedEvent`) support auditing, inheriting from `AuditableDbEntity` dragged along database context state and change tracking metadata that made no sense for a lightweight in-memory event.

**Code Example:**
```csharp
// FLAWED APPROACH: Unrelated classes forced to inherit an all-knowing base class
// public class InflightMessage : AuditableDbEntity { ... } // Carries DB baggage!

// COMPOSITIONAL REFACTORING:
public interface IAuditable
{
    string Identifier { get; }
    DateTime CreatedAtUtc { get; }
}

public interface IAuditLogger
{
    void LogAuditEntry(IAuditable auditable, string action);
}

// Dedicated reusable component
public class AuditLogger : IAuditLogger
{
    public void LogAuditEntry(IAuditable auditable, string action)
    {
        Console.WriteLine($"[AUDIT] Action: '{action}' on Entity: '{auditable.Identifier}' at {auditable.CreatedAtUtc:s}");
    }
}

// Domain Entity: Uses composition
public class Invoice : IAuditable
{
    public string Identifier => $"INV-{InvoiceNumber}";
    public DateTime CreatedAtUtc { get; init; } = DateTime.UtcNow;
    public int InvoiceNumber { get; init; }
}

// Completely unrelated In-Memory Message: Also uses composition without inheriting DB baggage
public class QueueMessage : IAuditable
{
    public string Identifier => $"MSG-{QueueId}";
    public DateTime CreatedAtUtc { get; init; } = DateTime.UtcNow;
    public Guid QueueId { get; init; } = Guid.NewGuid();
}

public class Program
{
    public static void Main()
    {
        IAuditLogger auditor = new AuditLogger();

        var invoice = new Invoice { InvoiceNumber = 8820 };
        var message = new QueueMessage();

        auditor.LogAuditEntry(invoice, "InvoiceIssued");
        auditor.LogAuditEntry(message, "MessageEnqueued");
    }
}
```

*Expected Output:*
```text
[AUDIT] Action: 'InvoiceIssued' on Entity: 'INV-8820' at 2026-10-27T06:23:04
[AUDIT] Action: 'MessageEnqueued' on Entity: 'MSG-64c66c5a-71a9-4917-b64a-3a3733e34c09' at 2026-10-27T06:23:04
```

**Key Takeaway:**
Favor composition over inheritance: inherit to specialize identity and contract polymorphism; compose to reuse behavior across disparate domain models.

---

### Q16. A singleton service stores mutable employee-specific state. Multiple requests produce incorrect results. Explain the design issue and a safer alternative.

**Definition/Answer:**
A `Singleton` service in ASP.NET Core has a single instance shared across the entire application process lifetime. When a singleton stores mutable, request-specific state in instance fields (e.g., `private Employee _currentEmployee;`):
- Multiple concurrent HTTP threads execute methods on the same object simultaneously.
- A **Race Condition** occurs where Request B overwrites `_currentEmployee` while Request A is midway through processing.
- Cross-tenant data leakage occurs, leading to severe security breaches, incorrect financial calculations, and non-deterministic bugs.

**Safer Alternatives:**
1. **Change DI Scope to Scoped (`AddScoped`):** A scoped service is instantiated once per HTTP request context, guaranteeing thread isolation per request.
2. **Make the Singleton Stateless:** Pure methods take all required context as input parameters and return new immutable result objects.
3. **Immutable Records & Method Parameters:** Pass state explicitly through method signatures rather than caching it in class fields.

**Real-World Example:**
In a medical claims processing API, `ClaimCalculationService` was registered as a singleton with a private field `private PatientClaim _activeClaim`. During load testing with 50 concurrent requests, Patient A's open heart surgery claim details were attached to Patient B's routine dental checkup, generating erroneous multi-thousand-dollar invoices.

**Code Example:**
```csharp
// FLAWED DESIGN: Stateful Singleton (Thread-Unsafe / Race Condition Landmine)
public class DangerousSingletonCalculator
{
    // Race condition: Shared mutable state across all HTTP requests
    private decimal _accumulatedDeductions;

    public void AddDeduction(decimal amount) => _accumulatedDeductions += amount;
    public decimal GetTotal() => _accumulatedDeductions;
}

// SAFE ARCHITECTURAL REFACTORING: Stateless Pure Service
public record CalculationContext(decimal BaseSalary, IReadOnlyList<decimal> Deductions);
public record CalculationResult(decimal NetSalary, decimal TotalDeductions);

public interface ISalaryCalculationEngine
{
    CalculationResult Calculate(CalculationContext context);
}

// Thread-safe Singleton: Contains ZERO mutable instance fields
public class StatelessSalaryCalculationEngine : ISalaryCalculationEngine
{
    public CalculationResult Calculate(CalculationContext context)
    {
        // All state is local to the stack frame of the executing thread
        decimal totalDeductions = context.Deductions.Sum();
        decimal netSalary = context.BaseSalary - totalDeductions;

        return new CalculationResult(netSalary, totalDeductions);
    }
}

public class Program
{
    public static void Main()
    {
        ISalaryCalculationEngine engine = new StatelessSalaryCalculationEngine();

        // Thread 1 Request Context
        var user1Context = new CalculationContext(5000m, new[] { 200m, 300m });
        // Thread 2 Request Context
        var user2Context = new CalculationContext(8000m, new[] { 500m, 100m });

        var res1 = engine.Calculate(user1Context);
        var res2 = engine.Calculate(user2Context);

        Console.WriteLine($"User 1 Net: ${res1.NetSalary} (Deductions: ${res1.TotalDeductions})");
        Console.WriteLine($"User 2 Net: ${res2.NetSalary} (Deductions: ${res2.TotalDeductions})");
    }
}
```

*Expected Output:*
```text
User 1 Net: $4500 (Deductions: $500)
User 2 Net: $7400 (Deductions: $600)
```

**Key Takeaway:**
Singleton services must be strictly stateless and thread-safe; store request-specific data in local method variables or use scoped services.

---

### Q17. A business rule changes frequently, but the implementation requires editing a large switch statement in multiple places. How would you redesign it?

**Definition/Answer:**
A recurring switch statement spread across multiple files is the **Shotgun Surgery** code smell. Adding or updating a business rule forces you to make subtle, error-prone edits across multiple classes.

To redesign:
1. Replace scattered switch statements with the **Specification Pattern** or **Rule Engine Pattern**.
2. Encapsulate each rule into its own class implementing a cohesive contract: `IBusinessRule<TContext>` containing `bool IsApplicable(TContext)` and `RuleResult Evaluate(TContext)`.
3. Register all rules in the DI container.
4. The calculation engine aggregates and evaluates rules dynamically without knowing the concrete rule types.

**Real-World Example:**
An auto insurance pricing engine determines underwriting eligibility, premium multipliers, and deductible discounts based on driver age, vehicle type, and location. Previously, adding "Electric Vehicle Discount" required modifying `switch (vehicleType)` in `PremiumCalculator.cs`, `DeductibleCalculator.cs`, and `RiskAssessmentService.cs`.

**Code Example:**
```csharp
public record InsuranceApplication(int DriverAge, bool IsElectricVehicle, int PriorAccidents, decimal BaseCost);

public record DiscountResult(string RuleName, decimal DiscountAmount);

// Specification / Rule Abstraction
public interface IInsuranceRule
{
    bool IsApplicable(InsuranceApplication app);
    DiscountResult Apply(InsuranceApplication app);
}

// Concrete Rule 1: Safe Mature Driver
public class SafeMatureDriverRule : IInsuranceRule
{
    public bool IsApplicable(InsuranceApplication app) => app.DriverAge >= 30 && app.PriorAccidents == 0;

    public DiscountResult Apply(InsuranceApplication app) =>
        new("Safe Mature Driver Bonus", app.BaseCost * 0.15m);
}

// Concrete Rule 2: Green Electric Vehicle Incentive
public class ElectricVehicleIncentiveRule : IInsuranceRule
{
    public bool IsApplicable(InsuranceApplication app) => app.IsElectricVehicle;

    public DiscountResult Apply(InsuranceApplication app) =>
        new("Clean Energy Discount", 250m);
}

// Rule Engine Evaluator: Never modified when new rules are added
public class InsurancePricingEngine
{
    private readonly IEnumerable<IInsuranceRule> _rules;

    public InsurancePricingEngine(IEnumerable<IInsuranceRule> rules) => _rules = rules;

    public decimal CalculateFinalPremium(InsuranceApplication app)
    {
        decimal totalDiscount = 0m;

        foreach (var rule in _rules.Where(r => r.IsApplicable(app)))
        {
            var result = rule.Apply(app);
            Console.WriteLine($"[Applied Rule] {result.RuleName}: -${result.DiscountAmount:N2}");
            totalDiscount += result.DiscountAmount;
        }

        return Math.Max(app.BaseCost - totalDiscount, 100m);
    }
}

public class Program
{
    public static void Main()
    {
        var rules = new IInsuranceRule[]
        {
            new SafeMatureDriverRule(),
            new ElectricVehicleIncentiveRule()
        };

        var engine = new InsurancePricingEngine(rules);
        var app = new InsuranceApplication(DriverAge: 35, IsElectricVehicle: true, PriorAccidents: 0, BaseCost: 2000m);

        decimal finalCost = engine.CalculateFinalPremium(app);
        Console.WriteLine($"Final Premium: ${finalCost:N2}");
    }
}
```

*Expected Output:*
```text
[Applied Rule] Safe Mature Driver Bonus: -$300.00
[Applied Rule] Clean Energy Discount: -$250.00
Final Premium: $1,450.00
```

**Key Takeaway:**
Eliminate switch statement duplication by adopting a Rule Engine where each business scenario lives in an isolated, independently testable specification class.

---

### Q18. An inheritance hierarchy has grown to six levels, and a change to a base class breaks several derived classes. How would you simplify the design?

**Definition/Answer:**
A 6-level inheritance hierarchy is a textbook **Deep Inheritance Tree Anti-pattern**. It triggers the **Fragile Base Class problem**: deep subclasses inherit dozens of internal implementation details, unintended state, and side effects. A change to a method at level 2 ripples uncontrollably down to levels 3, 4, 5, and 6.

**Simplification Strategy:**
1. **Flatten the Hierarchy:** Enforce a maximum inheritance depth of 1 (or at most 2 levels for domain entity identity).
2. **Decompose via Composition (Strategy/Policy):** Identify why the middle levels exist. Usually, they represent variations in behavior (e.g., `InterestCalculation`, `WithdrawalLimitChecking`, `FeeAssessment`). Convert these tiers into injected strategy components.
3. **Seal Derived Classes:** Mark leaf classes as `sealed` to prevent junior developers from continuing to extend the hierarchy.
4. **Use Role Interfaces:** Replace intermediate abstract types with capability interfaces (`IInterestBearing`, `IOverdraftCapable`).

**Real-World Example:**
In a core retail banking engine, the hierarchy had grown to:
`Object -> Entity -> Account -> InterestBearingAccount -> CheckingAccount -> PremiumCheckingAccount -> HighNetWorthCheckingAccount`. 
A small bug fix in `Account.Withdraw()` broke minimum balance calculation in `HighNetWorthCheckingAccount` because three intermediate levels were overriding and calling `base.Withdraw()` with conflicting assumptions.

**Code Example:**
```csharp
// BEFORE (Deep Fragile Hierarchy - Anti-Pattern):
// class Account { ... }
// class InterestAccount : Account { ... }
// class CheckingAccount : InterestAccount { ... }
// class PremiumCheckingAccount : CheckingAccount { ... } // 6 Levels deep!

// AFTER (Flattened Architecture with Composition & Injected Strategies):

public interface IInterestPolicy
{
    decimal CalculateInterest(decimal balance);
}

public interface IFeePolicy
{
    decimal CalculateMonthlyFee(decimal balance);
}

// Reusable concrete strategies
public class PremiumInterestPolicy : IInterestPolicy
{
    public decimal CalculateInterest(decimal balance) => balance * 0.045m;
}

public class WaivedFeePolicy : IFeePolicy
{
    public decimal CalculateMonthlyFee(decimal balance) => 0m;
}

// Flat, sealed domain entity (Depth: 1 level)
public sealed class BankAccount
{
    public string AccountNumber { get; init; } = string.Empty;
    public decimal Balance { get; private set; }
    
    private readonly IInterestPolicy _interestPolicy;
    private readonly IFeePolicy _feePolicy;

    public BankAccount(string accNo, decimal initialBalance, IInterestPolicy interestPolicy, IFeePolicy feePolicy)
    {
        AccountNumber = accNo;
        Balance = initialBalance;
        _interestPolicy = interestPolicy;
        _feePolicy = feePolicy;
    }

    public void ApplyMonthlyAccrual()
    {
        decimal interest = _interestPolicy.CalculateInterest(Balance);
        decimal fee = _feePolicy.CalculateMonthlyFee(Balance);
        Balance += interest - fee;

        Console.WriteLine($"Account {AccountNumber} | Interest Added: +${interest:N2} | Fee Deducted: -${fee:N2} | New Balance: ${Balance:N2}");
    }
}

public class Program
{
    public static void Main()
    {
        // Compose behavior dynamically without rigid class inheritance
        var hnwAccount = new BankAccount(
            "HNW-9901", 
            initialBalance: 500000m, 
            new PremiumInterestPolicy(), 
            new WaivedFeePolicy()
        );

        hnwAccount.ApplyMonthlyAccrual();
    }
}
```

*Expected Output:*
```text
Account HNW-9901 | Interest Added: +$22,500.00 | Fee Deducted: -$0.00 | New Balance: $522,500.00
```

**Key Takeaway:**
Deep inheritance is brittle; flatten the tree to a single level and inject strategy policies to compose variations in behavior.

---

### Q19. You need to add audit logging to multiple business operations. Would you use inheritance, composition, decorators, or another approach? Explain the trade-offs.

**Definition/Answer:**
To add audit logging (a classic cross-cutting concern), we evaluate four approaches:
1. **Inheritance (`BaseAuditedService`):** Derived services inherit audit helper methods.  
   *Trade-off:* **Worst approach.** High coupling, pollutes domain code, consumes the single inheritance slot, and cannot audit across different class types.
2. **Direct Composition (calling `_auditLogger.Log()` inside methods):**  
   *Trade-off:* Straightforward but repetitive. Clutters core business logic with infrastructure plumbing and is easily forgotten by developers.
3. **Decorator Pattern (Gang of Four):** Wraps the target service interface with an auditing decorator implementing the same contract.  
   *Trade-off:* **Excellent.** Fully decouples auditing from business logic; adheres to SRP and OCP; easy to test.
4. **Pipeline Behaviors (MediatR / ASP.NET Core Middleware):** In CQRS or HTTP pipelines, behaviors intercept incoming requests globally.  
   *Trade-off:* **Best for large enterprise architectures.** Write once; applies automatically to all commands/queries.

**Recommendation:**
Use the **Decorator Pattern** for interface-based domain services, or **MediatR Pipeline Behaviors** if the project uses CQRS.

**Real-World Example:**
In a financial wire-transfer microservice, every fund disbursement, beneficiary update, and currency exchange must be recorded in an immutable compliance ledger. Using a Decorator allows the `TransferService` to focus purely on monetary rules, while `AuditingTransferServiceDecorator` handles hashing, timestamps, and audit log persistence.

**Code Example:**
```csharp
public record TransferRequest(string FromIban, string ToIban, decimal Amount);

// Core Service Contract
public interface ITransferService
{
    Task<bool> ExecuteTransferAsync(TransferRequest request);
}

// 1. Core Business Implementation (Zero audit pollution - SRP compliant)
public class TransferService : ITransferService
{
    public async Task<bool> ExecuteTransferAsync(TransferRequest request)
    {
        await Task.Yield();
        Console.WriteLine($"[Core Logic] Transferred ${request.Amount} from {request.FromIban} to {request.ToIban}");
        return true;
    }
}

// 2. Decorator: Adds cross-cutting auditing transparently (OCP compliant)
public class AuditedTransferServiceDecorator : ITransferService
{
    private readonly ITransferService _inner;

    public AuditedTransferServiceDecorator(ITransferService inner)
    {
        _inner = inner;
    }

    public async Task<bool> ExecuteTransferAsync(TransferRequest request)
    {
        var startTime = DateTime.UtcNow;
        Console.WriteLine($"[Audit START] Initiating transfer for {request.FromIban} at {startTime:O}");

        try
        {
            var result = await _inner.ExecuteTransferAsync(request);
            Console.WriteLine($"[Audit SUCCESS] Transfer succeeded with result: {result}");
            return result;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"[Audit FAILURE] Transfer failed: {ex.Message}");
            throw;
        }
    }
}

public class Program
{
    public static async Task Main()
    {
        // Wire up using Decorator (can be automated via Scrutor in DI: services.Decorate<ITransferService, AuditedTransferServiceDecorator>())
        ITransferService coreService = new TransferService();
        ITransferService decoratedService = new AuditedTransferServiceDecorator(coreService);

        var request = new TransferRequest("US12345", "UK67890", 25000m);
        await decoratedService.ExecuteTransferAsync(request);
    }
}
```

*Expected Output:*
```text
[Audit START] Initiating transfer for US12345 at 2026-10-27T06:23:04.0000000Z
[Core Logic] Transferred $25000 from US12345 to UK67890
[Audit SUCCESS] Transfer succeeded with result: True
```

**Key Takeaway:**
Use the Decorator pattern (or pipeline behaviors) to intercept cross-cutting concerns like auditing without contaminating core business logic.

---

### Q20. A new implementation technically satisfies an interface but throws NotSupportedException for several required methods. What does this indicate about the abstraction?

**Definition/Answer:**
When an implementation satisfies an interface at compile time but throws `NotSupportedException` at runtime for several methods, it indicates that:
1. **The Abstraction Violates the Interface Segregation Principle (ISP):** The interface is bloated ("fat") and forces implementers to declare methods they have no capacity to support.
2. **The Abstraction Violates the Liskov Substitution Principle (LSP):** Clients expecting an instance of the interface will encounter unexpected runtime crashes, breaking the behavioral contract.
3. **The Abstraction Suffers from False/Forced Polymorphism:** Dissimilar concepts have been unnaturally shoehorned into a single contract.
4. **Leaky/Over-generalized Design:** The interface was designed assuming all storage or processing mechanisms behave identically (e.g., treating an Amazon S3 object store as a local POSIX hierarchical file system).

**How to Fix:**
- Segregate the fat interface into smaller, granular capability contracts (e.g., `IReadOnlyStorage`, `IWriteableStorage`, `IHierarchicalDirectoryStorage`).
- Use the **Role Interface** pattern where clients only ask for the specific sub-capability they intend to execute.

**Real-World Example:**
An enterprise cloud abstraction `ICloudStorageProvider` defined `UploadFile()`, `DownloadFile()`, `CreateDirectory()`, `SetPosixPermissions()`, and `GetSymlinkTarget()`. When integrating an AWS S3 driver, `CreateDirectory()` and `SetPosixPermissions()` threw `NotSupportedException` because AWS S3 is a flat, key-value object bucket with no native directories or Unix file permissions.

**Code Example:**
```csharp
// FLAWED ABSTRACTION: Fat Interface violating ISP & LSP
public interface IFatCloudStorage
{
    void UploadBlob(string key, byte[] data);
    byte[] DownloadBlob(string key);
    void CreateDirectory(string path);          // AWS S3 cannot support this!
    void SetUnixPermissions(string path, int mode); // AWS S3 cannot support this!
}

// REFACTORED ABSTRACTION: Clean Segregated Interfaces (ISP Compliant)
public interface IBlobStorage
{
    Task UploadBlobAsync(string key, byte[] data);
    Task<byte[]> DownloadBlobAsync(string key);
}

public interface IHierarchicalDirectorySupport
{
    Task CreateDirectoryAsync(string path);
    Task SetPermissionsAsync(string path, int mode);
}

// AWS S3 implements only what it genuinely supports (LSP preserved!)
public class AwsS3StorageProvider : IBlobStorage
{
    public async Task UploadBlobAsync(string key, byte[] data)
    {
        await Task.Yield();
        Console.WriteLine($"[AWS S3] Uploaded {data.Length} bytes to key: {key}");
    }

    public async Task<byte[]> DownloadBlobAsync(string key)
    {
        await Task.Yield();
        return Array.Empty<byte>();
    }
}

// Azure Data Lake / On-Premise SFTP implements both
public class AzureDataLakeStorageProvider : IBlobStorage, IHierarchicalDirectorySupport
{
    public async Task UploadBlobAsync(string key, byte[] data) => await Task.Yield();
    public async Task<byte[]> DownloadBlobAsync(string key) => await Task.FromResult(Array.Empty<byte>());

    public async Task CreateDirectoryAsync(string path)
    {
        await Task.Yield();
        Console.WriteLine($"[Azure DataLake] Created hierarchical directory: {path}");
    }

    public async Task SetPermissionsAsync(string path, int mode) => await Task.Yield();
}

public class Program
{
    public static async Task Main()
    {
        IBlobStorage storage = new AwsS3StorageProvider();
        await storage.UploadBlobAsync("profiles/avatar_99.png", new byte[128]);

        // Feature query pattern: safe check before invoking optional capabilities
        if (storage is IHierarchicalDirectorySupport directoryCapable)
        {
            await directoryCapable.CreateDirectoryAsync("/profiles/thumbnails");
        }
        else
        {
            Console.WriteLine("[Client Info] Provider is an object store; skipping directory creation.");
        }
    }
}
```

*Expected Output:*
```text
[AWS S3] Uploaded 128 bytes to key: profiles/avatar_99.png
[Client Info] Provider is an object store; skipping directory creation.
```

**Key Takeaway:**
If an implementer must throw `NotSupportedException` to satisfy an interface, your abstraction is broken; segregate the contract into fine-grained role interfaces that reflect real capabilities.
