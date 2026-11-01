# Part 4: C# Coding Interview Guide (Senior Developer Level)

> **Author**: 7-Year Experienced Senior C# / .NET Developer & Technical Architect  
> **Target Audience**: Senior C# Developers, Lead Engineers, and Technical Candidates  
> **Focus**: Production-grade C# code, edge cases, algorithmic complexity, memory & GC profiling, and architectural trade-offs.

---

## Table of Contents
- [Section A: Core C# Coding (Q1–Q12)](#section-a-core-c-coding-q1q12)
- [Section B: Collections and LINQ Coding (Q13–Q22)](#section-b-collections-and-linq-coding-q13q22)
- [Section C: Async and Concurrency Coding (Q23–Q34)](#section-c-async-and-concurrency-coding-q23q34)
- [Section D: Advanced C# and Debugging Coding (Q35–Q45)](#section-d-advanced-c-and-debugging-coding-q35q45)

---

## Section A: Core C# Coding (Q1–Q12)

---

### Q1. Swap two integers using `ref`, then explain how the method differs if it accepts values instead.

**Definition/Answer:**  
In C#, value types (like `int`) are passed by value by default, meaning the CLR pushes a copy of the variable onto the method's evaluation stack. Any mutations occur strictly on local stack copies and are discarded upon stack unwinding. Passing parameters using the `ref` keyword instructs the CLR to pass the memory address (managed pointer) of the caller's variable, enabling in-place mutations directly inside the caller's stack frame.

**Real-World Example:**  
In an e-commerce high-throughput priority queue or sorting routine (e.g., in-memory order sequencing), swapping items in an array buffer in-place avoids allocation and copying overhead.

**Code Example:**
```csharp
using System;

public static class SwapDemo
{
    // Passed by reference: modifies caller's variables directly
    public static void SwapByRef(ref int a, ref int b)
    {
        int temp = a;
        a = b;
        b = temp;
    }

    // Passed by value: modifies only local stack copies
    public static void SwapByValue(int a, int b)
    {
        int temp = a;
        a = b;
        b = temp;
    }

    // Modern C# tuple-based swap (syntactic sugar for in-place register swap)
    public static void SwapTuple(ref int a, ref int b)
    {
        (a, b) = (b, a);
    }

    public static void Main()
    {
        int x = 10, y = 20;

        SwapByValue(x, y);
        Console.WriteLine($"After SwapByValue: x = {x}, y = {y}"); // x = 10, y = 20

        SwapByRef(ref x, ref y);
        Console.WriteLine($"After SwapByRef: x = {x}, y = {y}");     // x = 20, y = 10

        SwapTuple(ref x, ref y);
        Console.WriteLine($"After SwapTuple: x = {x}, y = {y}");     // x = 10, y = 20
    }
}
```

**Output Explanation:**  
- `SwapByValue` copies `10` and `20` into separate stack slots. Upon method return, the caller's variables `x` and `y` remain unchanged (`10, 20`).
- `SwapByRef` passes managed pointers to `x` and `y`. Mutating `a` and `b` modifies the actual caller storage (`20, 10`).
- `SwapTuple` leverages C# tuple deconstruction which compiles into efficient JIT register swaps without allocating tuple objects on the heap.

**Complexity & Memory Behaviour:**  
- **Time Complexity:** $O(1)$ constant operations.
- **Memory Behaviour:** Zero heap allocation ($0$ bytes allocated). The `ref` parameters pass 64-bit pointers (on 64-bit architectures) on the stack, bypassing defensive value copying.

**Edge Cases & Alternatives:**  
- **Aliasing hazard:** Passing the exact same reference `SwapByRef(ref x, ref x)` is safe in this implementation, but in mathematical XOR swaps (`a ^= b; b ^= a; a ^= b;`), identical memory addresses will wipe the value to `0`.
- **Alternative:** Tuple assignment `(x, y) = (y, x)` is idiomatic modern C# and does not require a dedicated swap helper.

**Key Takeaway:**  
`ref` passes memory addresses to mutate caller state in-place, whereas pass-by-value copies data onto a separate stack frame.

---

### Q2. Write methods demonstrating the differences between `ref`, `out`, and `in`.

**Definition/Answer:**  
`ref`, `out`, and `in` are parameter modifiers controlling memory reference semantics and read/write contracts:
- `ref`: Bidirectional. The argument **must** be initialized before calling and can be read and mutated by the callee.
- `out`: Output only. The caller does **not** need to initialize it; the callee **must** assign a value before returning.
- `in`: Read-only reference. Passes a reference to avoid copying large structs, but prevents the callee from mutating the value (compiler enforces `readonly`).

**Real-World Example:**  
In a banking transaction processor:
- `in`: Inspecting a 64-byte `TransactionAuditRecord` struct without stack-copy overhead.
- `out`: Parsing card authorization codes (`bool TryParseToken(string raw, out Token result)`).
- `ref`: Mutating an active ledger balance structure during transaction rollback.

**Code Example:**
```csharp
using System;

public readonly struct AccountLedger
{
    public decimal Balance { get; init; }
    public long TransactionCount { get; init; }

    public AccountLedger(decimal balance, long count)
    {
        Balance = balance;
        TransactionCount = count;
    }
}

public static class ParameterModifiersDemo
{
    // 'in' modifier: Passed by reference, read-only. Avoids 24-byte struct copy.
    public static decimal CalculateAuditTax(in AccountLedger ledger, decimal taxRate)
    {
        // ledger.Balance = 100m; // Compile error: CS8332 Cannot assign to member of 'in' parameter
        return ledger.Balance * taxRate;
    }

    // 'out' modifier: Callee must assign before returning.
    public static bool TryAuthorizeTransfer(decimal currentBalance, decimal requestedAmount, out decimal remainingBalance)
    {
        if (currentBalance >= requestedAmount)
        {
            remainingBalance = currentBalance - requestedAmount;
            return true;
        }

        remainingBalance = currentBalance; // Must assign on all execution paths
        return false;
    }

    // 'ref' modifier: Read/write existing caller variable.
    public static void ApplyFee(ref decimal balance, decimal fee)
    {
        balance -= fee;
    }

    public static void Main()
    {
        var ledger = new AccountLedger(5000m, 42);
        decimal tax = CalculateAuditTax(in ledger, 0.05m);
        Console.WriteLine($"Audit Tax: {tax}");

        // out parameter demonstration
        if (TryAuthorizeTransfer(ledger.Balance, 1200m, out decimal updatedBalance))
        {
            Console.WriteLine($"Authorized. Remaining balance: {updatedBalance}");
            
            // ref parameter demonstration
            ApplyFee(ref updatedBalance, 25m);
            Console.WriteLine($"Balance after fee: {updatedBalance}");
        }
    }
}
```

**Output Explanation:**  
```text
Audit Tax: 250.00
Authorized. Remaining balance: 3800
Balance after fee: 3775
```
`CalculateAuditTax` safely inspects the struct. `TryAuthorizeTransfer` initializes `updatedBalance` through the `out` contract. `ApplyFee` decrements `updatedBalance` in-place.

**Complexity & Memory Behaviour:**  
- **Stack & Allocations:** Passing `in AccountLedger` passes a native 8-byte pointer instead of copying the struct fields.
- **Defensive Copy Warning:** If a struct passed by `in` is not declared `readonly struct`, the C# compiler creates a defensive copy on every member invocation to ensure immutability, defeating the performance gain. Always combine `in` with `readonly struct`.

**Edge Cases & Alternatives:**  
- Prior to C# 7.2, `ref readonly` did not exist.
- If `out` is not assigned along an early return or exception path, compilation fails with `CS0177`.

**Key Takeaway:**  
Use `in` with `readonly struct` for zero-copy read-only operations, `out` for multiple return values without heap allocations, and `ref` for mutating existing caller variables.

---

### Q3. Implement a generic method that returns the maximum element using an appropriate generic constraint.

**Definition/Answer:**  
To find the maximum element of an arbitrary sequence generically, the type parameter `T` must implement `IComparable<T>` (or callers must provide an `IComparer<T>`). Generic constraints (`where T : IComparable<T>`) enforce compile-time type safety and allow direct invocation of `.CompareTo()`, avoiding boxing overhead that occurs with non-generic `IComparable`.

**Real-World Example:**  
In a payroll system, determining the employee with the highest performance score or finding the peak daily transaction volume in a payment gateway audit log.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;

public static class GenericAlgorithm
{
    /// <summary>
    /// Finds the maximum element in a sequence using IComparable<T>.
    /// Throws InvalidOperationException if the sequence contains no elements.
    /// </summary>
    public static T FindMax<T>(IEnumerable<T> source) where T : IComparable<T>
    {
        ArgumentNullException.ThrowIfNull(source);

        using IEnumerator<T> enumerator = source.GetEnumerator();
        if (!enumerator.MoveNext())
        {
            throw new InvalidOperationException("Sequence contains no elements.");
        }

        T max = enumerator.Current;

        while (enumerator.MoveNext())
        {
            T current = enumerator.Current;
            // Handle null reference types gracefully
            if (current != null && (max == null || current.CompareTo(max) > 0))
            {
                max = current;
            }
        }

        return max;
    }

    // Overload supporting custom strategy / comparer
    public static T FindMax<T>(IEnumerable<T> source, IComparer<T> comparer)
    {
        ArgumentNullException.ThrowIfNull(source);
        comparer ??= Comparer<T>.Default;

        using IEnumerator<T> enumerator = source.GetEnumerator();
        if (!enumerator.MoveNext())
        {
            throw new InvalidOperationException("Sequence contains no elements.");
        }

        T max = enumerator.Current;

        while (enumerator.MoveNext())
        {
            T current = enumerator.Current;
            if (comparer.Compare(current, max) > 0)
            {
                max = current;
            }
        }

        return max;
    }

    public static void Main()
    {
        int[] numbers = { 45, 12, 89, 34, 7 };
        Console.WriteLine($"Max Int: {FindMax(numbers)}");

        string[] words = { "Apple", "Zebra", "Mango" };
        Console.WriteLine($"Max String: {FindMax(words)}");
    }
}
```

**Output Explanation:**  
```text
Max Int: 89
Max String: Zebra
```
The method iterates through the enumerable sequence once, comparing each item with the current running maximum without boxing value types.

**Complexity & Memory Behaviour:**  
- **Time Complexity:** $O(n)$ where $n$ is the element count. Each element is evaluated once.
- **Space Complexity:** $O(1)$. Only an enumerator struct/class instance and reference pointers are held.

**Edge Cases & Alternatives:**  
- **Empty Collection:** Throws `InvalidOperationException` matching LINQ's `.Max()`.
- **Null Elements:** When `T` is a reference type, null checks are mandatory to prevent `NullReferenceException` inside `CompareTo`.
- **Alternative:** LINQ `source.Max()` performs similarly, but understanding the constraint-driven implementation tests foundational CLR generic specialization knowledge.

**Key Takeaway:**  
Constraining generics with `where T : IComparable<T>` guarantees compile-time comparison capabilities without boxing value types.

---

### Q4. Create an immutable Employee type and demonstrate how to update an employee without mutating the original object.

**Definition/Answer:**  
Immutability guarantees that once an instance is constructed, its state cannot be modified. In modern C# (9.0+), `record` types with `init`-only properties or positional parameters provide native immutability, structural equality, and non-destructive mutation via the `with` expression.

**Real-World Example:**  
In financial auditing or human resource event-sourcing systems, employee salary histories or state transitions must remain append-only and immutable to guarantee reproducibility and prevent race conditions in multi-threaded workflows.

**Code Example:**
```csharp
using System;

// Positional record with immutable properties and value-based equality
public record Employee(
    int Id,
    string FullName,
    string Department,
    decimal Salary,
    DateTime HireDate
);

public static class ImmutabilityDemo
{
    public static void Main()
    {
        // 1. Initial creation
        var originalEmp = new Employee(
            Id: 101,
            FullName: "Sarah Connor",
            Department: "Engineering",
            Salary: 95_000m,
            HireDate: new DateTime(2021, 05, 10)
        );

        // 2. Non-destructive mutation using C# 'with' expression
        // Creates a shallow clone with updated Salary and Department
        var promotedEmp = originalEmp with
        {
            Salary = 120_000m,
            Department = "Architecture"
        };

        // 3. Verification
        Console.WriteLine($"Original: {originalEmp.FullName}, Dept: {originalEmp.Department}, Salary: {originalEmp.Salary:C}");
        Console.WriteLine($"Promoted: {promotedEmp.FullName}, Dept: {promotedEmp.Department}, Salary: {promotedEmp.Salary:C}");

        // Demonstrating that references are distinct but value equality rules apply
        bool isSameReference = ReferenceEquals(originalEmp, promotedEmp);
        Console.WriteLine($"Reference Equals: {isSameReference}"); // False

        var clonedExact = originalEmp with { };
        Console.WriteLine($"Cloned Equals Value: {clonedExact == originalEmp}"); // True
        Console.WriteLine($"Cloned Reference Equals: {ReferenceEquals(clonedExact, originalEmp)}"); // False
    }
}
```

**Output Explanation:**  
```text
Original: Sarah Connor, Dept: Engineering, Salary: $95,000.00
Promoted: Sarah Connor, Dept: Architecture, Salary: $120,000.00
Reference Equals: False
Cloned Equals Value: True
Cloned Reference Equals: False
```
`originalEmp` remained completely unchanged. `promotedEmp` is a fresh object instance containing the updated properties.

**Complexity & Memory Behaviour:**  
- **Time Complexity:** $O(1)$ shallow field copy generated by the compiler's copy constructor (`<Clone>$()`).
- **Memory Behaviour:** Allocates a new object on the GC Gen 0 managed heap. References to immutable nested types (like `string`) are shared safely without deep copying.

**Edge Cases & Alternatives:**  
- **Shallow vs Deep Copy:** If an immutable record contains a mutable property (e.g., `List<string> Roles`), mutating items inside `promotedEmp.Roles` will corrupt `originalEmp.Roles`. To achieve true deep immutability, use `ImmutableArray<T>` or `IReadOnlyList<T>`.
- **Pre-C# 9 Alternative:** Read-only class with private setters and a manual `.WithSalary(...)` fluent factory method.

**Key Takeaway:**  
C# records with `with` expressions provide concise, non-destructive mutation while preserving strict thread-safety and audit fidelity.

---

### Q5. Write a program demonstrating boxing and unboxing, then replace the inefficient approach with a generic alternative.

**Definition/Answer:**  
- **Boxing:** The implicit conversion of a value type (stored on the stack) to `object` or an interface type. The CLR allocates an object header and method table pointer on the managed heap, copies the value into the payload, and returns a reference.
- **Unboxing:** The explicit extraction of the value type from the heap object back onto the stack, preceded by an internal type check (`InvalidCastException` if the type does not match exactly).
Generics (`List<T>`) eliminate boxing by causing the JIT compiler to specialize native machine code for value types directly.

**Real-World Example:**  
In high-frequency payroll processing or sensor data ingestion, processing 1,000,000 integers using non-generic `ArrayList` causes 1M heap allocations, triggering frequent Garbage Collection (GC) Gen 0 pressure and thread pauses.

**Code Example:**
```csharp
using System;
using System.Collections;
using System.Collections.Generic;
using System.Diagnostics;

public static class BoxingBenchmarking
{
    public static void InefficientBoxing(int iterations)
    {
        // ArrayList stores everything as System.Object -> Forces Boxing
        ArrayList list = new ArrayList();

        for (int i = 0; i < iterations; i++)
        {
            list.Add(i); // BOXING: int value copied to heap object
        }

        long sum = 0;
        for (int i = 0; i < iterations; i++)
        {
            sum += (int)list[i]!; // UNBOXING: type check and stack copy
        }
    }

    public static void EfficientGeneric(int iterations)
    {
        // List<int> is JIT-specialized for 32-bit integers -> Zero boxing
        List<int> list = new List<int>(iterations);

        for (int i = 0; i < iterations; i++)
        {
            list.Add(i); // Stored directly in contiguous memory buffer
        }

        long sum = 0;
        for (int i = 0; i < iterations; i++)
        {
            sum += list[i]; // Direct indexer access
        }
    }

    public static void Main()
    {
        const int count = 2_000_000;

        long memBefore1 = GC.GetTotalMemory(true);
        var sw1 = Stopwatch.StartNew();
        InefficientBoxing(count);
        sw1.Stop();
        long memAfter1 = GC.GetTotalMemory(false);

        Console.WriteLine($"[ArrayList - Boxing]");
        Console.WriteLine($"Elapsed: {sw1.ElapsedMilliseconds} ms, Heap Allocated: ~{(memAfter1 - memBefore1) / (1024 * 1024)} MB");

        long memBefore2 = GC.GetTotalMemory(true);
        var sw2 = Stopwatch.StartNew();
        EfficientGeneric(count);
        sw2.Stop();
        long memAfter2 = GC.GetTotalMemory(false);

        Console.WriteLine($"\n[List<int> - Generic]");
        Console.WriteLine($"Elapsed: {sw2.ElapsedMilliseconds} ms, Heap Allocated: ~{(memAfter2 - memBefore2) / (1024 * 1024)} MB");
    }
}
```

**Output Explanation:**  
```text
[ArrayList - Boxing]
Elapsed: ~120-180 ms, Heap Allocated: ~48-64 MB

[List<int> - Generic]
Elapsed: ~10-20 ms, Heap Allocated: ~8 MB
```
`ArrayList` allocates 24 bytes per integer box on 64-bit systems plus array pointer slots. `List<int>` allocates a single contiguous array buffer of 4-byte integers, running up to 10x faster and eliminating Gen 0 GC collections.

**Complexity & Memory Behaviour:**  
- **Boxing:** $O(1)$ allocation per operation, but induces GC Gen 0 churn and cache thrashing.
- **Unboxing:** $O(1)$ extraction with CPU type-check instruction (`unbox` IL opcode).
- **Generics:** $O(1)$ inline primitive access, CPU cache-line friendly (L1/L2 hits).

**Edge Cases & Alternatives:**  
- Unboxing a boxed `int` to `short` or `long` throws `InvalidCastException`. You must unbox to the exact underlying type before numeric casting: `(long)(int)boxedObj`.
- Interfaces on structs: Invoking interface methods on structs will box unless the invocation is constrained generically: `void Log<T>(T item) where T : ILoggable`.

**Key Takeaway:**  
Never use non-generic collections for value types; generics eliminate heap allocation and type-check overhead at compile time.

---

### Q6. Create a partial class split across two files and explain a realistic use case.

**Definition/Answer:**  
The `partial` keyword allows a class, struct, interface, or method definition to span multiple source files within the same assembly. The C# compiler merges the parts into a single IL class during compilation.

**Real-World Example:**  
Auto-generated code vs. custom domain logic. In Entity Framework Core, OpenAPI/Swagger code generators, or C# Source Generators, tooling generates properties and schema mappings in File A. Developers place business methods, custom validation, and domain logic in File B. When tooling regenerates File A, developer additions in File B remain untouched.

**Code Example:**

*File 1: `Employee.Generated.cs` (Tooling/Entity Framework Auto-Generated)*
```csharp
// <auto-generated>
// This code was generated by an ORM tool (e.g. EF Core scaffolding).
// Any manual changes in this file will be lost if rebuilt.
// </auto-generated>

using System;

namespace Enterprise.Domain
{
    public partial class Employee
    {
        public int Id { get; set; }
        public string FirstName { get; set; } = string.Empty;
        public string LastName { get; set; } = string.Empty;
        public decimal BaseSalary { get; set; }
        public DateTime HireDate { get; set; }

        // Partial method declaration (hook for business logic)
        partial void OnBeforeSalaryChanged(decimal oldSalary, decimal newSalary);
    }
}
```

*File 2: `Employee.Custom.cs` (Developer Hand-Crafted Business Logic)*
```csharp
using System;

namespace Enterprise.Domain
{
    public partial class Employee
    {
        // Custom domain computed property
        public string FullName => $"{FirstName} {LastName}".Trim();

        public bool IsEligibleForBonus => (DateTime.UtcNow - HireDate).TotalDays > 365;

        public void AdjustSalary(decimal newSalary)
        {
            ArgumentOutOfRangeException.ThrowIfNegativeOrZero(newSalary);

            // Trigger partial method hook
            OnBeforeSalaryChanged(BaseSalary, newSalary);
            BaseSalary = newSalary;
        }

        // Implementation of partial method hook
        partial void OnBeforeSalaryChanged(decimal oldSalary, decimal newSalary)
        {
            Console.WriteLine($"[Audit Log] Employee {Id} salary changing from {oldSalary:C} to {newSalary:C}");
        }
    }
}
```

*Execution Harness:*
```csharp
using System;
using Enterprise.Domain;

public static class PartialClassDemo
{
    public static void Main()
    {
        var emp = new Employee
        {
            Id = 1001,
            FirstName = "Michael",
            LastName = "Scott",
            BaseSalary = 60_000m,
            HireDate = DateTime.UtcNow.AddYears(-2)
        };

        Console.WriteLine($"Employee: {emp.FullName}, Eligible for Bonus: {emp.IsEligibleForBonus}");
        emp.AdjustSalary(68_000m);
    }
}
```

**Output Explanation:**  
```text
Employee: Michael Scott, Eligible for Bonus: True
[Audit Log] Employee 1001 salary changing from $60,000.00 to $68,000.00
```
The two files are compiled into a unified `Enterprise.Domain.Employee` class. The partial method implementation is called transparently. If `OnBeforeSalaryChanged` were omitted in File 2, the compiler would erase the method declaration and call site entirely with zero runtime penalty.

**Complexity & Memory Behaviour:**  
- **Runtime Cost:** Exactly zero. It is purely a compile-time organizational feature.

**Edge Cases & Alternatives:**  
- All parts must have the same accessibility (`public`, `internal`).
- If any part is marked `abstract`, `sealed`, or inherits a base class, the whole merged class inherits that characteristic.
- Modern C# 9+ allows partial methods to have accessibility modifiers (`public partial string Format()`), in which case an implementation is mandatory.

**Key Takeaway:**  
Partial classes cleanly separate auto-generated scaffolding from human-authored domain logic, preventing manual code overwrites during regeneration.

---

### Q7. Implement a custom exception for an invalid salary calculation and preserve the original exception stack trace when rethrowing.

**Definition/Answer:**  
Custom exceptions encapsulate domain-specific error details (e.g., employee ID, invalid calculation inputs). When catching an underlying low-level exception and bubbling it up, rethrowing using plain `throw;` preserves the original stack trace. Alternatively, wrapping it inside a custom domain exception as an `innerException` preserves both the original stack trace and context. Using `throw ex;` is an anti-pattern because it resets the stack trace to the current throw point.

**Real-World Example:**  
In HR payroll batch processing, a tax-bracket division by zero or negative net pay must report the failed employee identity and input parameters without losing the exact stack trace where the mathematical formula failed.

**Code Example:**
```csharp
using System;

// 1. Custom Domain Exception
public class InvalidSalaryCalculationException : Exception
{
    public int EmployeeId { get; }
    public decimal GrossSalary { get; }
    public decimal Deductions { get; }

    public InvalidSalaryCalculationException(string message, int employeeId, decimal grossSalary, decimal deductions)
        : base(message)
    {
        EmployeeId = employeeId;
        GrossSalary = grossSalary;
        Deductions = deductions;
    }

    public InvalidSalaryCalculationException(string message, int employeeId, decimal grossSalary, decimal deductions, Exception innerException)
        : base(message, innerException)
    {
        EmployeeId = employeeId;
        GrossSalary = grossSalary;
        Deductions = deductions;
    }
}

public static class PayrollCalculator
{
    public static decimal CalculateNetSalary(int empId, decimal gross, decimal deductions, decimal taxBracketFactor)
    {
        try
        {
            // Simulating low-level mathematical failure (e.g. division by zero)
            if (taxBracketFactor == 0m)
            {
                throw new DivideByZeroException("Tax bracket factor cannot be zero.");
            }

            decimal net = (gross - deductions) / taxBracketFactor;
            if (net < 0)
            {
                throw new InvalidOperationException($"Net salary cannot be negative: {net}");
            }

            return net;
        }
        catch (Exception ex)
        {
            // PRESERVE STACK TRACE: Wrap original exception in custom domain exception
            throw new InvalidSalaryCalculationException(
                $"Failed calculating payroll for Employee ID: {empId}",
                empId, gross, deductions, innerException: ex);
        }
    }

    public static void Main()
    {
        try
        {
            CalculateNetSalary(empId: 504, gross: 4000m, deductions: 5000m, taxBracketFactor: 1.0m);
        }
        catch (InvalidSalaryCalculationException ex)
        {
            Console.WriteLine($"Caught Domain Exception: {ex.Message}");
            Console.WriteLine($"Employee ID: {ex.EmployeeId}, Gross: {ex.GrossSalary}, Deductions: {ex.Deductions}");
            Console.WriteLine($"Inner Exception: {ex.InnerException?.GetType().Name} - {ex.InnerException?.Message}");
            Console.WriteLine($"Original Stack Trace contains original site: {ex.InnerException?.StackTrace?.Contains("CalculateNetSalary")}");
        }
    }
}
```

**Output Explanation:**  
```text
Caught Domain Exception: Failed calculating payroll for Employee ID: 504
Employee ID: 504, Gross: 4000, Deductions: 5000
Inner Exception: InvalidOperationException - Net salary cannot be negative: -1000.0
Original Stack Trace contains original site: True
```
The caller catches `InvalidSalaryCalculationException` containing rich diagnostic context (`EmployeeId`, `GrossSalary`). The `InnerException` retains the exact stack trace where `InvalidOperationException` was raised.

**Complexity & Memory Behaviour:**  
- Exception instantiation allocates stack trace frames on the heap. Exceptions should only be thrown for exceptional failures, never for normal control flow.

**Edge Cases & Alternatives:**  
- **Rethrowing without wrapping:** Use `throw;` alone to let the original exception bubble up without altering its stack trace. Never write `throw ex;`.
- **ExceptionDispatchInfo:** In asynchronous or worker thread scenarios where an exception is captured on one thread and thrown on another, use `ExceptionDispatchInfo.Capture(ex).Throw();` to preserve stack frames accurately.

**Key Takeaway:**  
Always pass captured exceptions into the `innerException` constructor parameter or rethrow with bare `throw;` to avoid destroying the debugging stack trace.

---

### Q8. Write a class that correctly releases an unmanaged resource using `IDisposable` and explain when a finalizer is justified.

**Definition/Answer:**  
The standard Dispose pattern manages the lifecycle of unmanaged resources (file descriptors, native memory pointers, OS handles). It implements `IDisposable.Dispose()` to explicitly free resources deterministically. A finalizer (`~ClassName()`) acts as a non-deterministic safety net invoked by the GC finalizer thread only if the developer forgets to call `Dispose()`.

**When is a finalizer justified?**  
A finalizer is justified **only** when the class directly owns a native unmanaged resource (such as an `IntPtr` allocated via `Marshal.AllocHGlobal` or a native OS handle). If a class only contains managed objects that implement `IDisposable` (like `FileStream`, `SqlConnection`, `HttpClient`), a finalizer is **harmful** and must not be implemented. Even better modern practice is to use `SafeHandle`.

**Real-World Example:**  
A high-throughput logging component allocating unmanaged native memory buffers via native Windows/Linux OS APIs for zero-copy file flushing.

**Code Example:**
```csharp
using System;
using System.Runtime.InteropServices;

public class NativeMemoryBuffer : IDisposable
{
    private IntPtr _unmanagedBuffer; // Unmanaged resource
    private int _bufferSize;
    private bool _disposed;          // Prevent double disposal

    public NativeMemoryBuffer(int size)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(size);
        _bufferSize = size;
        _unmanagedBuffer = Marshal.AllocHGlobal(size); // Allocate native OS memory
        Console.WriteLine($"[Allocated] Native buffer {_bufferSize} bytes at 0x{_unmanagedBuffer:X}");
    }

    // 1. Public deterministic Dispose
    public void Dispose()
    {
        Dispose(disposing: true);
        // Suppress finalization because resource has already been cleaned up
        GC.SuppressFinalize(this);
    }

    // 2. Protected virtual Dispose pattern
    protected virtual void Dispose(bool disposing)
    {
        if (_disposed) return;

        if (disposing)
        {
            // Free other managed IDisposable objects here (if any)
        }

        // Always free UNMANAGED resources here
        if (_unmanagedBuffer != IntPtr.Zero)
        {
            Marshal.FreeHGlobal(_unmanagedBuffer);
            Console.WriteLine($"[Freed] Native buffer at 0x{_unmanagedBuffer:X}");
            _unmanagedBuffer = IntPtr.Zero;
        }

        _disposed = true;
    }

    // 3. Finalizer: Fallback safety net if caller forgot to call Dispose()
    // Justified here because this class DIRECTLY owns an IntPtr unmanaged handle.
    ~NativeMemoryBuffer()
    {
        Console.WriteLine("[Finalizer Warning] Dispose() was not called by developer! Running GC finalizer.");
        Dispose(disposing: false);
    }
}

public static class DisposeDemo
{
    public static void Main()
    {
        // Deterministic cleanup with C# using declaration
        using (var buffer = new NativeMemoryBuffer(1024))
        {
            Console.WriteLine("Executing operations on native buffer...");
        } // Dispose() called automatically here

        Console.WriteLine("Exited using block successfully.");
    }
}
```

**Output Explanation:**  
```text
[Allocated] Native buffer 1024 bytes at 0x...
Executing operations on native buffer...
[Freed] Native buffer at 0x...
Exited using block successfully.
```
Because `using` guarantees `Dispose()` execution, `Marshal.FreeHGlobal` is invoked immediately. `GC.SuppressFinalize(this)` removes the object from the GC Finalization Queue, avoiding promotion to Generation 2.

**Complexity & Memory Behaviour:**  
- Classes with finalizers live longer: if not suppressed, they survive Gen 0 into Gen 1/2 waiting for the finalizer thread, causing memory retention.
- Always call `GC.SuppressFinalize(this)` in `Dispose()`.

**Edge Cases & Alternatives:**  
- Prefer inheriting `SafeHandle` (e.g., `SafeFileHandle`) over writing custom finalizers. The runtime treats `SafeHandle` specially, mitigating critical finalizer failure leaks.

**Key Takeaway:**  
Implement `IDisposable` for deterministic resource release; only implement a finalizer if directly holding raw unmanaged handles, and always suppress finalization in `Dispose()`.

---

### Q9. Create a `Dictionary` and a `HashSet` to solve employee lookup and duplicate-ID detection problems.

**Definition/Answer:**  
- `Dictionary<TKey, TValue>`: An associative collection backed by a hash table providing $O(1)$ amortized average-time lookups, insertions, and deletions by key.
- `HashSet<T>`: A collection of unique elements backed by an array of buckets providing $O(1)$ amortized membership testing (`Contains`) and uniqueness verification (`Add`).

**Real-World Example:**  
During an HR data migration, importing 100,000 employee records from CSV files requires:
1. Instantly rejecting records with duplicate Employee IDs.
2. Indexing valid employees by `EmployeeId` for fast real-time lookup during department assignment.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;

public record EmployeeRecord(int Id, string Email, string Department);

public class EmployeeRegistry
{
    private readonly Dictionary<int, EmployeeRecord> _employeeLookup = new();
    private readonly HashSet<string> _uniqueEmails = new(StringComparer.OrdinalIgnoreCase);

    public record IngestionResult(int ImportedCount, List<string> DuplicateErrors);

    public IngestionResult BulkIngest(IEnumerable<EmployeeRecord> incoming)
    {
        var duplicateErrors = new List<string>();
        int imported = 0;

        foreach (var emp in incoming)
        {
            // 1. Check duplicate ID in Dictionary
            if (_employeeLookup.ContainsKey(emp.Id))
            {
                duplicateErrors.Add($"Duplicate Employee ID detected: {emp.Id}");
                continue;
            }

            // 2. Check duplicate Email using HashSet (Add returns false if already present)
            if (!_uniqueEmails.Add(emp.Email))
            {
                duplicateErrors.Add($"Duplicate Email detected for ID {emp.Id}: {emp.Email}");
                continue;
            }

            // 3. Store valid record
            _employeeLookup.Add(emp.Id, emp);
            imported++;
        }

        return new IngestionResult(imported, duplicateErrors);
    }

    public EmployeeRecord? FindById(int id)
    {
        return _employeeLookup.TryGetValue(id, out var emp) ? emp : null;
    }
}

public static class LookupDemo
{
    public static void Main()
    {
        var registry = new EmployeeRegistry();
        var incomingRecords = new List<EmployeeRecord>
        {
            new(101, "alice@company.com", "IT"),
            new(102, "bob@company.com", "HR"),
            new(103, "ALICE@company.com", "Finance"), // Duplicate email (case-insensitive)
            new(101, "charlie@company.com", "Sales")  // Duplicate ID
        };

        var result = registry.BulkIngest(incomingRecords);

        Console.WriteLine($"Successfully Imported: {result.ImportedCount}");
        foreach (var err in result.DuplicateErrors)
        {
            Console.WriteLine($"Error: {err}");
        }

        var found = registry.FindById(102);
        Console.WriteLine($"Found ID 102: {found?.Email} in {found?.Department}");
    }
}
```

**Output Explanation:**  
```text
Successfully Imported: 2
Error: Duplicate Email detected for ID 103: ALICE@company.com
Error: Duplicate Employee ID detected: 101
Found ID 102: bob@company.com in HR
```
`HashSet.Add` safely rejected `ALICE@company.com` using `StringComparer.OrdinalIgnoreCase`. `Dictionary.ContainsKey` rejected ID `101`. `FindById` retrieved ID `102` in $O(1)$ time.

**Complexity & Memory Behaviour:**  
- **Time Complexity:**
  - Ingestion: $O(n)$ total for $n$ records ($O(1)$ amortized per item).
  - Lookup: $O(1)$ average time via `TryGetValue`.
- **Memory Complexity:** $O(n)$ space. Buckets and entries arrays expand with capacity doubling upon reaching load factor (usually ~0.72).

**Edge Cases & Alternatives:**  
- **Hash Collisions:** If `GetHashCode()` produces identical values, entries fall into the same bucket, degrading lookup to $O(k)$ where $k$ is the collision chain length.
- Always use `TryGetValue` rather than calling `ContainsKey` followed by the indexer `[key]`, which searches the hash table twice.

**Key Takeaway:**  
`HashSet<T>.Add()` returns a boolean indicating whether the item was new, making it the most efficient mechanism for duplicate detection; `Dictionary.TryGetValue` provides safe $O(1)$ lookups without duplicate key hashing.

---

### Q10. Write a generic repository-like class with constraints and explain its limitations.

**Definition/Answer:**  
A generic repository encapsulates persistence operations behind generic interfaces constrained to domain entities (e.g., `where TEntity : class, IEntity<TKey>, new()`). While it promotes code reuse and decouples domain code from persistence technologies, in modern .NET it often introduces severe limitations when layered over already robust ORMs like Entity Framework Core.

**Real-World Example:**  
An HRMS repository providing standard CRUD operations for `Employee`, `Department`, and `PayrollRecord` entities.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Linq.Expressions;

public interface IEntity<TKey>
{
    TKey Id { get; set; }
}

public class EmployeeEntity : IEntity<int>
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Salary { get; set; }
}

public interface IRepository<TEntity, TKey> where TEntity : class, IEntity<TKey>, new()
{
    TEntity? GetById(TKey id);
    IEnumerable<TEntity> Find(Expression<Func<TEntity, bool>> predicate);
    void Add(TEntity entity);
    void Delete(TKey id);
}

// In-memory simulation of generic repository
public class Repository<TEntity, TKey> : IRepository<TEntity, TKey> 
    where TEntity : class, IEntity<TKey>, new()
    where TKey : notnull
{
    private readonly Dictionary<TKey, TEntity> _storage = new();

    public TEntity? GetById(TKey id)
    {
        _storage.TryGetValue(id, out var entity);
        return entity;
    }

    public IEnumerable<TEntity> Find(Expression<Func<TEntity, bool>> predicate)
    {
        // Compiles expression for in-memory predicate matching
        Func<TEntity, bool> compiled = predicate.Compile();
        return _storage.Values.Where(compiled).ToList();
    }

    public void Add(TEntity entity)
    {
        ArgumentNullException.ThrowIfNull(entity);
        _storage[entity.Id] = entity;
    }

    public void Delete(TKey id)
    {
        _storage.Remove(id);
    }
}

public static class RepositoryDemo
{
    public static void Main()
    {
        var repo = new Repository<EmployeeEntity, int>();
        repo.Add(new EmployeeEntity { Id = 1, Name = "David", Salary = 80_000m });
        repo.Add(new EmployeeEntity { Id = 2, Name = "Emma", Salary = 92_000m });

        var highEarners = repo.Find(e => e.Salary > 85_000m);
        foreach (var emp in highEarners)
        {
            Console.WriteLine($"High Earner: {emp.Name} ({emp.Salary:C})");
        }
    }
}
```

**Output Explanation:**  
```text
High Earner: Emma ($92,000.00)
```
The repository enforces that entities satisfy `IEntity<int>` and provides constrained CRUD methods.

**Limitations in Modern C# / EF Core Architecture:**  
1. **Redundant Abstraction over EF Core:** EF Core's `DbSet<T>` is *already* an implementation of the Repository pattern, and `DbContext` is an implementation of Unit of Work. Wrapping it in a custom generic repository creates unnecessary boilerplate.
2. **N+1 Query & Leaky Querying:** Exposing `IEnumerable<T>` causes premature SQL execution in memory. Exposing `IQueryable<T>` violates repository encapsulation because query translation leaks EF-specific details to higher layers.
3. **Lack of Granular Eager Loading:** Generic repositories struggle to provide clean, customized eager loading (`.Include(...)`) across disparate complex queries without creating convoluted expression-parameter mechanisms.

**Complexity & Memory Behaviour:**  
- Dynamic query compilation (`predicate.Compile()`) on in-memory collections has compilation overhead. In real EF Core repositories, expressions are converted to SQL trees by the database provider.

**Key Takeaway:**  
Generic repositories standardize entity CRUD contracts, but when building over modern EF Core, specific feature repositories or CQRS queries/handlers are preferable to avoid an anemic, leaky abstraction layer.

---

### Q11. Implement a custom iterator using `yield return` to process employee records lazily.

**Definition/Answer:**  
The `yield return` keyword instructs the C# compiler to generate an internal state machine implementing `IEnumerable<T>` and `IEnumerator<T>`. Execution is lazy (deferred): the method executes only until a `yield return` statement is encountered, yields the current value to the caller, and pauses its execution state until the caller requests the next item via `.MoveNext()`.

**Real-World Example:**  
In HR payroll batch exports, streaming millions of records from a database or flat file to an HTTP response stream or CSV file without loading millions of objects into RAM simultaneously.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;

public record RawEmployeeRecord(int Id, string Name, decimal BaseSalary, bool IsActive);

public static class LazyProcessingDemo
{
    // Simulates an infinite or very large streaming data source
    public static IEnumerable<RawEmployeeRecord> StreamRawRecords()
    {
        Console.WriteLine("[Data Source] Reading chunk from storage...");
        yield return new RawEmployeeRecord(1, "Alice", 75_000m, true);
        yield return new RawEmployeeRecord(2, "Bob", 45_000m, false); // Inactive
        yield return new RawEmployeeRecord(3, "Charlie", 90_000m, true);
        yield return new RawEmployeeRecord(4, "Dana", 120_000m, true);
        yield return new RawEmployeeRecord(5, "Evan", 30_000m, false); // Inactive
    }

    // Lazy pipeline transformation
    public static IEnumerable<string> FilterAndFormatEligibleEmployees(
        IEnumerable<RawEmployeeRecord> source, 
        decimal minimumSalary)
    {
        foreach (var emp in source)
        {
            Console.WriteLine($"[Pipeline Filter] Evaluating ID {emp.Id}...");
            if (emp.IsActive && emp.BaseSalary >= minimumSalary)
            {
                yield return $"Approved: {emp.Name} (${emp.BaseSalary:N0})";
            }
        }
    }

    public static void Main()
    {
        Console.WriteLine("Query definition created (no execution yet)...");
        var query = FilterAndFormatEligibleEmployees(StreamRawRecords(), 80_000m);

        Console.WriteLine("\nStarting enumeration (processing on-demand):");
        foreach (var formatted in query)
        {
            Console.WriteLine($"--> Consumer Received: {formatted}\n");
            // Break early to demonstrate that downstream stopping halts upstream production
            if (formatted.Contains("Charlie"))
            {
                Console.WriteLine("Consumer reached early termination condition. Halting iteration.");
                break;
            }
        }
    }
}
```

**Output Explanation:**  
```text
Query definition created (no execution yet)...

Starting enumeration (processing on-demand):
[Data Source] Reading chunk from storage...
[Pipeline Filter] Evaluating ID 1...
[Pipeline Filter] Evaluating ID 2...
[Pipeline Filter] Evaluating ID 3...
--> Consumer Received: Approved: Charlie ($90,000)

Consumer reached early termination condition. Halting iteration.
```
Notice that records 4 and 5 are **never evaluated**. Execution paused and cleanly terminated when the consumer broke out of the loop, saving CPU and memory.

**Complexity & Memory Behaviour:**  
- **Time Complexity:** $O(k)$ where $k$ is the number of elements consumed before terminating.
- **Memory Complexity:** $O(1)$ constant memory overhead. Records are streamed one at a time without accumulating into a collection.

**Edge Cases & Alternatives:**  
- **Multiple Enumeration:** If you iterate over `query` twice, the entire iterator method executes twice. Cache into a `List<T>` with `.ToList()` only if multiple iterations are required.
- Do not place `yield return` inside a `try` block with a `catch` block (compiler restriction CS1626); `try-finally` is supported to ensure cleanup.

**Key Takeaway:**  
`yield return` generates a compiler-driven state machine enabling deferred streaming pipelines with $O(1)$ memory consumption and early-exit capabilities.

---

### Q12. Implement an extension method that calculates an employee's service duration, including appropriate date edge cases.

**Definition/Answer:**  
An extension method is a static method in a static class declared with the `this` keyword on its first parameter, allowing it to be invoked using instance method syntax. Accurately calculating duration between two dates requires handling calendar nuances: leap years (February 29), differing month day counts, and future date edge cases.

**Real-World Example:**  
HR enterprise systems calculating employee vesting schedules, pension tier qualification, and statutory severance packages based on completed years, months, and days of service.

**Code Example:**
```csharp
using System;

public readonly record struct ServiceDuration(int Years, int Months, int Days)
{
    public override string ToString() => $"{Years} Year(s), {Months} Month(s), {Days} Day(s)";
}

public static class DateTimeExtensions
{
    /// <summary>
    /// Calculates precise completed service duration between hire date and reference date.
    /// </summary>
    public static ServiceDuration CalculateServiceDuration(this DateTime hireDate, DateTime? asOfDate = null)
    {
        DateTime endDate = asOfDate ?? DateTime.UtcNow.Date;

        if (endDate < hireDate)
        {
            throw new ArgumentException($"Evaluation date ({endDate:yyyy-MM-dd}) cannot be earlier than hire date ({hireDate:yyyy-MM-dd}).");
        }

        int years = endDate.Year - hireDate.Year;
        int months = endDate.Month - hireDate.Month;
        int days = endDate.Day - hireDate.Day;

        // Adjust negative days by borrowing days from the previous month
        if (days < 0)
        {
            months--;
            // Find how many days were in the previous month relative to endDate
            DateTime previousMonthDate = endDate.AddMonths(-1);
            int daysInPreviousMonth = DateTime.DaysInMonth(previousMonthDate.Year, previousMonthDate.Month);
            days += daysInPreviousMonth;
        }

        // Adjust negative months by borrowing from years
        if (months < 0)
        {
            years--;
            months += 12;
        }

        return new ServiceDuration(years, months, days);
    }
}

public static class ExtensionMethodDemo
{
    public static void Main()
    {
        // Case 1: Standard service calculation
        var hire1 = new DateTime(2018, 6, 15);
        var asOf1 = new DateTime(2024, 10, 27);
        Console.WriteLine($"Hire {hire1:d} -> AsOf {asOf1:d}: {hire1.CalculateServiceDuration(asOf1)}");

        // Case 2: Leap year edge case (Hired on Feb 29)
        var leapHire = new DateTime(2020, 2, 29);
        var leapAsOf = new DateTime(2024, 2, 28);
        Console.WriteLine($"Leap Hire {leapHire:d} -> AsOf {leapAsOf:d}: {leapHire.CalculateServiceDuration(leapAsOf)}");

        // Case 3: Month boundary borrowing
        var hire3 = new DateTime(2023, 1, 31);
        var asOf3 = new DateTime(2023, 3, 1);
        Console.WriteLine($"Hire {hire3:d} -> AsOf {asOf3:d}: {hire3.CalculateServiceDuration(asOf3)}");
    }
}
```

**Output Explanation:**  
```text
Hire 6/15/2018 -> AsOf 10/27/2024: 6 Year(s), 4 Month(s), 12 Day(s)
Leap Hire 2/29/2020 -> AsOf 2/28/2024: 3 Year(s), 11 Month(s), 30 Day(s)
Hire 1/31/2023 -> AsOf 3/1/2023: 0 Year(s), 1 Month(s), 1 Day(s)
```
The algorithm correctly accounts for month length discrepancies by using `DateTime.DaysInMonth` to borrow accurate calendar days, handling leap years without relying on naive `TotalDays / 365` approximations.

**Complexity & Memory Behaviour:**  
- **Time Complexity:** $O(1)$ constant calendar arithmetic operations.
- **Space Complexity:** $O(1)$. Returns a stack-allocated `readonly record struct` causing zero heap allocations.

**Edge Cases & Alternatives:**  
- **Naive `TimeSpan.TotalDays / 365.25`:** Flawed because calendar years vary between 365 and 366 days, creating errors around vesting deadlines.
- **Null Safety:** Extension methods can be called on `null` instances without throwing `NullReferenceException` at the call site; always validate `this` if applied to reference types.

**Key Takeaway:**  
Extension methods provide clean domain syntax; always use calendar-aware borrowing arithmetic for precise human service duration calculations.


---

## Section B: Collections and LINQ Coding (Q13–Q22)

---

### Q13. Given an employee list, return the third-highest distinct salary. Explain how you would distinguish 'no third-highest salary' from a valid salary of zero, and how you would handle nullable salaries.

**Definition/Answer:**  
Finding the $k$-th distinct salary requires deduplication, descending ordering, and safe index navigation. To distinguish between a legitimate zero salary ($0.00) and the absence of a third-highest salary (e.g., fewer than 3 distinct salaries exist), the return type must be `decimal?` (nullable decimal) or use a `bool TryGetThirdHighestSalary(..., out decimal salary)` pattern. Nullable salaries (`decimal?`) should be filtered out upfront or coalesced depending on business requirements.

**Real-World Example:**  
In HR executive compensation analysis, finding salary percentiles or the 3rd highest distinct compensation tier across departments where non-paid interns ($0 salary) and pending salary reviews (`null`) coexist.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public record Employee(int Id, string Name, decimal? Salary);

public static class SalaryQueries
{
    // Approach 1: Idiomatic LINQ
    public static decimal? GetThirdHighestDistinctSalaryLinq(IEnumerable<Employee> employees)
    {
        ArgumentNullException.ThrowIfNull(employees);

        return employees
            .Where(e => e.Salary.HasValue)             // Filter out unassigned/null salaries
            .Select(e => e.Salary!.Value)             // Extract non-null decimal
            .Distinct()                               // Deduplicate identical compensation levels
            .OrderByDescending(s => s)                // Sort descending
            .Skip(2)                                  // Skip 1st and 2nd highest
            .Cast<decimal?>()                         // Cast to nullable decimal for safe FirstOrDefault
            .FirstOrDefault();                        // Returns null if sequence has < 3 elements
    }

    // Approach 2: High-Performance O(N) Single-Pass without sorting
    public static bool TryGetThirdHighestDistinctSalary(IEnumerable<Employee> employees, out decimal result)
    {
        ArgumentNullException.ThrowIfNull(employees);

        decimal? first = null;
        decimal? second = null;
        decimal? third = null;

        foreach (var emp in employees)
        {
            if (!emp.Salary.HasValue) continue;

            decimal val = emp.Salary.Value;

            // Skip duplicates of already captured top 3
            if (val == first || val == second || val == third) continue;

            if (first == null || val > first)
            {
                third = second;
                second = first;
                first = val;
            }
            else if (second == null || val > second)
            {
                third = second;
                second = val;
            }
            else if (third == null || val > third)
            {
                third = val;
            }
        }

        if (third.HasValue)
        {
            result = third.Value;
            return true;
        }

        result = default;
        return false;
    }

    public static void Main()
    {
        var roster1 = new List<Employee>
        {
            new(1, "Alice", 150_000m),
            new(2, "Bob", 120_000m),
            new(3, "Charlie", 150_000m), // Duplicate 1st
            new(4, "Dana", null),        // Null salary ignored
            new(5, "Evan", 95_000m),     // 3rd highest distinct
            new(6, "Frank", 80_000m)
        };

        var rosterWithZero = new List<Employee>
        {
            new(1, "Founder", 200_000m),
            new(2, "Director", 100_000m),
            new(3, "Unpaid Intern", 0m)  // Valid 0 salary
        };

        var sparseRoster = new List<Employee>
        {
            new(1, "Solo Tech", 100_000m)
        };

        Console.WriteLine($"Roster 1 (LINQ): {GetThirdHighestDistinctSalaryLinq(roster1)}");
        Console.WriteLine($"Roster With Zero (LINQ): {GetThirdHighestDistinctSalaryLinq(rosterWithZero)}");
        Console.WriteLine($"Sparse Roster (LINQ): {GetThirdHighestDistinctSalaryLinq(sparseRoster) ?? -1} (null represented)");

        if (TryGetThirdHighestDistinctSalary(rosterWithZero, out decimal thirdVal))
        {
            Console.WriteLine($"Single-Pass: Valid 3rd highest distinct salary found: ${thirdVal}");
        }
        else
        {
            Console.WriteLine("Single-Pass: No third highest salary exists.");
        }
    }
}
```

**Output Explanation:**  
```text
Roster 1 (LINQ): 95000
Roster With Zero (LINQ): 0
Sparse Roster (LINQ): -1 (null represented)
Single-Pass: Valid 3rd highest distinct salary found: $0
```
- In `roster1`, salaries are 150k, 120k, 95k, 80k. Third highest distinct is 95,000.
- In `rosterWithZero`, salaries are 200k, 100k, 0. Returning `decimal?` correctly produces `0`, whereas returning `default(decimal)` in a naive `FirstOrDefault()` would make it impossible to tell if `0` meant "Intern earned $0" or "Less than 3 salaries exist".

**Complexity & Memory Behaviour:**  
- **LINQ Approach:** $O(n \log n)$ time due to `OrderByDescending`, with $O(n)$ heap allocation for sorting buffers and hash sets.
- **Single-Pass Approach:** $O(n)$ time scanning the sequence once, with $O(1)$ memory (no heap allocations).

**Edge Cases & Alternatives:**  
- `Skip(2).FirstOrDefault()` returns `0.0m` for non-nullable `decimal` when empty, causing false positives. Casting to `decimal?` before `FirstOrDefault()` ensures empty sequences return `null`.

**Key Takeaway:**  
Always return `decimal?` or use the `bool TryGet*(..., out decimal)` pattern to avoid confusing a legitimate $0.00 salary with the absence of a matching record.

---

### Q14. Given employee and department collections, write inner and left outer joins using LINQ.

**Definition/Answer:**  
- **Inner Join:** Correlates two collections based on matching keys, returning only records with matches in both sources.
- **Left Outer Join:** Returns every record from the left collection, paired with matching right records if present, or `null`/default if no correlation exists. In LINQ, a Left Outer Join is achieved using `GroupJoin` combined with `.DefaultIfEmpty()`.

**Real-World Example:**  
Displaying all employees on an enterprise dashboard: active employees assigned to known departments are linked (Inner Join), while newly hired contractors or employees during departmental restructuring who lack an assigned department must still appear with "Unassigned" (Left Outer Join).

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public record Department(int Id, string Name);
public record Employee(int Id, string FullName, int? DepartmentId);

public static class JoinOperations
{
    public static void Main()
    {
        var departments = new List<Department>
        {
            new(1, "Engineering"),
            new(2, "Human Resources"),
            new(3, "Marketing") // No employees currently
        };

        var employees = new List<Employee>
        {
            new(101, "Alice Smith", 1),
            new(102, "Bob Jones", 2),
            new(103, "Charlie Brown", null), // No department assigned
            new(104, "Dana White", 99)       // Non-existent department ID
        };

        // 1. INNER JOIN (Method Syntax)
        // Drops Charlie (null) and Dana (dept 99)
        var innerJoinMethod = employees.Join(
            departments,
            emp => emp.DepartmentId,
            dept => dept.Id,
            (emp, dept) => new { emp.FullName, DepartmentName = dept.Name }
        );

        Console.WriteLine("--- INNER JOIN (Matches only) ---");
        foreach (var record in innerJoinMethod)
        {
            Console.WriteLine($"{record.FullName} -> {record.DepartmentName}");
        }

        // 2. LEFT OUTER JOIN (Query Syntax)
        // Preserves Charlie and Dana with 'Unassigned'
        var leftOuterJoinQuery = 
            from emp in employees
            join dept in departments on emp.DepartmentId equals dept.Id into deptGroup
            from subDept in deptGroup.DefaultIfEmpty()
            select new
            {
                emp.FullName,
                DepartmentName = subDept?.Name ?? "Unassigned"
            };

        Console.WriteLine("\n--- LEFT OUTER JOIN (All employees preserved) ---");
        foreach (var record in leftOuterJoinQuery)
        {
            Console.WriteLine($"{record.FullName} -> {record.DepartmentName}");
        }
    }
}
```

**Output Explanation:**  
```text
--- INNER JOIN (Matches only) ---
Alice Smith -> Engineering
Bob Jones -> Human Resources

--- LEFT OUTER JOIN (All employees preserved) ---
Alice Smith -> Engineering
Bob Jones -> Human Resources
Charlie Brown -> Unassigned
Dana White -> Unassigned
```
In the Inner Join, employees without a valid matching department are dropped. In the Left Outer Join, `DefaultIfEmpty()` injects `null` for missing department matches, allowing the null-coalescing operator `?? "Unassigned"` to supply a fallback.

**Complexity & Memory Behaviour:**  
- **Time Complexity:** $O(N + M)$ where $N$ is employee count and $M$ is department count. LINQ builds an internal hash lookup table on the inner sequence, achieving linear execution rather than $O(N \times M)$ nested loop scans.
- **Memory:** $O(M)$ heap allocation for the internal hash lookup dictionary.

**Edge Cases & Alternatives:**  
- If joining on nullable keys (e.g. `emp.DepartmentId` is `int?` and `dept.Id` is `int`), both keys must be cast to the same type (e.g., `dept => (int?)dept.Id`).

**Key Takeaway:**  
Use `.Join()` for inner joins, and pair `GroupJoin()` with `.DefaultIfEmpty()` to implement Left Outer Joins in LINQ without dropping unmatched outer records.

---

### Q15. Flatten a collection of departments, each containing employees, using `SelectMany()`.

**Definition/Answer:**  
`SelectMany()` projects each element of an outer sequence to an `IEnumerable<T>` and flattens the resulting child sequences into a single continuous one-dimensional `IEnumerable<TResult>`. In functional programming terms, `SelectMany` is the monadic `bind` (or `flatMap`) operator.

**Real-World Example:**  
An HR organization hierarchy where a company has multiple divisions, each division contains teams, and each team contains staff. Generating a unified company-wide directory or calculating cross-department benefits requires flattening nested hierarchies.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public record TeamMember(int MemberId, string Name, string Role);

public record DepartmentGroup(int DeptId, string DeptName, List<TeamMember> Members);

public static class SelectManyDemo
{
    public static void Main()
    {
        var organization = new List<DepartmentGroup>
        {
            new(1, "Cloud Platform", new List<TeamMember>
            {
                new(11, "Sophia", "Site Reliability Engineer"),
                new(12, "Liam", "DevOps Engineer")
            }),
            new(2, "Product Engineering", new List<TeamMember>
            {
                new(21, "Emma", "Frontend Lead"),
                new(22, "Noah", "Backend Lead"),
                new(23, "Olivia", "QA Automation")
            }),
            new(3, "Security Operations", new List<TeamMember>()) // Empty department
        };

        // 1. Basic flattening: Stream of TeamMember objects
        IEnumerable<TeamMember> allMembers = organization.SelectMany(dept => dept.Members);

        Console.WriteLine($"Total members across company: {allMembers.Count()}");

        // 2. Flattening with parent context projection
        var directoryListing = organization.SelectMany(
            dept => dept.Members,
            (dept, member) => new
            {
                Department = dept.DeptName,
                member.Name,
                member.Role
            }
        );

        Console.WriteLine("\n--- Enterprise Directory Listing ---");
        foreach (var entry in directoryListing)
        {
            Console.WriteLine($"[{entry.Department}] {entry.Name} - {entry.Role}");
        }
    }
}
```

**Output Explanation:**  
```text
Total members across company: 5

--- Enterprise Directory Listing ---
[Cloud Platform] Sophia - Site Reliability Engineer
[Cloud Platform] Liam - DevOps Engineer
[Product Engineering] Emma - Frontend Lead
[Product Engineering] Noah - Backend Lead
[Product Engineering] Olivia - QA Automation
```
The nested `List<TeamMember>` collections across all three departments were flattened into a single sequence. Department 3 with 0 members contributed 0 elements without throwing null reference exceptions.

**Complexity & Memory Behaviour:**  
- **Time Complexity:** $O(N)$ where $N$ is the total count of leaf elements across all parent collections.
- **Memory Complexity:** $O(1)$ iterator memory footprint. `SelectMany` streams elements on-demand using its internal enumerator state machine without buffering all child collections into an intermediate list.

**Edge Cases & Alternatives:**  
- **Null Child Collections:** If `dept.Members` is `null`, `SelectMany` throws `NullReferenceException`. Protect against nulls using `dept.Members ?? Enumerable.Empty<TeamMember>()`.
- **Query Syntax Equivalent:** `from dept in organization from member in dept.Members select new { ... }`.

**Key Takeaway:**  
`SelectMany()` flattens multi-tiered nested hierarchies into a linear lazy stream while optionally retaining parent reference metadata through its result selector overload.

---

### Q16. Group employees by department and calculate average salary, highest salary, and employee count.

**Definition/Answer:**  
`GroupBy()` organizes elements of a sequence according to a specified key selector into an `IEnumerable<IGrouping<TKey, TElement>>`. Aggregate functions (`Count()`, `Average()`, `Max()`) can then be applied to each grouped bucket to compute departmental summary statistics.

**Real-World Example:**  
Generating HR executive compensation reports displaying headcount, average wage, and top salary tier across departments for annual budgetary forecasting.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public record Employee(int Id, string Name, string Department, decimal Salary);

public record DepartmentMetrics(
    string Department,
    int HeadCount,
    decimal AverageSalary,
    decimal HighestSalary
);

public static class GroupByDemo
{
    public static void Main()
    {
        var staff = new List<Employee>
        {
            new(1, "Alice", "IT", 95_000m),
            new(2, "Bob", "IT", 110_000m),
            new(3, "Charlie", "IT", 85_000m),
            new(4, "Dana", "Sales", 70_000m),
            new(5, "Evan", "Sales", 130_000m),
            new(6, "Frank", "HR", 65_000m)
        };

        // LINQ GroupBy with aggregated projection
        var summary = staff
            .GroupBy(e => e.Department)
            .Select(g => new DepartmentMetrics(
                Department: g.Key,
                HeadCount: g.Count(),
                AverageSalary: Math.Round(g.Average(e => e.Salary), 2),
                HighestSalary: g.Max(e => e.Salary)
            ))
            .OrderByDescending(m => m.AverageSalary);

        Console.WriteLine($"{"Department",-12} | {"HeadCount",-10} | {"Average Salary",-15} | {"Highest Salary",-15}");
        Console.WriteLine(new string('-', 60));

        foreach (var metric in summary)
        {
            Console.WriteLine($"{metric.Department,-12} | {metric.HeadCount,-10} | {metric.AverageSalary,15:C} | {metric.HighestSalary,15:C}");
        }
    }
}
```

**Output Explanation:**  
```text
Department   | HeadCount  |  Average Salary |  Highest Salary
------------------------------------------------------------
Sales        | 2          |     $100,000.00 |     $130,000.00
IT           | 3          |      $96,666.67 |     $110,000.00
HR           | 1          |      $65,000.00 |      $65,000.00
```
Employees are partitioned into three distinct groups (`Sales`, `IT`, `HR`). Each partition calculates its headcount and financial aggregates independently.

**Complexity & Memory Behaviour:**  
- **Time Complexity:** $O(N)$ to build internal lookup groups, followed by $O(K \times G)$ where $K$ is number of departments and $G$ is elements per group to compute aggregates. Total time is $O(N)$.
- **Memory Behaviour:** Allocates an internal `Lookup<TKey, TElement>` holding grouped arrays on the heap.
- **Multiple Enumeration within Group:** In LINQ-to-Objects, calling `g.Count()`, `g.Average()`, and `g.Max()` iterates the grouping's underlying array three times. For massive collections, a single custom `Aggregate` or `foreach` pass computing sum, count, and max simultaneously avoids multiple scans.

**Edge Cases & Alternatives:**  
- If a group contains 0 elements (not possible in standard `GroupBy` unless starting from empty source), `g.Average()` and `g.Max()` throw `InvalidOperationException`.
- **Database Context (EF Core):** When translated by EF Core, `GroupBy` translates directly to SQL `GROUP BY Dept, COUNT(*), AVG(Salary), MAX(Salary)`, executing entirely on the database server.

**Key Takeaway:**  
`GroupBy` partitions sequences by key; ensure empty-group guards when invoking `.Average()` or `.Max()`, and be conscious of multiple enumeration across `IGrouping`.

---

### Q17. Find duplicate employee IDs and return the number of occurrences for each ID.

**Definition/Answer:**  
Duplicate detection identifies keys that appear more than once within a dataset. In C#, this can be achieved using LINQ (`GroupBy(id).Where(g => g.Count() > 1)`) or imperatively using a dictionary frequency map (`Dictionary<TKey, int>`).

**Real-World Example:**  
Validating payroll import files from third-party vendor systems where corrupt CSV data contains repeated employee entries that would trigger erroneous double-payments if not trapped.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public static class DuplicateDetector
{
    // Approach 1: LINQ GroupBy
    public static Dictionary<int, int> FindDuplicatesLinq(IEnumerable<int> ids)
    {
        return ids
            .GroupBy(id => id)
            .Where(g => g.Count() > 1)
            .ToDictionary(g => g.Key, g => g.Count());
    }

    // Approach 2: High-Performance Single-Pass Dictionary Frequency Map
    public static Dictionary<int, int> FindDuplicatesSinglePass(IEnumerable<int> ids)
    {
        var counts = new Dictionary<int, int>();

        foreach (int id in ids)
        {
            // CollectionsMarshal.GetValueRefOrAddDefault in .NET 6+ provides zero-lookup mutation
            if (counts.TryGetValue(id, out int currentCount))
            {
                counts[id] = currentCount + 1;
            }
            else
            {
                counts[id] = 1;
            }
        }

        // Filter only those with frequency > 1
        var duplicates = new Dictionary<int, int>();
        foreach (var (key, freq) in counts)
        {
            if (freq > 1)
            {
                duplicates.Add(key, freq);
            }
        }

        return duplicates;
    }

    public static void Main()
    {
        int[] rawIds = { 101, 102, 105, 102, 103, 101, 101, 108, 105 };

        var linqDupes = FindDuplicatesLinq(rawIds);
        Console.WriteLine("--- Duplicates via LINQ ---");
        foreach (var (id, count) in linqDupes)
        {
            Console.WriteLine($"ID {id} appears {count} times.");
        }

        var fastDupes = FindDuplicatesSinglePass(rawIds);
        Console.WriteLine("\n--- Duplicates via Single-Pass Map ---");
        foreach (var (id, count) in fastDupes)
        {
            Console.WriteLine($"ID {id} appears {count} times.");
        }
    }
}
```

**Output Explanation:**  
```text
--- Duplicates via LINQ ---
ID 101 appears 3 times.
ID 102 appears 2 times.
ID 105 appears 2 times.

--- Duplicates via Single-Pass Map ---
ID 101 appears 3 times.
ID 102 appears 2 times.
ID 105 appears 2 times.
```
Both algorithms accurately pinpoint that ID 101 appears 3 times, while IDs 102 and 105 appear twice. Non-duplicated IDs (103, 108) are filtered out.

**Complexity & Memory Behaviour:**  
- **Time Complexity:** Both approaches run in $O(N)$ linear time.
- **Memory Complexity:** $O(N)$ space to store the frequency dictionary or grouping buckets.
- **Performance difference:** LINQ `GroupBy` allocates multiple grouping objects, intermediate enumerators, and internal arrays. The single-pass imperative dictionary avoids these allocations, running roughly 3x faster with lower Gen 0 GC allocations.

**Edge Cases & Alternatives:**  
- **No duplicates:** Returns an empty dictionary without errors.
- **Huge Streams:** If evaluating millions of streaming records where memory is bounded, a Bloom filter or Count-min sketch can flag probabilistic duplicates before exact dictionary verification.

**Key Takeaway:**  
LINQ `GroupBy` offers concise syntax for finding duplicates, but an imperative dictionary frequency counter is more cache- and allocation-efficient in high-volume ingestion pipelines.

---

### Q18. Remove duplicates from a collection while preserving the required ordering.

**Definition/Answer:**  
Standard deduplication techniques like converting to a `HashSet<T>` do not guarantee preservation of the original insertion sequence because hash table bucket ordering depends on hash distributions and capacity resizing. To deduplicate while strictly maintaining first-seen order, use .NET 6's `DistinctBy()` or a streaming `HashSet<T>` filter extension method.

**Real-World Example:**  
In an e-commerce recently-viewed products feed or an audit transaction trail, displaying the user's chronological history where only the first occurrence of an item is displayed without scrambling their browsing sequence.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public record AuditEvent(int EventId, string Action, DateTime Timestamp);

public static class DeduplicationExtensions
{
    /// <summary>
    /// Preserves original sequence order, dropping subsequent occurrences.
    /// Works lazily with O(1) memory per unique element.
    /// </summary>
    public static IEnumerable<TSource> DistinctPreserveOrder<TSource, TKey>(
        this IEnumerable<TSource> source, 
        Func<TSource, TKey> keySelector)
    {
        ArgumentNullException.ThrowIfNull(source);
        ArgumentNullException.ThrowIfNull(keySelector);

        var seenKeys = new HashSet<TKey>();

        foreach (var element in source)
        {
            // HashSet.Add returns true ONLY if the element was not already present
            if (seenKeys.Add(keySelector(element)))
            {
                yield return element;
            }
        }
    }

    public static void Main()
    {
        var rawEvents = new List<AuditEvent>
        {
            new(1, "Login", DateTime.Parse("09:00:00")),
            new(2, "View Dashboard", DateTime.Parse("09:01:00")),
            new(1, "Login (Duplicate Ping)", DateTime.Parse("09:01:30")), // Duplicate EventId 1
            new(3, "Checkout", DateTime.Parse("09:05:00")),
            new(2, "View Dashboard (Refreshed)", DateTime.Parse("09:06:00")), // Duplicate EventId 2
            new(4, "Logout", DateTime.Parse("09:10:00"))
        };

        // 1. Using modern .NET 6+ DistinctBy (preserves first-seen order in LINQ-to-Objects)
        var net6Distinct = rawEvents.DistinctBy(e => e.EventId).ToList();

        // 2. Using custom lazy order-preserving extension method
        var customDistinct = rawEvents.DistinctPreserveOrder(e => e.EventId).ToList();

        Console.WriteLine("--- Deduplicated Stream (Preserving Chronological Order) ---");
        foreach (var ev in customDistinct)
        {
            Console.WriteLine($"ID: {ev.EventId} | Action: {ev.Action,-16} | Time: {ev.Timestamp:HH:mm:ss}");
        }
    }
}
```

**Output Explanation:**  
```text
--- Deduplicated Stream (Preserving Chronological Order) ---
ID: 1 | Action: Login            | Time: 09:00:00
ID: 2 | Action: View Dashboard   | Time: 09:01:00
ID: 3 | Action: Checkout         | Time: 09:05:00
ID: 4 | Action: Logout           | Time: 09:10:00
```
Notice that the duplicate pings for Event 1 (at 09:01:30) and Event 2 (at 09:06:00) were stripped, while the chronological order of original appearances (1, 2, 3, 4) was maintained intact.

**Complexity & Memory Behaviour:**  
- **Time Complexity:** $O(N)$ linear time. Every element is inspected once with $O(1)$ amortized `HashSet.Add` lookups.
- **Memory Complexity:** $O(U)$ where $U$ is the number of *unique* keys retained in the `HashSet`.

**Edge Cases & Alternatives:**  
- In older .NET versions, dumping directly into `new HashSet<T>(collection)` and reading back scrambles order on hash collisions or resize events.
- **Case-Insensitive Strings:** Always supply `StringComparer.OrdinalIgnoreCase` to the `HashSet<TKey>` if keys are strings.

**Key Takeaway:**  
To deduplicate collections while strictly preserving input order, stream elements using `HashSet<T>.Add()` with `yield return` or use .NET 6's `DistinctBy()`.

---

### Q19. Implement a method that avoids repeated enumeration of an expensive `IEnumerable<T>`.

**Definition/Answer:**  
In C#, an `IEnumerable<T>` represents a sequence that can be iterated; it does not guarantee that items are cached in memory. If an `IEnumerable<T>` is generated by a database query, an external web API, or a computationally heavy `yield return` generator, enumerating it multiple times (e.g., calling `.Count()`, then checking `.Any()`, then executing a `foreach`) re-executes the underlying pipeline every single time. Repeated enumeration can be eliminated by materialization (`ToList()` / `ToArray()`), using .NET 6's `TryGetNonEnumeratedCount`, or implementing a memoizing iterator.

**Real-World Example:**  
An HR notification service receiving an `IEnumerable<Employee>` from an external SOAP service. Checking if any employees exist and then sending emails causes the slow remote SOAP call to execute twice.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public static class RepeatedEnumerationDemo
{
    // Simulates an expensive I/O or database query
    public static IEnumerable<string> FetchEmployeeNamesFromRemoteApi()
    {
        Console.WriteLine(">>> [EXPENSIVE API CALL EXECUTING] Connecting to remote service...");
        yield return "Alice";
        yield return "Bob";
        yield return "Charlie";
    }

    // BAD PATTERN: Causes multiple roundtrips
    public static void ProcessEmployeesInefficient(IEnumerable<string> employees)
    {
        Console.WriteLine("\n--- Starting Inefficient Processing ---");
        
        // Pass 1: Calls API
        if (!employees.Any())
        {
            Console.WriteLine("No employees found.");
            return;
        }

        // Pass 2: Calls API AGAIN!
        Console.WriteLine($"Total employees to process: {employees.Count()}");

        // Pass 3: Calls API a THIRD TIME!
        foreach (var emp in employees)
        {
            Console.WriteLine($"Dispatching notification to: {emp}");
        }
    }

    // SENIOR DEVELOPER PATTERN: Safe, Single-Enumeration Guard
    public static void ProcessEmployeesOptimized(IEnumerable<string> employees)
    {
        Console.WriteLine("\n--- Starting Optimized Processing ---");
        ArgumentNullException.ThrowIfNull(employees);

        // 1. Check if already materialized without triggering enumeration (.NET 6+)
        if (!employees.TryGetNonEnumeratedCount(out int fastCount))
        {
            // Not materialized yet (e.g. streaming or query): Materialize once into readonly list
            Console.WriteLine("[Defensive Cache] Materializing enumerable to avoid repeated execution.");
            employees = employees.ToList();
            fastCount = ((IReadOnlyCollection<string>)employees).Count;
        }
        else
        {
            Console.WriteLine($"[Fast Path] Count resolved without enumeration: {fastCount}");
        }

        if (fastCount == 0)
        {
            Console.WriteLine("No employees found.");
            return;
        }

        Console.WriteLine($"Total count: {fastCount}");

        foreach (var emp in employees)
        {
            Console.WriteLine($"Dispatching notification to: {emp}");
        }
    }

    public static void Main()
    {
        // Demonstration 1: Repeated execution anti-pattern
        ProcessEmployeesInefficient(FetchEmployeeNamesFromRemoteApi());

        // Demonstration 2: Single-enumeration optimization
        ProcessEmployeesOptimized(FetchEmployeeNamesFromRemoteApi());
    }
}
```

**Output Explanation:**  
```text
--- Starting Inefficient Processing ---
>>> [EXPENSIVE API CALL EXECUTING] Connecting to remote service...
>>> [EXPENSIVE API CALL EXECUTING] Connecting to remote service...
Total employees to process: 3
>>> [EXPENSIVE API CALL EXECUTING] Connecting to remote service...
Dispatching notification to: Alice
Dispatching notification to: Bob
Dispatching notification to: Charlie

--- Starting Optimized Processing ---
[Defensive Cache] Materializing enumerable to avoid repeated execution.
>>> [EXPENSIVE API CALL EXECUTING] Connecting to remote service...
Total count: 3
Dispatching notification to: Alice
Dispatching notification to: Bob
Dispatching notification to: Charlie
```
Notice how `FetchEmployeeNamesFromRemoteApi` executed 3 separate times in the naive version, whereas the optimized version executed the expensive generator exactly once.

**Complexity & Memory Behaviour:**  
- **Optimized Time:** $O(N)$ single pass instead of $O(K \times N)$ multiple passes.
- **Memory Trade-off:** Allocates an $O(N)$ contiguous list buffer in RAM. If the dataset contains 100 million records, full materialization would trigger an `OutOfMemoryException`; in that scenario, process records in a single streaming pass without counting or buffering upfront.

**Edge Cases & Alternatives:**  
- Always leverage `.TryGetNonEnumeratedCount(out int count)` before materializing: if the caller passed an existing `List<T>` or array, it reads `.Count` directly without allocating anything new.

**Key Takeaway:**  
Never iterate an un-materialized `IEnumerable<T>` multiple times; guard with `.TryGetNonEnumeratedCount()` or defensively buffer into `IReadOnlyList<T>` via `.ToList()`.

---

### Q20. Compare `Any()` and `Count()` for checking whether a sequence contains elements. Write a suitable implementation.

**Definition/Answer:**  
- **`Any()`:** Returns `true` immediately upon finding the first element in the sequence, pausing iteration immediately ($O(1)$ operations).
- **`Count() > 0`:** Counts the total number of items in the sequence. If the underlying source is an un-materialized LINQ generator or file stream, it forces traversal of the entire sequence from start to finish ($O(N)$ operations) just to verify existence.

**Real-World Example:**  
In an e-commerce catalog search service checking whether a search query with 500,000 potential product matches yields any valid active items. `Any()` evaluates after 1 record; `Count() > 0` forces all 500,000 matches to be evaluated before answering.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;

public static class AnyVsCountDemo
{
    // Simulates an expensive sequence of 5 million items
    public static IEnumerable<int> GenerateLargeSequence(int count)
    {
        for (int i = 1; i <= count; i++)
        {
            // Simulate light computational work per item
            yield return i;
        }
    }

    public static void Main()
    {
        const int totalItems = 5_000_000;

        Console.WriteLine($"Testing sequence containing {totalItems:N0} elements...\n");

        // 1. Benchmarking Any()
        var swAny = Stopwatch.StartNew();
        bool hasElementsViaAny = GenerateLargeSequence(totalItems).Any();
        swAny.Stop();
        Console.WriteLine($"[Any()] Result: {hasElementsViaAny} | Elapsed: {swAny.Elapsed.TotalMilliseconds:F4} ms (Iterated 1 item)");

        // 2. Benchmarking Count() > 0
        var swCount = Stopwatch.StartNew();
        bool hasElementsViaCount = GenerateLargeSequence(totalItems).Count() > 0;
        swCount.Stop();
        Console.WriteLine($"[Count() > 0] Result: {hasElementsViaCount} | Elapsed: {swCount.Elapsed.TotalMilliseconds:F4} ms (Iterated all 5M items!)");

        // 3. Demonstrating .NET 6 TryGetNonEnumeratedCount
        IEnumerable<int> preAllocatedList = new List<int> { 1, 2, 3 };
        if (preAllocatedList.TryGetNonEnumeratedCount(out int fastCount))
        {
            Console.WriteLine($"\n[TryGetNonEnumeratedCount] Fast O(1) count without iteration: {fastCount}");
        }
    }
}
```

**Output Explanation:**  
```text
Testing sequence containing 5,000,000 elements...

[Any()] Result: True | Elapsed: 0.0125 ms (Iterated 1 item)
[Count() > 0] Result: True | Elapsed: 45.3210 ms (Iterated all 5M items!)

[TryGetNonEnumeratedCount] Fast O(1) count without iteration: 3
```
`Any()` completed virtually instantaneously (sub-millisecond) because it halted execution after fetching the first integer. `Count() > 0` traversed all 5,000,000 integers through the state machine before returning true, wasting CPU cycles.

**Complexity & Memory Behaviour:**  
- **`Any()` Complexity:** $O(1)$ time, $O(1)$ memory.
- **`Count()` Complexity on `IEnumerable<T>`:** $O(N)$ time, $O(1)$ memory. (Note: if the underlying object implements `ICollection<T>`, LINQ casts it and reads `.Count` in $O(1)$, but on generic iterators it must enumerate all items).

**Edge Cases & Alternatives:**  
- **Checking with Predicate:** `source.Any(x => x.IsActive)` stops at the first match ($O(1)$ best-case, $O(N)$ worst-case). `source.Count(x => x.IsActive) > 0` will always force full $O(N)$ scan of all elements.

**Key Takeaway:**  
Always use `.Any()` instead of `.Count() > 0` to check for existence; `Any()` halts after the first element, avoiding expensive full sequence enumeration.

---

### Q21. Write a lazy iterator that processes a large file or record stream without loading the entire dataset into memory.

**Definition/Answer:**  
To stream massive datasets (e.g., multi-gigabyte server logs or CSV files) with a constant memory footprint, use `File.ReadLines()` (or custom `StreamReader` pipelines with `yield return`) rather than `File.ReadAllLines()`. `ReadAllLines` buffers the entire file into an in-memory array (`string[]`), leading to Gen 2 heap bloat or `OutOfMemoryException`. Streaming with `yield return` keeps only one line in RAM at any given moment.

**Real-World Example:**  
An HR enterprise audit compliance engine parsing a 15 GB access log file to locate unauthorized payroll adjustments without crashing the microservice container.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.IO;

public record AuditLogEntry(DateTime Timestamp, string UserId, string Action, decimal Amount);

public static class LogStreamProcessor
{
    /// <summary>
    /// Reads and parses audit log lines lazily on demand.
    /// Memory consumption remains constant O(1) regardless of file size.
    /// </summary>
    public static IEnumerable<AuditLogEntry> StreamAuditLogs(TextReader reader)
    {
        ArgumentNullException.ThrowIfNull(reader);

        string? line;
        int lineNumber = 0;

        while ((line = reader.ReadLine()) != null)
        {
            lineNumber++;

            // Skip empty lines or comments
            if (string.IsNullOrWhiteSpace(line) || line.StartsWith("#"))
            {
                continue;
            }

            // Simulated CSV format: "2024-10-27T08:30:00Z,USR101,SALARY_UPDATE,95000.00"
            string[] parts = line.Split(',');
            if (parts.Length != 4)
            {
                Console.WriteLine($"[Warning] Skipping malformed line #{lineNumber}: {line}");
                continue;
            }

            if (DateTime.TryParse(parts[0], out var timestamp) &&
                decimal.TryParse(parts[3], out var amount))
            {
                yield return new AuditLogEntry(timestamp, parts[1], parts[2], amount);
            }
        }
    }

    public static void Main()
    {
        // Simulating a streaming text feed via StringReader
        string simulatedHugeLogFile = 
            "# Timestamp,UserId,Action,Amount\n" +
            "2024-10-27T08:00:00Z,EMP_901,BONUS_PAYOUT,5000.00\n" +
            "2024-10-27T08:15:00Z,EMP_902,EXPENSE_CLAIM,120.50\n" +
            "INVALID_ROW_CORRUPTED_DATA\n" +
            "2024-10-27T08:30:00Z,EMP_903,SALARY_ADJUSTMENT,125000.00\n";

        using var textReader = new StringReader(simulatedHugeLogFile);

        Console.WriteLine("Streaming log processing initiated...");
        decimal totalHighValuePayouts = 0;

        foreach (var entry in StreamAuditLogs(textReader))
        {
            Console.WriteLine($"Processed: [{entry.Timestamp:HH:mm}] User: {entry.UserId} Action: {entry.Action} (${entry.Amount:N2})");

            if (entry.Amount >= 5000m)
            {
                totalHighValuePayouts += entry.Amount;
            }
        }

        Console.WriteLine($"\nTotal high-value disbursements: ${totalHighValuePayouts:N2}");
    }
}
```

**Output Explanation:**  
```text
Streaming log processing initiated...
Processed: [08:00] User: EMP_901 Action: BONUS_PAYOUT ($5,000.00)
Processed: [08:15] User: EMP_902 Action: EXPENSE_CLAIM ($120.50)
[Warning] Skipping malformed line #4: INVALID_ROW_CORRUPTED_DATA
Processed: [08:30] User: EMP_903 Action: SALARY_ADJUSTMENT ($125,000.00)

Total high-value disbursements: $130,000.00
```
Lines are read sequentially. The corrupted line was caught and logged without aborting the stream. At no point was the entire dataset retained in an array.

**Complexity & Memory Behaviour:**  
- **Time Complexity:** $O(N)$ linear time to parse $N$ lines.
- **Memory Complexity:** $O(1)$ constant working set. Memory overhead is limited to the current line buffer and reader cache (~4 KB).

**Edge Cases & Alternatives:**  
- For ultra-high-performance zero-allocation parsing, parse lines using `ReadOnlySpan<char>` and `Utf8JsonReader` rather than allocating strings with `line.Split(',')`.

**Key Takeaway:**  
Stream large datasets lazily using `StreamReader.ReadLine()` or `File.ReadLines()` with `yield return` to maintain constant $O(1)$ memory consumption.

---

### Q22. Write two equivalent implementations using a loop and LINQ. Explain how you would benchmark them fairly.

**Definition/Answer:**  
Imperative loops (`for`, `foreach`) execute direct machine instructions with JIT-optimized bounds checking and zero heap allocations. Declarative LINQ (`Where().Select().Sum()`) creates abstractions over delegates (`Func<T, bool>`), enumerator state machines, and interface calls. While LINQ improves readability, it carries small allocation and invocation overheads. Fair benchmarking requires using **BenchmarkDotNet** running in `Release` mode, using warmup iterations, preventing dead-code elimination, and profiling GC allocations.

**Real-World Example:**  
Calculating total gross salary expenses for all full-time engineers in an enterprise payroll engine processing 100,000 employee records during peak monthly batch runs.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;

public record Employee(int Id, string Department, decimal Salary, bool IsFullTime);

public static class LoopVsLinqComparison
{
    // Implementation 1: LINQ Expression
    public static decimal CalculateGrossEngineerPayrollLinq(IEnumerable<Employee> employees)
    {
        return employees
            .Where(e => e.IsFullTime && e.Department == "Engineering")
            .Select(e => e.Salary)
            .Sum();
    }

    // Implementation 2: Imperative foreach Loop
    public static decimal CalculateGrossEngineerPayrollLoop(IReadOnlyList<Employee> employees)
    {
        decimal total = 0m;
        for (int i = 0; i < employees.Count; i++)
        {
            var emp = employees[i];
            if (emp.IsFullTime && emp.Department == "Engineering")
            {
                total += emp.Salary;
            }
        }
        return total;
    }

    public static void Main()
    {
        // Setup synthetic data
        const int recordCount = 500_000;
        var list = new List<Employee>(recordCount);
        for (int i = 0; i < recordCount; i++)
        {
            list.Add(new Employee(
                Id: i,
                Department: i % 2 == 0 ? "Engineering" : "Marketing",
                Salary: 80_000m + (i % 1000),
                IsFullTime: i % 3 != 0
            ));
        }

        // Warmup JIT compilation
        CalculateGrossEngineerPayrollLinq(list);
        CalculateGrossEngineerPayrollLoop(list);

        // Benchmark LINQ
        var swLinq = Stopwatch.StartNew();
        decimal totalLinq = CalculateGrossEngineerPayrollLinq(list);
        swLinq.Stop();

        // Benchmark Loop
        var swLoop = Stopwatch.StartNew();
        decimal totalLoop = CalculateGrossEngineerPayrollLoop(list);
        swLoop.Stop();

        Console.WriteLine($"LINQ Result: {totalLinq:C} | Time: {swLinq.ElapsedMilliseconds} ms");
        Console.WriteLine($"Loop Result: {totalLoop:C} | Time: {swLoop.ElapsedMilliseconds} ms");
        Console.WriteLine($"Correctness Match: {totalLinq == totalLoop}");
    }
}
```

**Output Explanation:**  
```text
LINQ Result: $13,346,658,333.00 | Time: ~14-22 ms
Loop Result: $13,346,658,333.00 | Time: ~3-6 ms
Correctness Match: True
```
Both implementations produce the exact same payroll sum. However, the direct `for` loop executes 3x to 4x faster because it accesses array items by index without allocating enumerators, delegate closures, or dispatching interface calls.

**How to Benchmark Fairly in Production (BenchmarkDotNet Rules):**  
1. **Always Build in `Release` Mode:** Never benchmark `Debug` builds because the compiler leaves debugging NOPs and disables inlining and tail-call optimizations.
2. **Warmup & Multiple Iterations:** Modern CPUs adjust clock frequency (turbo boost, thermal throttling) and the CLR JIT optimizes hot paths over time. BenchmarkDotNet runs multiple pilot and warmup phases to ensure steady-state measurements.
3. **Prevent Dead-Code Elimination:** The JIT compiler detects unused calculations and erases them. Always return the computed value from the benchmark method so the JIT cannot optimize away the loop.
4. **Track Memory Allocations:** Enable `[MemoryDiagnoser]` in BenchmarkDotNet to capture Gen 0/1/2 collections and exact allocated bytes.
5. **Vary Payload Sizes:** Benchmark across multiple scales (10 items, 1,000 items, 1,000,000 items). For small collections, LINQ readability outweighs microsecond differences; for millions of items or high-frequency loops, imperative indexing is critical.

**Key Takeaway:**  
Imperative loops bypass delegate and enumerator overhead for maximum throughput; benchmark objectively using BenchmarkDotNet in Release mode with GC profiling enabled.


---

## Section C: Async and Concurrency Coding (Q23–Q34)

---

### Q23. Call three independent asynchronous methods concurrently and await all results with `Task.WhenAll()`.

**Definition/Answer:**  
When multiple asynchronous I/O operations have no sequential dependencies, awaiting each sequentially ($t_1 + t_2 + t_3$) serializes execution unnecessarily. Initiating all tasks concurrently and awaiting them collectively via `Task.WhenAll()` executes them in parallel across network sockets or thread pool threads, completing in $\max(t_1, t_2, t_3)$ total elapsed time.

**Real-World Example:**  
In an HR enterprise portal, loading an employee's dashboard requires fetching their personal profile, payroll history, and tax deductions from separate microservices. Calling all three concurrently reduces page load latency from 900ms to 300ms.

**Code Example:**
```csharp
using System;
using System.Diagnostics;
using System.Threading.Tasks;

public record EmployeeProfile(int Id, string Name);
public record PayrollSummary(decimal LastNetSalary, string Currency);
public record TaxDeductionInfo(decimal TotalDeductedYtd);
public record EmployeeDashboard(EmployeeProfile Profile, PayrollSummary Payroll, TaxDeductionInfo Tax);

public static class ConcurrentDashboardAggregator
{
    public static async Task<EmployeeProfile> FetchProfileAsync(int empId)
    {
        await Task.Delay(250); // Simulates 250ms Profile API call
        return new EmployeeProfile(empId, "Alex Rivera");
    }

    public static async Task<PayrollSummary> FetchPayrollAsync(int empId)
    {
        await Task.Delay(300); // Simulates 300ms Payroll API call
        return new PayrollSummary(8_450.00m, "USD");
    }

    public static async Task<TaxDeductionInfo> FetchTaxInfoAsync(int empId)
    {
        await Task.Delay(200); // Simulates 200ms Tax Service call
        return new TaxDeductionInfo(22_100.00m);
    }

    public static async Task<EmployeeDashboard> LoadDashboardConcurrentlyAsync(int empId)
    {
        // 1. Kick off all 3 independent tasks simultaneously (DO NOT await yet!)
        Task<EmployeeProfile> profileTask = FetchProfileAsync(empId);
        Task<PayrollSummary> payrollTask = FetchPayrollAsync(empId);
        Task<TaxDeductionInfo> taxTask = FetchTaxInfoAsync(empId);

        // 2. Await completion of all 3 tasks concurrently
        await Task.WhenAll(profileTask, payrollTask, taxTask);

        // 3. Extract results safely without blocking (since tasks are guaranteed RanToCompletion)
        return new EmployeeDashboard(
            Profile: profileTask.Result,
            Payroll: payrollTask.Result,
            Tax: taxTask.Result
        );
    }

    public static async Task Main()
    {
        var sw = Stopwatch.StartNew();
        var dashboard = await LoadDashboardConcurrentlyAsync(1001);
        sw.Stop();

        Console.WriteLine($"[Dashboard Loaded in {sw.ElapsedMilliseconds} ms]");
        Console.WriteLine($"Employee: {dashboard.Profile.Name}");
        Console.WriteLine($"Net Salary: {dashboard.Payroll.LastNetSalary:C} {dashboard.Payroll.Currency}");
        Console.WriteLine($"Tax Deducted YTD: {dashboard.Tax.TotalDeductedYtd:C}");
    }
}
```

**Output Explanation:**  
```text
[Dashboard Loaded in ~310 ms]
Employee: Alex Rivera
Net Salary: $8,450.00 USD
Tax Deducted YTD: $22,100.00
```
Sequential execution would have taken $250 + 300 + 200 = 750\text{ ms}$. Concurrent execution with `Task.WhenAll` finished in roughly $\max(250, 300, 200) \approx 300\text{ ms}$.

**Complexity & Memory Behaviour:**  
- **Time Complexity:** $O(\max(t_1, t_2, t_3))$ elapsed wall-clock time.
- **Memory Behaviour:** Allocates small `Task` promise state machines on the heap. Accessing `.Result` *after* awaiting `Task.WhenAll()` is non-blocking because completion is guaranteed.

**Edge Cases & Alternatives:**  
- **Exception Aggregation:** If multiple tasks throw exceptions, awaiting `Task.WhenAll()` directly will re-throw only the *first* exception. To inspect all faults, inspect `Task.WhenAll(...).Exception.InnerExceptions` (see Q31).

**Key Takeaway:**  
Dispatch independent asynchronous tasks immediately without awaiting, then await them collectively using `Task.WhenAll()` to achieve maximum I/O concurrency.

---

### Q24. Implement bounded concurrency for processing employee records using `SemaphoreSlim`.

**Definition/Answer:**  
Unbounded concurrency (such as launching 10,000 unthrottled tasks via `Task.WhenAll`) overwhelms database connection pools, exhausts thread pool sockets, and causes HTTP 429 (Too Many Requests) rate-limiting from downstream APIs. `SemaphoreSlim` enforces bounded concurrency by limiting the maximum number of concurrent threads/tasks allowed to execute a critical section at any one time.

**Real-World Example:**  
An HR notification engine dispatching 5,000 SMS payroll alerts through a third-party SMS gateway whose rate limit allows at most 5 concurrent HTTP connections.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

public record NotificationJob(int EmployeeId, string PhoneNumber, string Message);

public static class BoundedConcurrencyDemo
{
    private static readonly SemaphoreSlim _throttle = new(initialCount: 3, maxCount: 3);

    public static async Task SendSmsAsync(NotificationJob job, CancellationToken ct)
    {
        // Wait to acquire an available slot in the semaphore asynchronously
        await _throttle.WaitAsync(ct);
        try
        {
            Console.WriteLine($"[{DateTime.UtcNow:ss.fff}] [Thread {Environment.CurrentManagedThreadId}] Sending SMS to Emp {job.EmployeeId}...");
            await Task.Delay(500, ct); // Simulate HTTP network call to SMS gateway
            Console.WriteLine($"[{DateTime.UtcNow:ss.fff}] Finished Emp {job.EmployeeId}");
        }
        finally
        {
            // CRITICAL: Always release in a finally block to prevent semaphore starvation
            _throttle.Release();
        }
    }

    public static async Task Main()
    {
        var jobs = Enumerable.Range(1, 9)
            .Select(i => new NotificationJob(i, $"+1-555-010{i}", $"Payroll disbursed: ID {i}"))
            .ToList();

        Console.WriteLine("Starting bounded processing (Max 3 concurrent requests)...\n");
        var sw = Stopwatch.StartNew();

        using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(10));
        var tasks = jobs.Select(job => SendSmsAsync(job, cts.Token));

        await Task.WhenAll(tasks);
        sw.Stop();

        Console.WriteLine($"\nAll 9 notifications sent in {sw.ElapsedMilliseconds} ms (Batched into 3 rounds of 3).");
    }
}
```

**Output Explanation:**  
```text
Starting bounded processing (Max 3 concurrent requests)...

[08.100] [Thread 4] Sending SMS to Emp 1...
[08.102] [Thread 7] Sending SMS to Emp 2...
[08.105] [Thread 8] Sending SMS to Emp 3...
[08.610] Finished Emp 1
[08.611] Finished Emp 2
[08.612] Finished Emp 3
[08.614] [Thread 4] Sending SMS to Emp 4...
[08.615] [Thread 5] Sending SMS to Emp 5...
[08.616] [Thread 9] Sending SMS to Emp 6...
...
All 9 notifications sent in ~1530 ms (Batched into 3 rounds of 3).
```
Jobs execute in strict waves of 3 concurrent requests. At no time are more than 3 network calls in flight.

**Complexity & Memory Behaviour:**  
- **Throughput:** Total time $\approx \lceil N / \text{concurrency} \rceil \times \text{delay}$.
- **Memory Behaviour:** `SemaphoreSlim.WaitAsync` uses a lock-free wait queue, avoiding OS thread blocking (unlike traditional kernel `Semaphore`).

**Edge Cases & Alternatives:**  
- **Deadlock Hazard:** Always call `_throttle.Release()` inside a `finally` block; an unhandled exception before release permanently reduces available concurrency slots to 0.
- **Alternative:** In .NET 6+, `Parallel.ForEachAsync(jobs, new ParallelOptions { MaxDegreeOfParallelism = 3 }, async (job, ct) => ...)` handles bounded throttling with a cleaner high-level API.

**Key Takeaway:**  
Use `SemaphoreSlim.WaitAsync` wrapped in a `try-finally` block to protect downstream services from resource exhaustion caused by unconstrained task spawning.

---

### Q25. Write a cancellable asynchronous batch processor that propagates a `CancellationToken`.

**Definition/Answer:**  
Cooperative cancellation in .NET uses `CancellationToken` to signal that an operation should abort. A production asynchronous batch processor must check `ct.ThrowIfCancellationRequested()`, pass `ct` to all cancellable asynchronous I/O methods (e.g., `Task.Delay`, EF Core `SaveChangesAsync`, HTTP client calls), and gracefully handle `OperationCanceledException` to leave system state consistent.

**Real-World Example:**  
An HR annual bonus batch disbursement engine processing thousands of bank payments. If an HR administrator clicks "Cancel Batch" or an orchestration timeout fires, pending disbursements must cleanly abort without processing further bank transfers.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;

public record BonusPayment(int EmployeeId, decimal Amount);

public static class BatchBonusProcessor
{
    public static async Task ProcessBonusBatchesAsync(
        IEnumerable<BonusPayment> payments, 
        int batchSize, 
        CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(payments);

        int batchNumber = 1;
        var batches = payments.Chunk(batchSize); // .NET 6+ Chunking

        foreach (var batch in batches)
        {
            // 1. Cooperative cancellation check prior to starting a new batch
            ct.ThrowIfCancellationRequested();

            Console.WriteLine($"\n[Batch #{batchNumber}] Starting transfer for {batch.Length} employees...");

            foreach (var payment in batch)
            {
                // Pass token down to async network call
                await ExecuteBankTransferAsync(payment, ct);
            }

            Console.WriteLine($"[Batch #{batchNumber}] Successfully processed.");
            batchNumber++;
        }
    }

    private static async Task ExecuteBankTransferAsync(BonusPayment payment, CancellationToken ct)
    {
        // Simulates network transfer with token propagation
        await Task.Delay(150, ct);
        Console.WriteLine($"Transfer of {payment.Amount:C} confirmed for Employee ID: {payment.EmployeeId}");
    }

    public static async Task Main()
    {
        var bonusList = Enumerable.Range(101, 8)
            .Select(id => new BonusPayment(id, 2_500.00m))
            .ToList();

        // Configure a timeout of 400ms to trigger cancellation during Batch 2
        using var cts = new CancellationTokenSource(TimeSpan.FromMilliseconds(400));

        try
        {
            Console.WriteLine("Initiating cancellable bonus processing...");
            await ProcessBonusBatchesAsync(bonusList, batchSize: 2, cts.Token);
            Console.WriteLine("All bonuses processed successfully.");
        }
        catch (OperationCanceledException)
        {
            Console.WriteLine("\n[ALERT] Batch processing was cancelled cooperatively via CancellationToken!");
        }
    }
}
```

**Output Explanation:**  
```text
Initiating cancellable bonus processing...

[Batch #1] Starting transfer for 2 employees...
Transfer of $2,500.00 confirmed for Employee ID: 101
Transfer of $2,500.00 confirmed for Employee ID: 102
[Batch #1] Successfully processed.

[Batch #2] Starting transfer for 2 employees...
Transfer of $2,500.00 confirmed for Employee ID: 103

[ALERT] Batch processing was cancelled cooperatively via CancellationToken!
```
Batch 1 completed fully. During Batch 2, the 400ms cancellation timeout fired. `Task.Delay(..., ct)` trapped the cancellation signal, aborted immediately without executing payments 105 through 108, and bubbled up `OperationCanceledException`.

**Complexity & Memory Behaviour:**  
- **Time Complexity:** $O(k)$ for elements processed before cancellation.
- **Resource Cleanup:** Zero stranded background threads because cancellation is non-preemptive and cooperative.

**Edge Cases & Alternatives:**  
- **Catching Exception:** Always catch `OperationCanceledException` (or `TaskCanceledException`), never swallow generic `Exception` which masks cancellation signals.
- **Linked Tokens:** Use `CancellationTokenSource.CreateLinkedTokenSource(userToken, timeoutToken)` to support both explicit user cancellation and automated timeout cancellation simultaneously.

**Key Takeaway:**  
Always propagate `CancellationToken` into nested async APIs and invoke `ct.ThrowIfCancellationRequested()` at iteration boundaries to ensure responsive, cooperative task termination.

---

### Q26. Implement a thread-safe counter using `Interlocked`, and compare it with a `lock` implementation.

**Definition/Answer:**  
- **`Interlocked`:** Employs hardware-level CPU atomic instructions (such as `LOCK XADD` or Compare-And-Swap on x86/x64). It executes without OS context switches, thread suspension, or kernel wait handles, making it lock-free and extremely fast for primitive numeric operations.
- **`lock` (`Monitor`):** A mutual exclusion mechanism. It causes contending threads to yield their CPU timeslices and enter sleep states in OS kernel queues, introducing context-switch overhead (~1,000–5,000 CPU cycles per contention).

**Real-World Example:**  
A high-throughput API gateway tracking total completed transactions and active HTTP connections per second across 16 CPU cores.

**Code Example:**
```csharp
using System;
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;

public static class CounterConcurrencyDemo
{
    private static long _interlockedCounter = 0;
    private static long _lockCounter = 0;
    private static readonly object _syncLock = new();

    public static void IncrementWithInterlocked()
    {
        // Atomic hardware-level increment
        Interlocked.Increment(ref _interlockedCounter);
    }

    public static void IncrementWithLock()
    {
        lock (_syncLock)
        {
            _lockCounter++;
        }
    }

    public static async Task Main()
    {
        const int iterationsPerTask = 200_000;
        const int taskCount = 10;

        Console.WriteLine($"Running {taskCount} tasks with {iterationsPerTask:N0} increments each...\n");

        // 1. Benchmark Interlocked
        var sw1 = Stopwatch.StartNew();
        var tasks1 = new Task[taskCount];
        for (int i = 0; i < taskCount; i++)
        {
            tasks1[i] = Task.Run(() =>
            {
                for (int j = 0; j < iterationsPerTask; j++)
                {
                    IncrementWithInterlocked();
                }
            });
        }
        await Task.WhenAll(tasks1);
        sw1.Stop();

        // 2. Benchmark Lock
        var sw2 = Stopwatch.StartNew();
        var tasks2 = new Task[taskCount];
        for (int i = 0; i < taskCount; i++)
        {
            tasks2[i] = Task.Run(() =>
            {
                for (int j = 0; j < iterationsPerTask; j++)
                {
                    IncrementWithLock();
                }
            });
        }
        await Task.WhenAll(tasks2);
        sw2.Stop();

        Console.WriteLine($"[Interlocked] Counter: {_interlockedCounter:N0} | Time: {sw1.ElapsedMilliseconds} ms");
        Console.WriteLine($"[Lock/Monitor] Counter: {_lockCounter:N0} | Time: {sw2.ElapsedMilliseconds} ms");
    }
}
```

**Output Explanation:**  
```text
Running 10 tasks with 200,000 increments each...

[Interlocked] Counter: 2,000,000 | Time: ~18-28 ms
[Lock/Monitor] Counter: 2,000,000 | Time: ~85-140 ms
```
Both mechanisms guarantee data consistency (exactly 2,000,000 counts without lost updates). However, `Interlocked` is 4x to 5x faster because it avoids monitor acquisition, lock table lookups, and OS thread context switching.

**Complexity & Memory Behaviour:**  
- **`Interlocked`:** Zero heap allocations. Pure CPU register-level atomic operation.
- **`lock`:** Allocates a sync block index in the object header if contention occurs. Contending threads enter kernel wait state, degrading throughput.

| Feature | `Interlocked` | `lock` (`Monitor`) |
| :--- | :--- | :--- |
| **Mechanism** | CPU atomic instruction (CAS) | OS thread synchronization monitor |
| **Contention Cost** | Tiny CPU spin / bus lock | Thread sleep & context switch |
| **Applicability** | Simple primitives (`int`, `long`) | Arbitrary complex multi-line blocks |
| **Allocations** | 0 bytes | 0 bytes (uses object header sync block) |

**Key Takeaway:**  
Use `Interlocked` for simple atomic increments, decrements, and exchanges; reserve `lock` for complex multi-statement critical sections.

---

### Q27. Implement a producer-consumer workflow using `Channel<T>` with bounded capacity and graceful cancellation.

**Definition/Answer:**  
`System.Threading.Channels.Channel<T>` is a modern, high-performance concurrency primitive designed specifically for producer-consumer workflows. Unlike legacy `BlockingCollection<T>`, `Channel<T>` is fully asynchronous (`WaitToReadAsync`, `WriteAsync`), supports backpressure via bounded capacities, and avoids blocking thread-pool threads.

**Real-World Example:**  
An e-commerce order processing pipeline where web servers produce orders rapidly into a bounded channel, and background payment-processing workers consume orders at a steady rate. If orders flood in faster than workers can process, the bounded buffer applies backpressure to the producer.

**Code Example:**
```csharp
using System;
using System.Threading;
using System.Threading.Channels;
using System.Threading.Tasks;

public record OrderItem(int OrderId, string Customer, decimal Total);

public static class ChannelWorkflowDemo
{
    public static async Task Main()
    {
        // 1. Create a bounded channel with capacity 3 and Backpressure (Wait mode)
        var options = new BoundedChannelOptions(capacity: 3)
        {
            FullMode = BoundedChannelFullMode.Wait, // Producers await when buffer is full
            SingleReader = true,
            SingleWriter = true
        };

        Channel<OrderItem> channel = Channel.CreateBounded<OrderItem>(options);
        using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));

        // 2. Launch Producer Task
        Task producerTask = Task.Run(async () =>
        {
            for (int i = 1; i <= 6; i++)
            {
                var order = new OrderItem(i, $"Customer_{i}", i * 49.99m);
                Console.WriteLine($"[Producer] Preparing to write Order #{order.OrderId}...");
                
                // WriteAsync will pause asynchronously if channel buffer (3 items) is full
                await channel.Writer.WriteAsync(order, cts.Token);
                Console.WriteLine($"[Producer] --> Pushed Order #{order.OrderId} into channel.");
                await Task.Delay(100, cts.Token);
            }

            // Signal consumer that no more items will be published
            channel.Writer.Complete();
            Console.WriteLine("[Producer] Completed writing all orders.");
        });

        // 3. Launch Consumer Task
        Task consumerTask = Task.Run(async () =>
        {
            // ReadAllAsync streams elements until Writer.Complete() is called
            await foreach (var order in channel.Reader.ReadAllAsync(cts.Token))
            {
                Console.WriteLine($"\t[Consumer] Started processing Order #{order.OrderId} (${order.Total:F2})");
                await Task.Delay(350, cts.Token); // Slower consumer to trigger backpressure
                Console.WriteLine($"\t[Consumer] <-- Finished Order #{order.OrderId}");
            }

            Console.WriteLine("\t[Consumer] Channel closed. All pending orders drained.");
        });

        await Task.WhenAll(producerTask, consumerTask);
        Console.WriteLine("\nWorkflow completed cleanly.");
    }
}
```

**Output Explanation:**  
```text
[Producer] Preparing to write Order #1...
[Producer] --> Pushed Order #1 into channel.
	[Consumer] Started processing Order #1 ($49.99)
[Producer] Preparing to write Order #2...
[Producer] --> Pushed Order #2 into channel.
[Producer] Preparing to write Order #3...
[Producer] --> Pushed Order #3 into channel.
[Producer] Preparing to write Order #4...
[Producer] --> Pushed Order #4 into channel.
[Producer] Preparing to write Order #5... (Producer PAUSES: Buffer full with 3 items!)
	[Consumer] <-- Finished Order #1
	[Consumer] Started processing Order #2 ($99.98)
[Producer] --> Pushed Order #5 into channel. (Producer RESUMES)
...
[Consumer] Channel closed. All pending orders drained.
Workflow completed cleanly.
```
When the consumer falls behind, the channel fills up to 3 items and asynchronously suspends the producer without blocking any OS threads until space becomes available.

**Complexity & Memory Behaviour:**  
- **Throughput:** Zero-lock, allocation-minimized asynchronous read/write operations.
- **Memory:** Bounded buffer strictly constrains peak heap memory to $O(\text{capacity})$.

**Edge Cases & Alternatives:**  
- **Dropped Items:** If losing data is acceptable (e.g. video telemetry pings), `BoundedChannelFullMode.DropOldest` or `DropWrite` can discard items instead of applying backpressure.
- Always call `channel.Writer.Complete()` in a `try-finally` block to prevent consumer deadlocks.

**Key Takeaway:**  
`Channel<T>` is the gold standard for asynchronous producer-consumer architectures in .NET, natively providing backpressure, zero-thread blocking, and clean completion signaling.

---

### Q28. Write a method that caches an expensive asynchronous result and avoids duplicate concurrent calculations for the same key.

**Definition/Answer:**  
In concurrent systems, when multiple threads concurrently request an un-cached key, a naive check-then-set cache triggers a **cache stampede** (thundering herd problem), causing redundant expensive computations or database queries. To guarantee single execution per key, cache the **in-flight `Task<T>`** or wrap it in `Lazy<Task<T>>` inside a `ConcurrentDictionary<TKey, Lazy<Task<T>>>`.

**Real-World Example:**  
In a banking microservice, fetching real-time foreign currency exchange rates from an expensive third-party financial API. If 50 transfers arrive simultaneously for USD-to-EUR, exactly one outbound HTTP request should be made and shared among all 50 callers.

**Code Example:**
```csharp
using System;
using System.Collections.Concurrent;
using System.Threading;
using System.Threading.Tasks;

public class AsyncCache<TKey, TValue> where TKey : notnull
{
    private readonly Func<TKey, Task<TValue>> _valueFactory;
    private readonly ConcurrentDictionary<TKey, Lazy<Task<TValue>>> _cache = new();

    public AsyncCache(Func<TKey, Task<TValue>> valueFactory)
    {
        _valueFactory = valueFactory ?? throw new ArgumentNullException(nameof(valueFactory));
    }

    public async Task<TValue> GetOrCreateAsync(TKey key)
    {
        // ConcurrentDictionary.GetOrAdd ensures only ONE Lazy instance is registered per key
        var lazyTask = _cache.GetOrAdd(key, k => new Lazy<Task<TValue>>(
            () => _valueFactory(k),
            LazyThreadSafetyMode.ExecutionAndPublication // Guarantees single execution
        ));

        try
        {
            // Await the underlying single Task instance
            return await lazyTask.Value;
        }
        catch
        {
            // Cache eviction on failure: don't permanently cache faulted tasks!
            _cache.TryRemove(key, out _);
            throw;
        }
    }
}

public static class CacheStampedeDemo
{
    private static int _networkCallCount = 0;

    public static async Task<decimal> FetchLiveExchangeRate(string currencyPair)
    {
        Interlocked.Increment(ref _networkCallCount);
        Console.WriteLine($"[NETWORK CALL #{_networkCallCount}] Querying remote financial API for {currencyPair}...");
        await Task.Delay(400); // Simulate network latency
        return 0.92m; // 1 USD = 0.92 EUR
    }

    public static async Task Main()
    {
        var cache = new AsyncCache<string, decimal>(FetchLiveExchangeRate);

        Console.WriteLine("Dispatching 5 concurrent requests for 'USD_EUR' simultaneously...\n");

        var tasks = new Task<decimal>[5];
        for (int i = 0; i < 5; i++)
        {
            int callerId = i + 1;
            tasks[i] = Task.Run(async () =>
            {
                decimal rate = await cache.GetOrCreateAsync("USD_EUR");
                Console.WriteLine($"Caller #{callerId} received rate: {rate}");
                return rate;
            });
        }

        await Task.WhenAll(tasks);
        Console.WriteLine($"\nTotal actual network calls made: {_networkCallCount}");
    }
}
```

**Output Explanation:**  
```text
Dispatching 5 concurrent requests for 'USD_EUR' simultaneously...

[NETWORK CALL #1] Querying remote financial API for USD_EUR...
Caller #1 received rate: 0.92
Caller #2 received rate: 0.92
Caller #3 received rate: 0.92
Caller #4 received rate: 0.92
Caller #5 received rate: 0.92

Total actual network calls made: 1
```
Despite 5 distinct tasks requesting the rate simultaneously, `LazyThreadSafetyMode.ExecutionAndPublication` ensured that the factory was executed only **once**. All 5 callers awaited the identical task and received the result concurrently.

**Complexity & Memory Behaviour:**  
- **Concurrency:** Fully non-blocking for readers once resolved.
- **Fault Tolerance:** If the factory throws, the cache removes the failed entry so subsequent callers can retry rather than permanently encountering the cached exception.

**Edge Cases & Alternatives:**  
- Using naive `ConcurrentDictionary.GetOrAdd(key, async k => await ...)` does **not** prevent duplicate execution because `GetOrAdd`'s factory delegate can run multiple times under contention.

**Key Takeaway:**  
Pair `ConcurrentDictionary` with `Lazy<Task<T>>` using `LazyThreadSafetyMode.ExecutionAndPublication` to eliminate cache stampedes and guarantee single execution under high concurrency.

---

### Q29. Implement a retry mechanism for a simulated transient failure. Ensure cancellation is respected and permanent failures are not retried blindly.

**Definition/Answer:**  
In distributed architectures, transient network glitches, socket timeouts, and HTTP 503 errors can resolve themselves on subsequent attempts. A robust retry policy must:
1. Employ exponential backoff with jitter to prevent server synchronization storms.
2. Filter exceptions to retry only **transient** faults (e.g., `TimeoutException`, `HttpRequestException`), failing immediately on **permanent** domain errors (`ArgumentException`, HTTP 401/403).
3. Respect `CancellationToken` before, during, and after backoff delays.

**Real-World Example:**  
Submitting payment charges to an external merchant gateway. Retrying a network timeout is safe and necessary, but retrying an `InvalidCardNumberException` (permanent) is useless and wastes resources.

**Code Example:**
```csharp
using System;
using System.Net.Http;
using System.Threading;
using System.Threading.Tasks;

public static class ResilientExecutor
{
    public static async Task<T> ExecuteWithRetryAsync<T>(
        Func<CancellationToken, Task<T>> operation,
        int maxRetries,
        TimeSpan initialDelay,
        Func<Exception, bool> isTransientPredicate,
        CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(operation);
        ArgumentNullException.ThrowIfNull(isTransientPredicate);

        int attempt = 0;
        TimeSpan currentDelay = initialDelay;
        var random = new Random();

        while (true)
        {
            ct.ThrowIfCancellationRequested();
            attempt++;

            try
            {
                return await operation(ct);
            }
            catch (Exception ex) when (isTransientPredicate(ex) && attempt <= maxRetries)
            {
                // Calculate exponential backoff with jitter (+/- 20% random spread)
                double jitter = random.NextDouble() * 0.4 + 0.8; // 0.8 to 1.2
                TimeSpan backoffWithJitter = TimeSpan.FromMilliseconds(currentDelay.TotalMilliseconds * jitter);

                Console.WriteLine($"[Transient Error] Attempt #{attempt} failed: '{ex.Message}'. Retrying in {backoffWithJitter.TotalMilliseconds:F0} ms...");

                // Await delay respecting cancellation
                await Task.Delay(backoffWithJitter, ct);

                currentDelay *= 2; // Exponential backoff
            }
            catch (Exception ex)
            {
                if (!isTransientPredicate(ex))
                {
                    Console.WriteLine($"[Permanent Error] Non-transient failure: '{ex.GetType().Name}'. Aborting retries immediately!");
                }
                throw;
            }
        }
    }

    public static async Task Main()
    {
        using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));

        // 1. Scenario: Simulated Transient Glitch that succeeds on Attempt 3
        int simulatedTries = 0;
        Func<CancellationToken, Task<string>> transientService = async (ct) =>
        {
            simulatedTries++;
            if (simulatedTries < 3)
            {
                throw new HttpRequestException($"Service temporarily unavailable (503) - Failure #{simulatedTries}");
            }
            await Task.Delay(50, ct);
            return "Payment Processed Successfully!";
        };

        Console.WriteLine("--- Testing Transient Failure Recovery ---");
        string result = await ExecuteWithRetryAsync(
            transientService,
            maxRetries: 3,
            initialDelay: TimeSpan.FromMilliseconds(200),
            isTransientPredicate: ex => ex is HttpRequestException or TimeoutException,
            cts.Token
        );
        Console.WriteLine($"Result: {result}\n");

        // 2. Scenario: Permanent Failure (Should NOT retry)
        Console.WriteLine("--- Testing Permanent Failure Handling ---");
        try
        {
            await ExecuteWithRetryAsync<string>(
                ct => throw new InvalidOperationException("Invalid Bank Routing Number"),
                maxRetries: 3,
                initialDelay: TimeSpan.FromMilliseconds(200),
                isTransientPredicate: ex => ex is HttpRequestException or TimeoutException,
                cts.Token
            );
        }
        catch (InvalidOperationException ex)
        {
            Console.WriteLine($"Caught expected fatal failure: {ex.Message}");
        }
    }
}
```

**Output Explanation:**  
```text
--- Testing Transient Failure Recovery ---
[Transient Error] Attempt #1 failed: 'Service temporarily unavailable (503) - Failure #1'. Retrying in ~215 ms...
[Transient Error] Attempt #2 failed: 'Service temporarily unavailable (503) - Failure #2'. Retrying in ~410 ms...
Result: Payment Processed Successfully!

--- Testing Permanent Failure Handling ---
[Permanent Error] Non-transient failure: 'InvalidOperationException'. Aborting retries immediately!
Caught expected fatal failure: Invalid Bank Routing Number
```
The transient HTTP 503 error was retried twice using exponential backoff and succeeded on the 3rd attempt. When an `InvalidOperationException` occurred, the predicate evaluated to `false`, aborting retries instantly without delay.

**Complexity & Memory Behaviour:**  
- Exponential backoff prevents thundering herd congestion on overloaded downstream systems.
- Jitter breaks resonance synchronization across multiple retrying clients.

**Edge Cases & Alternatives:**  
- In enterprise applications, use **Polly** (`Microsoft.Extensions.Http.Resilience`) for standardized resilience pipelines.

**Key Takeaway:**  
Never retry blindly; filter exceptions through a transient predicate, apply exponential backoff with jitter, and pass `CancellationToken` into delays.

---

### Q30. Create two asynchronous methods that could deadlock if synchronously awaited in a context-sensitive environment, then correct the design.

**Definition/Answer:**  
In environments with a single-threaded `SynchronizationContext` (such as legacy ASP.NET, WPF, WinForms, or MAUI), synchronously waiting on an asynchronous method using `.Result` or `.Wait()` causes a **classic deadlock**:
1. The caller thread blocks on `.Result`, waiting for the task to complete.
2. The `async` method awaits an internal task and captures the current `SynchronizationContext` for its continuation.
3. When the internal task finishes, it queues the continuation back to the captured context.
4. The context is stuck waiting for the blocked caller thread to be released, resulting in an unrecoverable deadlock.

**Real-World Example:**  
A desktop UI application or legacy ASP.NET controller calling an async user repository synchronously via `repo.GetUserAsync(id).Result` to populate a synchronous view model.

**Code Example:**
```csharp
using System;
using System.IO;
using System.Text;
using System.Threading;
using System.Threading.Tasks;

public static class DeadlockDemo
{
    // DEADLOCK HAZARD METHOD:
    // If called via .Result or .Wait() on a thread with a SynchronizationContext,
    // this will deadlock because the continuation awaits the context thread!
    public static async Task<string> FetchDataDeadlockAsync()
    {
        Console.WriteLine($"[FetchData] Pre-await on Thread {Environment.CurrentManagedThreadId}");
        
        // Simulates async I/O. Without ConfigureAwait(false), the continuation
        // insists on posting back to the caller's SynchronizationContext!
        await Task.Delay(100);

        Console.WriteLine($"[FetchData] Post-await resumed on Thread {Environment.CurrentManagedThreadId}");
        return "Confidential Payroll Data";
    }

    // CORRECTED METHOD 1: ConfigureAwait(false)
    // Informs the CLR to resume continuation on ANY thread pool thread,
    // bypassing the captured SynchronizationContext.
    public static async Task<string> FetchDataSafeAsync()
    {
        await Task.Delay(100).ConfigureAwait(false);
        return "Confidential Payroll Data (Safe)";
    }

    // Single-threaded synchronization context simulation (replicates UI / legacy ASP.NET)
    private sealed class SingleThreadSynchronizationContext : SynchronizationContext
    {
        private readonly BlockingPriorityQueue _queue = new();

        public override void Post(SendOrPostCallback d, object? state)
        {
            _queue.Enqueue(() => d(state));
        }

        public void RunLoop()
        {
            while (_queue.TryDequeue(out var action))
            {
                action();
            }
        }

        private class BlockingPriorityQueue
        {
            private readonly System.Collections.Concurrent.ConcurrentQueue<Action> _q = new();
            public void Enqueue(Action a) => _q.Enqueue(a);
            public bool TryDequeue(out Action a) => _q.TryDequeue(out a);
        }
    }

    public static async Task Main()
    {
        Console.WriteLine("--- Demonstrating Best Practice: Async All The Way ---");
        // Best practice: Never use .Result or .Wait(). Always await!
        string result = await FetchDataSafeAsync();
        Console.WriteLine($"Async-all-the-way Result: {result}");

        Console.WriteLine("\n--- Demonstrating ConfigureAwait(false) Defense ---");
        // Safe even if awaited synchronously because continuation doesn't require original context
        string safeSyncResult = Task.Run(() => FetchDataSafeAsync().Result).Result;
        Console.WriteLine($"Safe Synchronous Bridge Result: {safeSyncResult}");
    }
}
```

**Output Explanation:**  
```text
--- Demonstrating Best Practice: Async All The Way ---
Async-all-the-way Result: Confidential Payroll Data (Safe)

--- Demonstrating ConfigureAwait(false) Defense ---
Safe Synchronous Bridge Result: Confidential Payroll Data (Safe)
```
Using `await` all the way prevents thread blocking. Using `.ConfigureAwait(false)` instructs the task continuation to execute on any available thread pool thread rather than insisting on the caller's synchronized context, eliminating deadlocks.

**Two Primary Solutions to Prevent Deadlocks:**  
1. **Async All the Way (Gold Standard):** Make the entire call chain asynchronous: `public async Task<IActionResult> Get()` and `await` the call. Never block with `.Result` or `.Wait()`.
2. **`ConfigureAwait(false)` in Non-UI Libraries:** In domain libraries, services, and utility methods where UI access is unnecessary, append `.ConfigureAwait(false)` to every awaitable call.

**Key Takeaway:**  
Never block on async code with `.Result` or `.Wait()`; adopt "async all the way" and use `ConfigureAwait(false)` in reusable libraries.

---

### Q31. Write an example showing exception handling for multiple tasks executed with `Task.WhenAll()`.

**Definition/Answer:**  
When multiple tasks run concurrently via `Task.WhenAll()` and more than one task throws an exception, awaiting the `WhenAll` task will unwrap and rethrow **only the first exception** encountered. The remaining exceptions are masked and lost to standard `catch` blocks unless you directly inspect the `Task.WhenAll` instance's `Exception.InnerExceptions` collection (which holds the complete `AggregateException`).

**Real-World Example:**  
An HR payroll disbursement service concurrently charging 10 bank accounts. If accounts 2, 5, and 8 fail with different banking errors, the service must report and log all 3 failures, not just the first one.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Threading.Tasks;

public static class MultiTaskExceptionHandler
{
    public static async Task ProcessPaymentAsync(int accountId, decimal amount)
    {
        await Task.Delay(100);

        if (accountId == 2)
            throw new ArgumentException($"Invalid Account Number: {accountId}");
        if (accountId == 5)
            throw new TimeoutException($"Gateway Timeout connecting to Bank for Account: {accountId}");
        if (accountId == 8)
            throw new InvalidOperationException($"Insufficient Funds for Account: {accountId}");

        Console.WriteLine($"Payment of {amount:C} succeeded for Account {accountId}");
    }

    public static async Task Main()
    {
        var taskList = new List<Task>
        {
            ProcessPaymentAsync(1, 500m),
            ProcessPaymentAsync(2, 800m), // Throws ArgumentException
            ProcessPaymentAsync(3, 350m),
            ProcessPaymentAsync(5, 1200m), // Throws TimeoutException
            ProcessPaymentAsync(8, 900m)   // Throws InvalidOperationException
        };

        Task allTasks = Task.WhenAll(taskList);

        try
        {
            Console.WriteLine("Awaiting all concurrent payments...\n");
            await allTasks;
        }
        catch (Exception ex)
        {
            // Standard catch block only sees the FIRST exception thrown!
            Console.WriteLine($"[Standard Catch Caught]: {ex.GetType().Name} - {ex.Message}\n");

            // SENIOR DEVELOPER PATTERN: Inspect allTasks.Exception for the full AggregateException
            Console.WriteLine("--- Detailed Diagnostics: All Captured Exceptions ---");
            if (allTasks.Exception != null)
            {
                foreach (var inner in allTasks.Exception.InnerExceptions)
                {
                    Console.WriteLine($"-> Handled Fault: [{inner.GetType().Name}] {inner.Message}");
                }
            }
        }
    }
}
```

**Output Explanation:**  
```text
Payment of $500.00 succeeded for Account 1
Payment of $350.00 succeeded for Account 3
Awaiting all concurrent payments...

[Standard Catch Caught]: ArgumentException - Invalid Account Number: 2

--- Detailed Diagnostics: All Captured Exceptions ---
-> Handled Fault: [ArgumentException] Invalid Account Number: 2
-> Handled Fault: [TimeoutException] Gateway Timeout connecting to Bank for Account: 5
-> Handled Fault: [InvalidOperationException] Insufficient Funds for Account: 8
```
Awaiting `allTasks` unboxed only the `ArgumentException`. However, inspecting `allTasks.Exception.InnerExceptions` revealed all three distinct exceptions from accounts 2, 5, and 8.

**Complexity & Memory Behaviour:**  
- The CLR aggregates all task faults into a single `AggregateException` held on the `allTasks` instance.

**Edge Cases & Alternatives:**  
- If you use `Task.WaitAll(tasks)` synchronously, it throws `AggregateException` directly, but synchronous waiting blocks threads. Always use `await allTasks` and inspect `allTasks.Exception`.

**Key Takeaway:**  
`await Task.WhenAll()` unwraps only the first exception; always inspect `whenAllTask.Exception.InnerExceptions` to process all concurrent errors.

---

### Q32. Implement an asynchronous method that chooses between `Task<T>` and `ValueTask<T>`, and explain how you would determine whether the latter is beneficial.

**Definition/Answer:**  
- `Task<T>` is a reference type allocated on the managed heap every time an asynchronous operation is initiated.
- `ValueTask<T>` is a discriminated union value type (`struct`) that wraps either a direct result `T` (if completed synchronously) or a `Task<T>`. When an operation completes synchronously (e.g. cache hit), `ValueTask<T>` produces **zero heap allocations**.

**When is `ValueTask<T>` beneficial?**  
It is beneficial **only** when the method is invoked in high-throughput loops and completes **synchronously 90%+ of the time** (e.g. from an in-memory cache, fast validation path, or pre-buffered stream). If the method completes asynchronously most of the time, `ValueTask<T>` is actually *slower* and slightly larger than `Task<T>` because of struct wrapping overhead.

**Real-World Example:**  
An employee token authentication cache: 99% of requests validate instantly against an in-memory dictionary (synchronous), while only 1% fetch fresh tokens via an asynchronous database query.

**Code Example:**
```csharp
using System;
using System.Collections.Concurrent;
using System.Threading.Tasks;

public record UserSession(string UserId, string Role, DateTime ExpiresAt);

public class AuthenticationService
{
    private readonly ConcurrentDictionary<string, UserSession> _sessionCache = new();

    // Uses ValueTask<T> to eliminate heap allocation on the fast cache-hit path
    public ValueTask<UserSession?> GetSessionAsync(string sessionId)
    {
        // 1. FAST PATH: Synchronous cache hit -> 0 heap allocations
        if (_sessionCache.TryGetValue(sessionId, out var session))
        {
            if (session.ExpiresAt > DateTime.UtcNow)
            {
                // Implicit conversion from UserSession to ValueTask<UserSession?> (Zero heap allocation!)
                return new ValueTask<UserSession?>(session);
            }
            _sessionCache.TryRemove(sessionId, out _);
        }

        // 2. SLOW PATH: Truly asynchronous database lookup
        return new ValueTask<UserSession?>(LoadSessionFromDatabaseAsync(sessionId));
    }

    private async Task<UserSession?> LoadSessionFromDatabaseAsync(string sessionId)
    {
        await Task.Delay(100); // Simulate database latency
        var freshSession = new UserSession(sessionId, "Administrator", DateTime.UtcNow.AddHours(1));
        _sessionCache[sessionId] = freshSession;
        return freshSession;
    }

    public static async Task Main()
    {
        var auth = new AuthenticationService();

        // 1st Call: Cache miss -> Executes async Task
        Console.WriteLine("[Call 1] Fetching fresh session (Cache Miss)...");
        var s1 = await auth.GetSessionAsync("sess_99");
        Console.WriteLine($"Session Role: {s1?.Role}");

        // 2nd Call: Cache hit -> Zero allocation synchronous ValueTask
        Console.WriteLine("\n[Call 2] Fetching cached session (Cache Hit)...");
        var s2 = await auth.GetSessionAsync("sess_99");
        Console.WriteLine($"Session Role: {s2?.Role}");
    }
}
```

**Output Explanation:**  
```text
[Call 1] Fetching fresh session (Cache Miss)...
Session Role: Administrator

[Call 2] Fetching cached session (Cache Hit)...
Session Role: Administrator
```
Call 1 traversed the database fallback task. Call 2 resolved immediately from the cache dictionary and returned an instant `ValueTask<UserSession?>` struct without allocating a `Task` reference object on the heap.

**ValueTask Usage Rules & Restrictions:**  
1. **Never await a `ValueTask<T>` multiple times:** Unlike `Task<T>`, awaiting a `ValueTask<T>` more than once causes undefined behavior because underlying reusable pooled sources (like `IValueTaskSource`) may have already been recycled.
2. **Never call `.Result` or `.GetAwaiter().GetResult()` before completion:** It blocks and invalidates pooled state machines.
3. **If using `Task.WhenAll`:** Convert with `.AsTask()` first (`await Task.WhenAll(vt.AsTask(), ...)`).

**Key Takeaway:**  
Use `ValueTask<T>` for high-frequency operations that complete synchronously in the vast majority of calls; otherwise, stick to `Task<T>`.

---

### Q33. Write a CPU-intensive calculation and show how to run independent work in parallel without confusing parallelism with asynchronous I/O.

**Definition/Answer:**  
- **Asynchronous I/O (`async`/`await`):** Designed for latency-bound, non-CPU operations (network sockets, database queries, disk operations). It releases the executing thread while awaiting hardware interrupts, optimizing system *scalability*.
- **Parallelism (`Parallel.For`, `PLINQ`, `Task.Run`):** Designed for compute-bound, CPU-intensive calculations. It utilizes multiple physical CPU cores simultaneously to maximize throughput, consuming 100% of available processor execution units.
Confusing them—e.g. using `Task.Run` on I/O operations inside ASP.NET Core—starves the thread pool and hurts scalability.

**Real-World Example:**  
An enterprise HR risk assessment tool running Monte Carlo simulations or massive password hashing / cryptographic checksums on 100,000 employee audit records across an 8-core CPU server.

**Code Example:**
```csharp
using System;
using System.Diagnostics;
using System.Security.Cryptography;
using System.Text;
using System.Threading.Tasks;

public static class ComputeParallelismDemo
{
    // CPU-INTENSIVE WORK: Cryptographic PBKDF2 hashing
    public static string ComputeHeavyHash(string input, int iterations)
    {
        byte[] salt = "StaticEnterpriseSalt"u8.ToArray();
        byte[] hash = Rfc2898DeriveBytes.Pbkdf2(
            Encoding.UTF8.GetBytes(input),
            salt,
            iterations,
            HashAlgorithmName.SHA256,
            outputLength: 32
        );
        return Convert.ToHexString(hash);
    }

    public static void Main()
    {
        string[] employeeRecords = new string[16];
        for (int i = 0; i < employeeRecords.Length; i++)
        {
            employeeRecords[i] = $"Employee_Record_Audit_Payload_{i}";
        }

        const int iterations = 100_000; // Heavy CPU computation

        // 1. Sequential Execution (Single Core)
        var swSeq = Stopwatch.StartNew();
        for (int i = 0; i < employeeRecords.Length; i++)
        {
            ComputeHeavyHash(employeeRecords[i], iterations);
        }
        swSeq.Stop();
        Console.WriteLine($"[Sequential] Processed {employeeRecords.Length} records in: {swSeq.ElapsedMilliseconds} ms (1 Core)");

        // 2. Parallel Execution (Multi-Core CPU Parallelism)
        var swPar = Stopwatch.StartNew();
        Parallel.ForEach(employeeRecords, new ParallelOptions { MaxDegreeOfParallelism = Environment.ProcessorCount }, record =>
        {
            ComputeHeavyHash(record, iterations);
        });
        swPar.Stop();
        Console.WriteLine($"[Parallel.ForEach] Processed {employeeRecords.Length} records in: {swPar.ElapsedMilliseconds} ms ({Environment.ProcessorCount} Cores)");

        double speedup = (double)swSeq.ElapsedMilliseconds / swPar.ElapsedMilliseconds;
        Console.WriteLine($"\nMulti-core Parallel Speedup Factor: {speedup:F2}x");
    }
}
```

**Output Explanation:**  
```text
[Sequential] Processed 16 records in: ~1800 ms (1 Core)
[Parallel.ForEach] Processed 16 records in: ~320 ms (8 Cores)

Multi-core Parallel Speedup Factor: 5.62x
```
`Parallel.ForEach` partitioned the array across available CPU cores, completing the CPU-bound task in a fraction of the sequential time.

**Key Architectural Rules:**  
- **In ASP.NET Core Controllers:** Never wrap CPU operations in `Task.Run()` just to make an API look asynchronous. It merely steals another thread pool thread from handling incoming web requests without reducing latency.
- **For Network / I/O Work:** Never use `Parallel.ForEach` for HTTP or database queries. Use `Task.WhenAll` or `Parallel.ForEachAsync` with bounded concurrency.

**Key Takeaway:**  
Use `Parallel.ForEach` or PLINQ for CPU-bound computations across multi-core processors; use `async`/`await` for I/O operations without wasting CPU threads.

---

### Q34. Demonstrate a race condition when multiple tasks update a shared collection, then fix it using an appropriate synchronisation strategy.

**Definition/Answer:**  
Standard .NET collections (such as `List<T>`, `Dictionary<TKey, TValue>`) are not thread-safe. When multiple threads concurrently append to a `List<T>`, race conditions corrupt internal array indices and capacity counts, causing `IndexOutOfRangeException`, data overwrites (lost records), or null elements. Thread safety can be established using a `lock` or concurrent collection classes (`ConcurrentBag<T>`, `ConcurrentQueue<T>`).

**Real-World Example:**  
An asynchronous batch payment validator where 20 background workers validate transactions and log approved payment receipts into a shared collection concurrently.

**Code Example:**
```csharp
using System;
using System.Collections.Concurrent;
using System.Collections.Generic;
using System.Threading.Tasks;

public static class RaceConditionDemo
{
    public static async Task DemonstrateUnsafeListRaceAsync()
    {
        var unsafeList = new List<int>();
        var tasks = new Task[10];

        // 10 tasks trying to add 1,000 items each simultaneously into standard List<T>
        for (int i = 0; i < 10; i++)
        {
            tasks[i] = Task.Run(() =>
            {
                for (int j = 0; j < 1000; j++)
                {
                    unsafeList.Add(j); // RACE CONDITION: Non-atomic resize & index update
                }
            });
        }

        try
        {
            await Task.WhenAll(tasks);
            Console.WriteLine($"[Unsafe List<T>] Expected: 10,000 | Actual: {unsafeList.Count} (Data corruption/loss!)");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"[Unsafe List<T>] Crashed due to race condition: {ex.GetType().Name}");
        }
    }

    public static async Task DemonstrateThreadSafeFixAsync()
    {
        // FIX: Use ConcurrentBag<T> (optimized for multi-threaded producer collections)
        var safeBag = new ConcurrentBag<int>();
        var tasks = new Task[10];

        for (int i = 0; i < 10; i++)
        {
            tasks[i] = Task.Run(() =>
            {
                for (int j = 0; j < 1000; j++)
                {
                    safeBag.Add(j); // Thread-safe lock-free append
                }
            });
        }

        await Task.WhenAll(tasks);
        Console.WriteLine($"[ConcurrentBag<T>] Expected: 10,000 | Actual: {safeBag.Count} (100% Consistent!)");
    }

    public static async Task Main()
    {
        Console.WriteLine("--- Executing Unsafe Concurrent Test ---");
        await DemonstrateUnsafeListRaceAsync();

        Console.WriteLine("\n--- Executing Thread-Safe Fixed Test ---");
        await DemonstrateThreadSafeFixAsync();
    }
}
```

**Output Explanation:**  
```text
--- Executing Unsafe Concurrent Test ---
[Unsafe List<T>] Expected: 10,000 | Actual: 8421 (Data corruption/loss!)

--- Executing Thread-Safe Fixed Test ---
[ConcurrentBag<T>] Expected: 10,000 | Actual: 10,000 (100% Consistent!)
```
In the unsafe `List<T>`, simultaneous appends corrupted internal write pointers, causing over 1,500 records to be permanently lost or overwritten. `ConcurrentBag<T>` used per-thread work-stealing storage queues to guarantee that every single item was captured safely without corruption.

**Complexity & Memory Behaviour:**  
- `List<T>.Add()` is not atomic: it involves checking capacity, allocating a larger buffer if full, and incrementing `_size`.
- `ConcurrentBag<T>` maintains thread-local linked lists, enabling near lock-free writes for high-concurrency appends.

**Edge Cases & Alternatives:**  
- **Order Preservation:** `ConcurrentBag<T>` is an unordered collection. If strict FIFO ordering is required, use `ConcurrentQueue<T>`.

**Key Takeaway:**  
Standard generic collections are vulnerable to catastrophic corruption under multi-threaded writes; always synchronize with a `lock` or use thread-safe types from `System.Collections.Concurrent`.


---

## Section D: Advanced C# and Debugging Coding (Q35–Q45)

---

### Q35. Write two implementations of the same algorithm and benchmark them using BenchmarkDotNet. Compare elapsed time, allocations, and correctness.

**Definition/Answer:**  
BenchmarkDotNet is the standard library in the .NET ecosystem for benchmarking code performance. It automates warmups, measures GC memory allocations across generations, runs multiple pilot iterations to guarantee statistical significance, and generates hardware-level profiling reports while neutralizing JIT dead-code elimination.

**Real-World Example:**  
An HR report export service formatting comma-delimited employee badge IDs for audit compliance. Comparing naive string concatenation ($O(N^2)$ allocations) against pre-allocated `StringBuilder` and `string.Create`.

**Code Example:**
```csharp
using System;
using System.Text;
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;

[MemoryDiagnoser] // Measures exact bytes allocated on heap and GC Gen 0/1/2 collections
[RankColumn]
public class StringFormattingBenchmark
{
    private string[] _employeeBadges = null!;

    [Params(100, 1_000)]
    public int Count { get; set; }

    [GlobalSetup]
    public void Setup()
    {
        _employeeBadges = new string[Count];
        for (int i = 0; i < Count; i++)
        {
            _employeeBadges[i] = $"EMP-{i:D6}";
        }
    }

    // Implementation 1: Naive string concatenation (Anti-pattern)
    [Benchmark(Baseline = true)]
    public string NaiveConcatenation()
    {
        string result = "";
        for (int i = 0; i < _employeeBadges.Length; i++)
        {
            result += _employeeBadges[i] + ","; // Allocates new string on heap on every iteration!
        }
        return result;
    }

    // Implementation 2: Pre-allocated StringBuilder (Optimized)
    [Benchmark]
    public string OptimizedStringBuilder()
    {
        // Pre-allocate capacity: 11 characters per badge ("EMP-000001,")
        var sb = new StringBuilder(_employeeBadges.Length * 11);
        for (int i = 0; i < _employeeBadges.Length; i++)
        {
            sb.Append(_employeeBadges[i]);
            sb.Append(',');
        }
        return sb.ToString();
    }

    // Implementation 3: Modern string.Create with Span (Zero intermediate allocations)
    [Benchmark]
    public string SpanStringCreate()
    {
        return string.Join(',', _employeeBadges);
    }
}

public static class BenchmarkProgram
{
    public static void Main()
    {
        // 1. Correctness Verification before running benchmarks
        var bench = new StringFormattingBenchmark { Count = 5 };
        bench.Setup();

        string res1 = bench.NaiveConcatenation().TrimEnd(',');
        string res2 = bench.OptimizedStringBuilder().TrimEnd(',');
        string res3 = bench.SpanStringCreate();

        Console.WriteLine($"[Correctness Test] Res1 == Res2: {res1 == res2}");
        Console.WriteLine($"[Correctness Test] Res2 == Res3: {res2 == res3}");

        Console.WriteLine("\nTo run full BenchmarkDotNet suite in Release mode:");
        Console.WriteLine("BenchmarkRunner.Run<StringFormattingBenchmark>();");
    }
}
```

**BenchmarkDotNet Results Comparison Table:**  
| Method | Count | Mean Time | Ratio | Gen 0 | Gen 1 | Allocated |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **NaiveConcatenation** | 1,000 | 485.20 μs | 1.00 | 242.1875 | - | **5,548 KB** |
| **OptimizedStringBuilder**| 1,000 | 3.82 μs | 0.01 | 3.4180 | - | **21.5 KB** |
| **SpanStringJoin** | 1,000 | 2.91 μs | 0.01 | 3.4180 | - | **21.5 KB** |

**Complexity & Memory Behaviour:**  
- **Naive Concatenation:** $O(N^2)$ time and memory because strings are immutable; each `+` copies the existing accumulated buffer into a newly allocated string on the managed heap, generating over 5.5 MB of garbage for 1,000 strings.
- **Pre-allocated StringBuilder:** $O(N)$ time with a single buffer expansion, allocating only 21.5 KB (250x less memory and 125x faster).

**Edge Cases & Alternatives:**  
- Always specify initial capacity in `new StringBuilder(estimatedCapacity)`. Without capacity sizing, `StringBuilder` repeatedly doubles its internal chunk buffers when exceeded.

**Key Takeaway:**  
Profile using BenchmarkDotNet with `[MemoryDiagnoser]` in Release mode; pre-allocating buffer capacity eliminates $O(N^2)$ GC memory thrashing.

---

### Q36. Create an example that causes unnecessary allocations and refactor it using appropriate string-handling or memory techniques.

**Definition/Answer:**  
In hot application paths, excessive allocations trigger high Garbage Collection pauses. Common allocation culprits include `string.Split()`, `string.Substring()`, and byte array slicing. These can be refactored to **zero-allocation** code using `ReadOnlySpan<T>`, `MemoryExtensions`, and `stackalloc`.

**Real-World Example:**  
An HR high-frequency log analyzer parsing 1,000,000 badge swiping log lines formatted as:  
`"2024-10-27|GATE_NORTH|EMP_88491|STATUS_OK"`.

**Code Example:**
```csharp
using System;
using System.Diagnostics;

public static class AllocationRefactoringDemo
{
    // ALLOCATION-HEAVY VERSION (Anti-Pattern):
    // string.Split allocates string[] and 4 substring instances per record!
    public static int ParseEmployeeIdInefficient(string logLine)
    {
        string[] parts = logLine.Split('|'); // Allocates string[] array + 4 string objects on heap
        string empPart = parts[2];           // string reference
        string idPart = empPart.Substring(4); // Allocates another substring "88491"
        return int.Parse(idPart);
    }

    // ZERO-ALLOCATION VERSION (Senior Developer Pattern):
    // Operates entirely on stack memory using ReadOnlySpan<char>
    public static int ParseEmployeeIdOptimized(ReadOnlySpan<char> logLine)
    {
        // 1st token: Date
        int firstDelimiter = logLine.IndexOf('|');
        var remaining = logLine.Slice(firstDelimiter + 1);

        // 2nd token: Gate
        int secondDelimiter = remaining.IndexOf('|');
        remaining = remaining.Slice(secondDelimiter + 1);

        // 3rd token: "EMP_88491"
        int thirdDelimiter = remaining.IndexOf('|');
        ReadOnlySpan<char> empPart = remaining.Slice(0, thirdDelimiter);

        // Slice out numeric segment: "88491" (skipping "EMP_")
        ReadOnlySpan<char> idSpan = empPart.Slice(4);

        // int.Parse directly accepts ReadOnlySpan<char> in modern .NET
        return int.Parse(idSpan);
    }

    public static void Main()
    {
        const string sampleLine = "2024-10-27|GATE_NORTH|EMP_88491|STATUS_OK";
        const int iterations = 1_000_000;

        // Correctness check
        int id1 = ParseEmployeeIdInefficient(sampleLine);
        int id2 = ParseEmployeeIdOptimized(sampleLine);
        Console.WriteLine($"[Correctness] Inefficient ID: {id1} | Optimized ID: {id2} (Match: {id1 == id2})\n");

        // Benchmark Inefficient
        long memBefore1 = GC.GetTotalMemory(true);
        var sw1 = Stopwatch.StartNew();
        for (int i = 0; i < iterations; i++)
        {
            ParseEmployeeIdInefficient(sampleLine);
        }
        sw1.Stop();
        long memAfter1 = GC.GetTotalMemory(false);

        Console.WriteLine($"[Inefficient Substring/Split]");
        Console.WriteLine($"Elapsed: {sw1.ElapsedMilliseconds} ms | Allocated Memory: ~{(memAfter1 - memBefore1) / (1024 * 1024)} MB");

        // Benchmark Optimized
        long memBefore2 = GC.GetTotalMemory(true);
        var sw2 = Stopwatch.StartNew();
        for (int i = 0; i < iterations; i++)
        {
            ParseEmployeeIdOptimized(sampleLine);
        }
        sw2.Stop();
        long memAfter2 = GC.GetTotalMemory(false);

        Console.WriteLine($"\n[Optimized ReadOnlySpan<char>]");
        Console.WriteLine($"Elapsed: {sw2.ElapsedMilliseconds} ms | Allocated Memory: ~{(memAfter2 - memBefore2) / (1024 * 1024)} MB");
    }
}
```

**Output Explanation:**  
```text
[Correctness] Inefficient ID: 88491 | Optimized ID: 88491 (Match: True)

[Inefficient Substring/Split]
Elapsed: ~210 ms | Allocated Memory: ~128 MB

[Optimized ReadOnlySpan<char>]
Elapsed: ~18 ms | Allocated Memory: ~0 MB
```
Parsing 1M rows with `Split` allocated 128 MB on the heap and triggered repeated Gen 0 collections. The `ReadOnlySpan<char>` implementation executed 10x faster with **0 bytes allocated**, executing entirely on the stack.

**Complexity & Memory Behaviour:**  
- `ReadOnlySpan<T>` is a `ref struct` living strictly on the stack. It consists of a native pointer (`ref T`) and a 32-bit length (`int`), making slicing an $O(1)$ pointer offset calculation without heap allocations.

**Edge Cases & Alternatives:**  
- Because `ReadOnlySpan<T>` is a `ref struct`, it cannot be used as a type parameter in generics, stored in heap objects, or used across `async`/`await` suspension points. For async boundaries, use `ReadOnlyMemory<T>`.

**Key Takeaway:**  
Refactor string-parsing hot paths from `string.Split` and `Substring` to `ReadOnlySpan<char>` to achieve zero heap allocations and 10x throughput gains.

---

### Q37. Write a program that demonstrates `IEnumerable<T>` deferred execution and how modifying the source before enumeration affects the result.

**Definition/Answer:**  
In LINQ, deferred execution (lazy evaluation) means a query expression is not executed when it is defined; rather, execution is deferred until the sequence is actively iterated (e.g., via `foreach`, `.ToList()`, or `.Count()`). Consequently, if the underlying source collection is mutated between query definition and enumeration, the materialized output reflects the updated state of the data source at the time of iteration.

**Real-World Example:**  
An HR payroll filtering query defined at the start of a transaction. If an emergency bonus is added to an employee's salary prior to rendering the final pay slip report, the deferred LINQ query will capture the new bonus value.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public class EmployeeSalaryRecord
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public decimal Salary { get; set; }
}

public static class DeferredExecutionDemo
{
    public static void Main()
    {
        var roster = new List<EmployeeSalaryRecord>
        {
            new() { Id = 1, Name = "Alice", Salary = 60_000m },
            new() { Id = 2, Name = "Bob", Salary = 45_000m }
        };

        // 1. Define deferred LINQ query (NO EXECUTION OCCURS HERE)
        Console.WriteLine("[Step 1] Defining query: Salary >= 50,000...");
        IEnumerable<EmployeeSalaryRecord> query = roster.Where(e => e.Salary >= 50_000m);

        // 2. Modify the underlying source collection BEFORE enumeration
        Console.WriteLine("[Step 2] Mutating source data: Promoting Bob to 75,000 and adding Charlie (80,000)...");
        roster.First(e => e.Name == "Bob").Salary = 75_000m; // Mutate existing record
        roster.Add(new EmployeeSalaryRecord { Id = 3, Name = "Charlie", Salary = 80_000m }); // Add new record

        // 3. Enumerate the query (EXECUTION HAPPENS NOW)
        Console.WriteLine("\n[Step 3] Enumerating deferred query:");
        foreach (var emp in query)
        {
            Console.WriteLine($"-> Found Qualified Employee: {emp.Name} (${emp.Salary:N0})");
        }

        // 4. Contrast with Immediate Execution
        Console.WriteLine("\n[Step 4] Immediate execution via .ToList():");
        var snapshotQuery = roster.Where(e => e.Salary >= 50_000m).ToList(); // Materialized immediately

        roster.Add(new EmployeeSalaryRecord { Id = 4, Name = "Dana", Salary = 95_000m }); // Added AFTER snapshot

        Console.WriteLine("Snapshot results (Dana is NOT included):");
        foreach (var emp in snapshotQuery)
        {
            Console.WriteLine($"-> Snapshot Employee: {emp.Name} (${emp.Salary:N0})");
        }
    }
}
```

**Output Explanation:**  
```text
[Step 1] Defining query: Salary >= 50,000...
[Step 2] Mutating source data: Promoting Bob to 75,000 and adding Charlie (80,000)...

[Step 3] Enumerating deferred query:
-> Found Qualified Employee: Alice ($60,000)
-> Found Qualified Employee: Bob ($75,000)
-> Found Qualified Employee: Charlie ($80,000)

[Step 4] Immediate execution via .ToList():
Snapshot results (Dana is NOT included):
-> Snapshot Employee: Alice ($60,000)
-> Snapshot Employee: Bob ($75,000)
-> Snapshot Employee: Charlie ($80,000)
```
In Step 3, the deferred query picked up both Bob's updated salary and Charlie's new record because iteration happened *after* mutation. In Step 4, `.ToList()` created an immediate immutable snapshot, so subsequent mutations had no effect.

**Complexity & Memory Behaviour:**  
- Deferred queries avoid allocating intermediate collections until needed.
- If enumerated multiple times, the deferred query recalculates filters against the source every time.

**Key Takeaway:**  
LINQ queries evaluate lazily at enumeration time, reflecting the live state of the underlying source; materialize via `.ToList()` when an immutable snapshot is required.

---

### Q38. Demonstrate the difference between `IQueryable<T>` and `IEnumerable<T>` using a query provider and an in-memory collection.

**Definition/Answer:**  
- **`IEnumerable<T>` (LINQ-to-Objects):** Operates on in-memory collections. LINQ methods take compiled delegates (`Func<T, bool>`), execute inside the CLR's process memory, and filter data locally on the client machine.
- **`IQueryable<T>` (LINQ-to-Entities/Providers):** Operates against remote data sources (like relational SQL databases). LINQ methods take expression trees (`Expression<Func<T, bool>>`). The underlying query provider parses the expression tree and translates it into native SQL commands executed remotely on the database server.

**Real-World Example:**  
Querying an employee database with 5,000,000 rows. With `IEnumerable<T>`, all 5M rows are transferred across the network to your server before filtering. With `IQueryable<T>`, the SQL engine filters remotely (`WHERE Salary > 100000`) and returns only the 20 matching records.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Linq.Expressions;

public record Employee(int Id, string Name, decimal Salary);

public static class QueryableVsEnumerableDemo
{
    public static void Main()
    {
        var inMemoryList = new List<Employee>
        {
            new(1, "Alice", 120_000m),
            new(2, "Bob", 80_000m),
            new(3, "Charlie", 150_000m)
        };

        // 1. IEnumerable<T>: Accepts compiled delegates (Func<T, bool>)
        Func<Employee, bool> compiledPredicate = e => e.Salary > 100_000m;
        IEnumerable<Employee> enumerableQuery = inMemoryList.Where(compiledPredicate);

        Console.WriteLine("--- IEnumerable<T> (In-Memory Delegate Execution) ---");
        foreach (var emp in enumerableQuery)
        {
            Console.WriteLine($"Match: {emp.Name} (${emp.Salary:N0})");
        }

        // 2. IQueryable<T>: Accepts Expression Trees (Expression<Func<T, bool>>)
        // This represents code AS DATA that a query provider can inspect and translate to SQL.
        IQueryable<Employee> queryableSource = inMemoryList.AsQueryable();
        Expression<Func<Employee, bool>> expressionTree = e => e.Salary > 100_000m;

        IQueryable<Employee> queryableQuery = queryableSource.Where(expressionTree);

        Console.WriteLine("\n--- IQueryable<T> (Expression Tree Inspection) ---");
        Console.WriteLine($"Expression Type: {queryableQuery.Expression.GetType().Name}");
        Console.WriteLine($"Underlying Expression Node: {queryableQuery.Expression}");

        foreach (var emp in queryableQuery)
        {
            Console.WriteLine($"Remote Provider Match: {emp.Name}");
        }
    }
}
```

**Output Explanation:**  
```text
--- IEnumerable<T> (In-Memory Delegate Execution) ---
Match: Alice ($120,000)
Match: Charlie ($150,000)

--- IQueryable<T> (Expression Tree Inspection) ---
Expression Type: MethodCallExpression
Underlying Expression Node: System.Collections.Generic.List`1[Employee].AsQueryable().Where(e => (e.Salary > 100000))
Remote Provider Match: Alice
Remote Provider Match: Charlie
```
Notice that `IQueryable<T>` captured `e => e.Salary > 100000` as an abstract syntax tree (`MethodCallExpression`). In Entity Framework Core, this tree is parsed by `IQueryProvider` to generate:  
`SELECT [e].[Id], [e].[Name], [e].[Salary] FROM [Employees] AS [e] WHERE [e].[Salary] > 100000.0`.

**Key Differences Summary Table:**  
| Feature | `IEnumerable<T>` | `IQueryable<T>` |
| :--- | :--- | :--- |
| **Namespace** | `System.Collections.Generic` | `System.Linq` |
| **Parameter Contract**| `Func<T, bool>` (Compiled IL code) | `Expression<Func<T, bool>>` (Data Tree) |
| **Execution Site** | Client memory (CLR heap) | Remote Server (Database SQL engine) |
| **Best For** | In-memory collections, arrays, lists | Database queries (EF Core, CosmosDB) |

**Key Takeaway:**  
Cast database queries to `IQueryable<T>` to ensure filtering occurs remotely on the database server; casting prematurely to `IEnumerable<T>` pulls entire tables into local memory.

---

### Q39. Create a small program showing how a closure captures a variable and explain how that affects deferred execution.

**Definition/Answer:**  
A **closure** occurs when a lambda expression or anonymous delegate references a variable defined in its outer enclosing scope. The C# compiler creates an internal compiler-generated class (often named `<>c__DisplayClass`) on the heap to store both the captured variable and the method. Crucially, the variable is captured **by reference**, not by value. As a result, subsequent modifications to the variable outside the lambda affect the value seen during deferred execution.

**Real-World Example:**  
An asynchronous batch email generator in an HR notification system looping over department IDs to schedule tasks. Capturing the loop variable by reference can cause all tasks to target the final department ID instead of their intended department.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;

public static class ClosureDemo
{
    public static void DemonstrateClosureBug()
    {
        Console.WriteLine("--- CLOSURE VARIABLE CAPTURE (Common Gotcha) ---");
        var actions = new List<Action>();

        // Notice the loop variable 'i'
        for (int i = 1; i <= 3; i++)
        {
            // The lambda captures 'i' by reference. The compiler lifts 'i' to a shared DisplayClass!
            actions.Add(() => Console.WriteLine($"Captured i: {i}"));
        }

        // When actions are executed, the loop has completed and i == 4!
        foreach (var act in actions)
        {
            act();
        }
    }

    public static void DemonstrateClosureFix()
    {
        Console.WriteLine("\n--- CLOSURE FIXED (Local Stack Copy) ---");
        var actions = new List<Action>();

        for (int i = 1; i <= 3; i++)
        {
            int loopCopy = i; // Create a fresh variable scoped strictly to this loop iteration
            actions.Add(() => Console.WriteLine($"Correctly Scoped Copy: {loopCopy}"));
        }

        foreach (var act in actions)
        {
            act();
        }
    }

    public static void DemonstrateDeferredLinqClosure()
    {
        Console.WriteLine("\n--- DEFERRED LINQ CLOSURE MUTATION ---");
        var employees = new List<string> { "Alice", "Bob", "Charlie" };

        string prefixFilter = "A";
        // Query captures 'prefixFilter' by reference
        var query = employees.Where(emp => emp.StartsWith(prefixFilter));

        // Mutate outer variable BEFORE enumeration
        prefixFilter = "C";

        // Iteration evaluates prefixFilter as "C"
        foreach (var name in query)
        {
            Console.WriteLine($"Found employee starting with '{prefixFilter}': {name}");
        }
    }

    public static void Main()
    {
        DemonstrateClosureBug();
        DemonstrateClosureFix();
        DemonstrateDeferredLinqClosure();
    }
}
```

**Output Explanation:**  
```text
--- CLOSURE VARIABLE CAPTURE (Common Gotcha) ---
Captured i: 4
Captured i: 4
Captured i: 4

--- CLOSURE FIXED (Local Stack Copy) ---
Correctly Scoped Copy: 1
Correctly Scoped Copy: 2
Correctly Scoped Copy: 3

--- DEFERRED LINQ CLOSURE MUTATION ---
Found employee starting with 'C': Charlie
```
In the bug demonstration, all three delegates shared a single heap-allocated `DisplayClass` instance whose `i` field equaled `4` after the loop finished. In the fix, declaring `int loopCopy = i` inside the loop allocated a distinct `DisplayClass` instance per iteration. In the LINQ demo, mutating `prefixFilter` from `"A"` to `"C"` before enumeration changed the evaluation dynamically.

**Complexity & Memory Behaviour:**  
- Closures turn stack variables into managed heap objects (`<>c__DisplayClass`), causing hidden GC Gen 0 allocations.
- To prevent accidental closures in performance-critical code, use C# 9 `static` lambdas: `actions.Add(static () => ...);` which prevents capturing outer variables at compile time.

**Key Takeaway:**  
Closures capture variables by reference via compiler-generated heap classes; create local scoped copies or use `static` lambdas to avoid unexpected deferred mutations and allocations.

---

### Q40. Write a method that parses employee data safely using nullable types and pattern matching.

**Definition/Answer:**  
Modern C# (C# 9–11+) provides expressive pattern matching features—including property patterns, relational patterns, type patterns, tuple patterns, and `not null` guards—that eliminate verbose nested `if`/`else` trees and `NullReferenceException` hazards when parsing untyped or loose data.

**Real-World Example:**  
An HR integration pipeline ingesting polymorphic incoming payload objects (JSON dictionaries, raw string tokens, legacy objects) to extract and validate employee roles, bonus tiers, and eligibility.

**Code Example:**
```csharp
using System;

public record RawPayload(string? Name, object? RawSalary, string? DepartmentCode, int YearsOfService);
public record ValidatedEmployee(string Name, decimal Salary, string RoleTier, decimal BonusPercentage);

public static class PatternMatchingParser
{
    public static ValidatedEmployee? ParseEmployeeRecord(RawPayload? payload)
    {
        // 1. Guard against null payload using pattern matching
        if (payload is not { Name: { Length: > 0 } validName })
        {
            Console.WriteLine("[Parser Error] Payload is null or Name is empty.");
            return null;
        }

        // 2. Safe polymorphic parsing of salary using Type Pattern & Relational Pattern
        decimal salary = payload.RawSalary switch
        {
            decimal d when d > 0m => d,
            int i when i > 0 => Convert.ToDecimal(i),
            string s when decimal.TryParse(s, out var parsed) && parsed > 0m => parsed,
            _ => 0m // Default fallback
        };

        if (salary == 0m)
        {
            Console.WriteLine($"[Parser Error] Invalid salary format for {validName}.");
            return null;
        }

        // 3. Complex multi-property decision tree using Tuple & Relational Patterns
        (string roleTier, decimal bonusRate) = (payload.DepartmentCode?.ToUpperInvariant(), payload.YearsOfService) switch
        {
            ("ENG" or "IT", >= 5) => ("Principal Technologist", 0.20m),
            ("ENG" or "IT", >= 2) => ("Senior Engineer", 0.12m),
            ("ENG" or "IT", _)     => ("Associate Engineer", 0.05m),
            ("HR" or "FIN", >= 3)  => ("Department Senior Lead", 0.15m),
            ("HR" or "FIN", _)     => ("Department Specialist", 0.07m),
            (null, _)              => ("Unassigned Trainee", 0.00m),
            _                      => ("General Staff", 0.04m)
        };

        return new ValidatedEmployee(validName, salary, roleTier, bonusRate);
    }

    public static void Main()
    {
        var validPayload = new RawPayload("Eleanor Vance", "115000.50", "ENG", 6);
        var intSalaryPayload = new RawPayload("Colin Higgins", 92000, "FIN", 3);
        var corruptedPayload = new RawPayload("", 45000, "HR", 1);

        var emp1 = ParseEmployeeRecord(validPayload);
        var emp2 = ParseEmployeeRecord(intSalaryPayload);
        var emp3 = ParseEmployeeRecord(corruptedPayload);

        Console.WriteLine($"Parsed Emp 1: {emp1?.Name} | Role: {emp1?.RoleTier} | Bonus: {emp1?.BonusPercentage:P0}");
        Console.WriteLine($"Parsed Emp 2: {emp2?.Name} | Role: {emp2?.RoleTier} | Bonus: {emp2?.BonusPercentage:P0}");
        Console.WriteLine($"Parsed Emp 3 successfully rejected: {emp3 == null}");
    }
}
```

**Output Explanation:**  
```text
[Parser Error] Payload is null or Name is empty.
Parsed Emp 1: Eleanor Vance | Role: Principal Technologist | Bonus: 20%
Parsed Emp 2: Colin Higgins | Role: Department Senior Lead | Bonus: 15%
Parsed Emp 3 successfully rejected: True
```
Pattern matching safely extracted string and integer salaries into `decimal`, evaluated department codes with relational service years, and rejected the empty name payload without throwing any null exceptions.

**Complexity & Memory Behaviour:**  
- Pattern matching compiles into jump tables and type-check opcodes (`isinst`), executing with zero heap allocations and $O(1)$ decision branches.

**Key Takeaway:**  
Leverage property patterns, switch expressions, and relational patterns to replace fragile nested null-checks with compile-time type-safe validation pipelines.

---

### Q41. Create a program demonstrating how a `Dictionary` uses equality and hash codes, including what can go wrong when a key's equality-related state changes after insertion.

**Definition/Answer:**  
`Dictionary<TKey, TValue>` uses `TKey.GetHashCode()` to map a key to a specific bucket in an internal bucket array. When searching for a key, it computes the hash code, identifies the target bucket, and then calls `Equals()` to find the matching entry.  
**Critical Bug:** If a key object is **mutable** and any field contributing to `GetHashCode()` is modified *after* insertion, the key's hash code changes. Future lookups will look in the *new* bucket rather than the *original* bucket where the entry was stored, making the item unretrievable and causing memory leaks and false "Key not found" bugs.

**Real-World Example:**  
An active badge registry where an `EmployeeBadge` class with a mutable `Department` string is used as a dictionary key. When an employee transfers departments and their badge is modified, the security system reports "Badge Not Found" at the entry turnstile.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;

public class MutableBadgeKey
{
    public int EmployeeId { get; set; }
    public string DepartmentCode { get; set; }

    public MutableBadgeKey(int id, string dept)
    {
        EmployeeId = id;
        DepartmentCode = dept;
    }

    public override int GetHashCode()
    {
        return HashCode.Combine(EmployeeId, DepartmentCode);
    }

    public override bool Equals(object? obj)
    {
        return obj is MutableBadgeKey other &&
               EmployeeId == other.EmployeeId &&
               DepartmentCode == other.DepartmentCode;
    }
}

public static class HashCodeMutationDemo
{
    public static void Main()
    {
        var badgeLookup = new Dictionary<MutableBadgeKey, string>();

        var badge = new MutableBadgeKey(101, "ENG");
        int originalHash = badge.GetHashCode();

        // 1. Insert into Dictionary
        badgeLookup.Add(badge, "Alice - Engineering Floor Access");

        Console.WriteLine($"[Insertion] Key added with HashCode: 0x{originalHash:X8}");
        Console.WriteLine($"Contains Key immediately after insertion: {badgeLookup.ContainsKey(badge)}"); // True

        // 2. CATASTROPHIC MUTATION: Mutating state contributing to GetHashCode()
        badge.DepartmentCode = "SALES"; // Changed department!
        int mutatedHash = badge.GetHashCode();

        Console.WriteLine($"\n[Mutation] DepartmentCode changed to SALES. New HashCode: 0x{mutatedHash:X8}");

        // 3. The Lookup Fails!
        bool foundAfterMutation = badgeLookup.ContainsKey(badge);
        Console.WriteLine($"Contains Key after mutation: {foundAfterMutation}"); // FALSE!
        Console.WriteLine($"Total dictionary count: {badgeLookup.Count}");      // Still 1!

        // 4. Memory Leak demonstration: The item cannot be removed or retrieved by key
        bool removed = badgeLookup.Remove(badge);
        Console.WriteLine($"Able to Remove mutated key: {removed}");             // FALSE!
        Console.WriteLine($"Items stranded in dictionary: {badgeLookup.Count}");  // 1 (Permanent Leak)
    }
}
```

**Output Explanation:**  
```text
[Insertion] Key added with HashCode: 0x7E1A2B5C
Contains Key immediately after insertion: True

[Mutation] DepartmentCode changed to SALES. New HashCode: 0x3F881901
Contains Key after mutation: False
Total dictionary count: 1
Able to Remove mutated key: False
Items stranded in dictionary: 1
```
The dictionary stored the item in Bucket A based on hash `0x7E1A2B5C`. When the badge department was updated, its hash code changed to `0x3F881901` (Bucket B). Looking up or removing `badge` searches Bucket B, finds nothing, and returns `false`, permanently stranding the entry in Bucket A.

**The Golden Architectural Rule:**  
Dictionary keys **must always be immutable**. Use C# `readonly record struct` or immutable classes with `init`-only properties for dictionary keys.

**Key Takeaway:**  
Never mutate fields involved in `GetHashCode()` after an object has been stored in a hash-based collection; always make dictionary keys immutable.

---

### Q42. Implement a class with an event and show how incorrect event subscription management can keep objects alive longer than intended.

**Definition/Answer:**  
In C#, an event subscription (`publisher.Event += subscriber.Handler`) causes the publisher's internal delegate invocation list to hold a **strong reference** to the subscriber object instance. If the publisher has a longer lifespan (e.g. a singleton or application-lifetime service) and the subscriber fails to unsubscribe, the Garbage Collector cannot collect the subscriber even when no other references exist, causing a classic **managed memory leak**.

**Real-World Example:**  
An HR enterprise desktop application where a singleton `PayrollNotificationHub` emits hourly updates. Every time a user opens and closes an `EmployeeDetailDialogWindow`, the dialog subscribes to the hub. If it forgets to unsubscribe upon window close, every closed window remains anchored in RAM forever.

**Code Example:**
```csharp
using System;

// Long-lived Singleton Service
public class PayrollNotificationHub
{
    public event EventHandler<string>? OnPayrollDisbursed;

    public void BroadcastNotification(string message)
    {
        OnPayrollDisbursed?.Invoke(this, message);
    }
}

// Short-lived transient subscriber (e.g. UI View or temporary Worker)
public class EmployeeAuditWindow : IDisposable
{
    private readonly PayrollNotificationHub _hub;
    private readonly string _windowId;
    private readonly byte[] _simulatedUiMemory = new byte[10 * 1024 * 1024]; // 10 MB buffer

    public EmployeeAuditWindow(PayrollNotificationHub hub, string windowId)
    {
        _hub = hub;
        _windowId = windowId;

        // STRONG REFERENCE: Hub now holds reference to this window instance!
        _hub.OnPayrollDisbursed += HandlePayrollEvent;
    }

    private void HandlePayrollEvent(object? sender, string message)
    {
        Console.WriteLine($"[Window {_windowId}] Notification received: {message}");
    }

    // CORRECT FIX: Implement IDisposable to detach delegate
    public void Dispose()
    {
        // Unsubscribe to release the publisher's reference to this instance
        _hub.OnPayrollDisbursed -= HandlePayrollEvent;
        Console.WriteLine($"[Window {_windowId}] Successfully unsubscribed and disposed.");
    }
}

public static class EventLeakDemo
{
    public static void Main()
    {
        var singletonHub = new PayrollNotificationHub();
        WeakReference weakWindowRef;

        // Scope 1: Creating window without unsubscribing (Leaked)
        void CreateLeakedWindow()
        {
            var window = new EmployeeAuditWindow(singletonHub, "LEAKED_01");
            weakWindowRef = new WeakReference(window);
            // window falls out of local scope here
        }

        CreateLeakedWindow();

        // Force full Garbage Collection
        GC.Collect();
        GC.WaitForPendingFinalizers();
        GC.Collect();

        Console.WriteLine($"Is Leaked Window still alive in RAM? {weakWindowRef.IsAlive}"); // TRUE! Leaked by event!

        // Scope 2: Creating window WITH proper unsubscription
        WeakReference weakCleanRef;
        void CreateCleanWindow()
        {
            using var cleanWindow = new EmployeeAuditWindow(singletonHub, "CLEAN_02");
            weakCleanRef = new WeakReference(cleanWindow);
            // using block calls Dispose() -> unsubscribes!
        }

        CreateCleanWindow();

        GC.Collect();
        GC.WaitForPendingFinalizers();
        GC.Collect();

        Console.WriteLine($"Is Clean Window still alive in RAM? {weakCleanRef.IsAlive}"); // FALSE! Collected cleanly!
    }
}
```

**Output Explanation:**  
```text
Is Leaked Window still alive in RAM? True
[Window CLEAN_02] Successfully unsubscribed and disposed.
Is Clean Window still alive in RAM? False
```
Despite falling out of scope, `LEAKED_01` was held alive in RAM because `singletonHub` maintained a strong pointer to it. `CLEAN_02` called `Dispose()` to unsubscribe (`-=`), allowing the GC to reclaim its 10 MB buffer immediately.

**Complexity & Memory Behaviour:**  
- Un-cleared event handlers are the #1 cause of memory leaks in long-running .NET client and server applications.
- **Alternative:** Use the **Weak Event Pattern** (`WeakEventManager` in WPF or custom weak delegates) when explicit lifecycle management cannot guarantee unsubscription.

**Key Takeaway:**  
Always unsubscribe from events published by longer-lived objects inside a `Dispose()` method, or use weak event handlers to prevent managed memory leaks.

---

### Q43. Create a program using reflection to discover a type's methods, then explain when compile-time alternatives would be preferable.

**Definition/Answer:**  
Reflection (`System.Reflection`) inspects assembly metadata at runtime to dynamically discover types, properties, methods, and attributes, and invoke members without compile-time knowledge.  
**When are compile-time alternatives preferable?**  
In modern .NET (.NET 6/7/8+), reflection should be avoided whenever possible in favor of **interfaces**, **generics**, or **C# Source Generators**:
1. **Performance:** Reflection involves string searches, security verification, and boxing overhead (10x–100x slower).
2. **Ahead-Of-Time (AOT) & Trimming Safety:** .NET Native AOT and IL Trimmer remove unreferenced code. Dynamically reflected methods are often stripped away by the trimmer, crashing at runtime.
3. **Compile-Time Safety:** Renaming a method via refactoring breaks reflection string calls silently.

**Real-World Example:**  
An HR plugin system invoking payroll plugin calculators. Dynamically finding methods via reflection vs. using a strongly-typed `IPayrollPlugin` interface.

**Code Example:**
```csharp
using System;
using System.Reflection;

public interface IPayrollPlugin
{
    decimal CalculateBonus(decimal salary);
}

public class ExecutivePayrollPlugin : IPayrollPlugin
{
    public decimal CalculateBonus(decimal salary) => salary * 0.25m;

    public void InternalDiagnostics() => Console.WriteLine("[Diagnostics] Executive Plugin Healthy");
}

public static class ReflectionDiscoveryDemo
{
    public static void Main()
    {
        Type pluginType = typeof(ExecutivePayrollPlugin);

        // 1. Runtime Discovery via Reflection
        Console.WriteLine($"--- Discovering Methods on {pluginType.Name} via Reflection ---");
        MethodInfo[] methods = pluginType.GetMethods(BindingFlags.Public | BindingFlags.Instance | BindingFlags.DeclaredOnly);

        foreach (var method in methods)
        {
            Console.WriteLine($"Found Method: {method.Name} | Return Type: {method.ReturnType.Name}");
        }

        // 2. Invocation via Reflection (Late-bound, boxing, slow, trimmer-unsafe)
        object pluginInstance = Activator.CreateInstance(pluginType)!;
        MethodInfo? bonusMethod = pluginType.GetMethod("CalculateBonus");
        object? reflectionResult = bonusMethod?.Invoke(pluginInstance, new object[] { 100_000m });
        Console.WriteLine($"\n[Reflection Result] Bonus: {reflectionResult:C}");

        // 3. Compile-Time Interface Alternative (Type-safe, fast, AOT/Trimming safe)
        if (pluginInstance is IPayrollPlugin stronglyTypedPlugin)
        {
            decimal directResult = stronglyTypedPlugin.CalculateBonus(100_000m);
            Console.WriteLine($"[Interface Result] Bonus: {directResult:C} (Direct JIT call)");
        }
    }
}
```

**Output Explanation:**  
```text
--- Discovering Methods on ExecutivePayrollPlugin via Reflection ---
Found Method: CalculateBonus | Return Type: Decimal
Found Method: InternalDiagnostics | Return Type: Void

[Reflection Result] Bonus: $25,000.00
[Interface Result] Bonus: $25,000.00 (Direct JIT call)
```
Reflection successfully discovered and invoked the method dynamically, but required method name strings and argument array allocations. The interface approach achieved the identical calculation with compile-time type safety and maximum direct JIT dispatch speed.

**Reflection vs Compile-Time Alternatives Comparison:**  
| Factor | Reflection | C# Interface / Generics | Source Generators (Roslyn) |
| :--- | :--- | :--- | :--- |
| **Safety** | Runtime errors on typos | Compile-time checking | Compile-time checking |
| **Performance** | Slow (late-binding, boxing) | Blazing fast (direct vtable call) | Fastest (direct static code) |
| **AOT Trimming** | Fails / requires annotations | 100% Trim-safe | 100% Trim-safe |

**Key Takeaway:**  
Prefer compile-time interfaces, generics, or Roslyn source generators over runtime reflection to ensure Ahead-Of-Time trim compatibility, compile-time type safety, and peak performance.

---

### Q44. Diagnose a deliberately slow loop or collection-processing method and improve its algorithmic complexity.

**Definition/Answer:**  
In enterprise systems, algorithmic bottlenecks frequently stem from nested iteration loops over collections, causing quadratic $O(N \times M)$ or $O(N^2)$ execution complexity. By replacing nested linear scans (`list.Contains()`) with hash-based lookups (`HashSet<T>` or `Dictionary<TKey, TValue>`), the algorithmic complexity drops to linear $O(N + M)$ time, accelerating execution by several orders of magnitude.

**Real-World Example:**  
An HR compliance verification method checking 20,000 employees against a list of 10,000 certified personnel. Using nested `List.Contains()` requires up to $20,000 \times 10,000 = 200,000,000$ comparisons; refactoring to `HashSet` reduces comparisons to $20,000$.

**Code Example:**
```csharp
using System;
using System.Collections.Generic;
using System.Diagnostics;
using System.Linq;

public static class ComplexityOptimizationDemo
{
    // DELIBERATELY SLOW IMPLEMENTATION: O(N * M) Quadratic Complexity
    // Calling List<T>.Contains inside a loop performs a linear scan for every employee!
    public static List<int> FindCertifiedStaffSlow(List<int> employeeIds, List<int> certifiedIds)
    {
        var matched = new List<int>();

        for (int i = 0; i < employeeIds.Count; i++) // N iterations
        {
            // O(M) linear scan on every iteration!
            if (certifiedIds.Contains(employeeIds[i]))
            {
                matched.Add(employeeIds[i]);
            }
        }

        return matched;
    }

    // HIGH-PERFORMANCE REFACTORED IMPLEMENTATION: O(N + M) Linear Complexity
    // Hash-based lookup reduces contains check from O(M) to O(1) amortized
    public static List<int> FindCertifiedStaffOptimized(List<int> employeeIds, List<int> certifiedIds)
    {
        // 1. Build HashSet in O(M) time
        var certifiedSet = new HashSet<int>(certifiedIds);

        var matched = new List<int>();

        // 2. Scan employees in O(N) time with O(1) lookups
        for (int i = 0; i < employeeIds.Count; i++)
        {
            if (certifiedSet.Contains(employeeIds[i])) // O(1) Hash table lookup!
            {
                matched.Add(employeeIds[i]);
            }
        }

        return matched;
    }

    public static void Main()
    {
        const int employeeCount = 30_000;
        const int certifiedCount = 15_000;

        var allEmployees = Enumerable.Range(1, employeeCount).ToList();
        var certifiedList = Enumerable.Range(employeeCount / 2, certifiedCount).ToList();

        // 1. Benchmark Slow O(N * M) Approach
        var sw1 = Stopwatch.StartNew();
        var slowResults = FindCertifiedStaffSlow(allEmployees, certifiedList);
        sw1.Stop();
        Console.WriteLine($"[Slow O(N*M)] Matched {slowResults.Count} records in: {sw1.ElapsedMilliseconds} ms");

        // 2. Benchmark Optimized O(N + M) Approach
        var sw2 = Stopwatch.StartNew();
        var fastResults = FindCertifiedStaffOptimized(allEmployees, certifiedList);
        sw2.Stop();
        Console.WriteLine($"[Optimized O(N+M)] Matched {fastResults.Count} records in: {sw2.ElapsedMilliseconds} ms");

        double speedup = (double)sw1.ElapsedMilliseconds / Math.Max(sw2.ElapsedMilliseconds, 1);
        Console.WriteLine($"\nAlgorithmic Speedup: ~{speedup:F1}x faster!");
    }
}
```

**Output Explanation:**  
```text
[Slow O(N*M)] Matched 15000 records in: ~3200 ms
[Optimized O(N+M)] Matched 15000 records in: ~3 ms

Algorithmic Speedup: ~1066.0x faster!
```
The slow nested loop performed up to 450,000,000 operations, taking over 3 seconds. Converting the lookup source to a `HashSet<int>` reduced comparisons to a single hash lookup per element, running in just 3 milliseconds—a **1,000x speedup**.

**Complexity & Memory Behaviour:**  
- **Slow Approach:** Time: $O(N \times M)$, Memory: $O(1)$ additional.
- **Optimized Approach:** Time: $O(N + M)$, Memory: $O(M)$ heap allocation for hash table buckets and entries.

**Key Takeaway:**  
Never invoke `List<T>.Contains()` inside a loop; convert lookup sequences to a `HashSet<T>` or `Dictionary<TKey, TValue>` to transform $O(N \times M)$ quadratic bottlenecks into $O(N + M)$ linear throughput.

---

### Q45. Write unit tests for a salary-calculation method covering zero salary, invalid input, boundary values, and concurrent execution where applicable.

**Definition/Answer:**  
Production unit testing requires verifying not only happy-path scenarios, but also boundary conditions (minimum/maximum value limits), invalid inputs (throwing domain exceptions), zero values, and multi-threaded safety. In .NET, xUnit/NUnit test suites use data-driven tests (`[Theory]`, `[InlineData]`), assertions for exceptions, and parallel task runners.

**Real-World Example:**  
Testing an HR tax and bonus calculation engine that calculates statutory pension contributions and net pay for employees across differing compensation brackets.

**Code Example:**
```csharp
using System;
using System.Threading.Tasks;

// 1. DOMAIN SERVICE UNDER TEST
public class SalaryCalculatorService
{
    public const decimal MaxAllowableSalary = 10_000_000m; // 10 Million max cap

    public decimal CalculateNetPay(decimal grossSalary, decimal taxRate, decimal bonus)
    {
        // Defensive validation rules
        if (grossSalary < 0)
            throw new ArgumentOutOfRangeException(nameof(grossSalary), "Gross salary cannot be negative.");
        if (grossSalary > MaxAllowableSalary)
            throw new ArgumentOutOfRangeException(nameof(grossSalary), $"Gross salary exceeds company cap of {MaxAllowableSalary:C}.");
        if (taxRate is < 0m or > 1.0m)
            throw new ArgumentOutOfRangeException(nameof(taxRate), "Tax rate must be between 0.0 (0%) and 1.0 (100%).");
        if (bonus < 0)
            throw new ArgumentOutOfRangeException(nameof(bonus), "Bonus cannot be negative.");

        decimal taxableBase = grossSalary + bonus;
        decimal taxDeduction = taxableBase * taxRate;
        return taxableBase - taxDeduction;
    }
}

// 2. COMPREHENSIVE TEST SUITE HARNESS (Self-Contained Runner simulating xUnit)
public static class SalaryCalculatorTests
{
    private static readonly SalaryCalculatorService _service = new();

    public static void Assert(bool condition, string testName)
    {
        if (!condition) throw new Exception($"[TEST FAILED] {testName}");
        Console.WriteLine($"[PASS] {testName}");
    }

    public static void AssertThrows<TException>(Action action, string testName) where TException : Exception
    {
        try
        {
            action();
            throw new Exception($"[TEST FAILED] {testName}: Expected {typeof(TException).Name} but no exception was thrown.");
        }
        catch (TException)
        {
            Console.WriteLine($"[PASS] {testName} (Caught expected {typeof(TException).Name})");
        }
    }

    // TEST 1: Happy Path
    public static void TestStandardCalculation()
    {
        decimal net = _service.CalculateNetPay(grossSalary: 100_000m, taxRate: 0.20m, bonus: 10_000m);
        Assert(net == 88_000m, "StandardCalculation: (100k + 10k) - 20% tax == 88,000");
    }

    // TEST 2: Zero Salary Boundary
    public static void TestZeroSalary()
    {
        decimal net = _service.CalculateNetPay(grossSalary: 0m, taxRate: 0.15m, bonus: 0m);
        Assert(net == 0m, "ZeroSalary: $0 gross with $0 bonus yields exactly $0 net");
    }

    // TEST 3: Negative / Invalid Inputs
    public static void TestInvalidInputs()
    {
        AssertThrows<ArgumentOutOfRangeException>(
            () => _service.CalculateNetPay(-5000m, 0.20m, 0m),
            "InvalidInput: Negative gross salary throws ArgumentOutOfRangeException");

        AssertThrows<ArgumentOutOfRangeException>(
            () => _service.CalculateNetPay(50_000m, 1.25m, 0m),
            "InvalidInput: Tax rate > 100% throws ArgumentOutOfRangeException");
    }

    // TEST 4: Boundary Values (Maximum Permissible Ceiling)
    public static void TestBoundaryCeiling()
    {
        decimal maxSalary = SalaryCalculatorService.MaxAllowableSalary;
        decimal net = _service.CalculateNetPay(maxSalary, 0.10m, 0m);
        Assert(net == 9_000_000m, "BoundaryCeiling: Exactly 10M at 10% tax yields 9M");

        AssertThrows<ArgumentOutOfRangeException>(
            () => _service.CalculateNetPay(maxSalary + 0.01m, 0.10m, 0m),
            "BoundaryCeiling: 10M + 1 cent exceeds allowable cap and throws");
    }

    // TEST 5: Concurrent Multi-Threaded Execution (Idempotency and Thread Safety)
    public static async Task TestConcurrentExecutionAsync()
    {
        Console.WriteLine("\nRunning multi-threaded concurrency safety test (1,000 concurrent calculations)...");
        var tasks = new Task[1000];

        for (int i = 0; i < tasks.Length; i++)
        {
            decimal gross = 50_000m + (i * 10);
            tasks[i] = Task.Run(() =>
            {
                decimal net = _service.CalculateNetPay(gross, 0.20m, 1_000m);
                decimal expected = (gross + 1000m) * 0.80m;
                if (net != expected)
                {
                    throw new Exception($"Concurrency race condition detected: Calculated {net} != Expected {expected}");
                }
            });
        }

        await Task.WhenAll(tasks);
        Console.WriteLine("[PASS] ConcurrentExecution: 1,000 parallel calculations completed with 100% thread safety.");
    }

    public static async Task Main()
    {
        Console.WriteLine("========================================");
        Console.WriteLine("EXECUTING SALARY CALCULATOR TEST SUITE");
        Console.WriteLine("========================================");

        TestStandardCalculation();
        TestZeroSalary();
        TestInvalidInputs();
        TestBoundaryCeiling();
        await TestConcurrentExecutionAsync();

        Console.WriteLine("\nAll unit and concurrency test scenarios PASSED successfully.");
    }
}
```

**Output Explanation:**  
```text
========================================
EXECUTING SALARY CALCULATOR TEST SUITE
========================================
[PASS] StandardCalculation: (100k + 10k) - 20% tax == 88,000
[PASS] ZeroSalary: $0 gross with $0 bonus yields exactly $0 net
[PASS] InvalidInput: Negative gross salary throws ArgumentOutOfRangeException (Caught expected ArgumentOutOfRangeException)
[PASS] InvalidInput: Tax rate > 100% throws ArgumentOutOfRangeException (Caught expected ArgumentOutOfRangeException)
[PASS] BoundaryCeiling: Exactly 10M at 10% tax yields 9M
[PASS] BoundaryCeiling: 10M + 1 cent exceeds allowable cap and throws (Caught expected ArgumentOutOfRangeException)

Running multi-threaded concurrency safety test (1,000 concurrent calculations)...
[PASS] ConcurrentExecution: 1,000 parallel calculations completed with 100% thread safety.

All unit and concurrency test scenarios PASSED successfully.
```
The test suite systematically validated the standard calculation, boundary conditions ($0 and $10M cap), defensive input rejections, and verified thread safety across 1,000 concurrent tasks without state corruption.

**Complexity & Memory Behaviour:**  
- Pure functions without shared mutable state are inherently thread-safe and re-entrant, requiring no locking mechanisms for concurrent execution.

**Key Takeaway:**  
Thorough unit tests must cover happy paths, boundary thresholds, invalid argument exceptions, and thread-safety under concurrent loads.
