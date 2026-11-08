# 📘 C# Complete Beginner Notes — Part 6: Namespaces, Structs, Boxing, Generics, Null Handling, GC/IDisposable, Delegates, Events & Lambdas

> [!TIP] This part bridges intermediate and advanced C#! Pay special attention to the **Stack vs. Heap animations** for **Structs vs. Classes** and **Boxing vs. Unboxing**, as well as how **Garbage Collection Generations (0, 1, 2)** and **Delegates/Events** work!

---

## 📑 Table of Contents
1. [Namespaces (`using`, Alias, `using static`)](#1--namespaces-using-alias-using-static)
2. [Partial Classes, Partial Methods, Static Classes & Enumerations (`enum`)](#2--partial-classes-partial-methods-static-classes--enumerations-enum)
3. [Structures (`struct`) vs. Classes: Value Types vs. Reference Types](#3--structures-struct-vs-classes-value-types-vs-reference-types)
4. [`System.Object` Class, Boxing & Unboxing](#4--systemobject-class-boxing--unboxing)
5. [Generics (`<T>`, Multiple Parameters & Constraints)](#5--generics-t-multiple-parameters--constraints)
6. [Handling `null`: Nullable Types (`?`), `??` and `?.`](#6--handling-null-nullable-types---and-)
7. [Extension Methods, `var` vs. `dynamic` & Inner Classes](#7--extension-methods-var-vs-dynamic--inner-classes)
8. [Garbage Collection (Generations 0, 1, 2), Destructors & `IDisposable`](#8--garbage-collection-generations-0-1-2-destructors--idisposable)
9. [Delegates, Events, Lambdas, `Func`, `Action`, `Predicate` & Switch Expressions](#9--delegates-events-lambdas-func-action-predicate--switch-expressions)

---

## 1. 📂 Namespaces (`using`, Alias, `using static`)

A **Namespace** groups related classes/interfaces/structs/enums together and prevents naming conflicts (e.g., `HR.Manager` vs. `FrontOffice.Manager`).

```csharp
// 1. Importing a Namespace so you don't have to type the full path every time:
using System;
using HR;

// 2. Using Alias (Gives a nickname when two namespaces have a class with the same name):
using HRMgr = HR.Manager;

// 3. 'using static' (C# 6.0+ — Lets you call static methods like WriteLine() WITHOUT typing Console.!):
using static System.Console;

namespace FrontOffice
{
    // Nested Namespace inside FrontOffice:
    namespace SubOffice
    {
        public class Executive { }
    }
}

class Program
{
    static void Main()
    {
        WriteLine("Called directly thanks to 'using static System.Console;'!");
        HRMgr mgr = new HRMgr(); // Uses alias!
    }
}
```

---

## 2. 🧩 Partial Classes, Partial Methods, Static Classes & Enumerations (`enum`)

### 1. `partial` Classes & `partial` Methods
- **`partial class`:** Lets you split a single class across **multiple `.cs` files** (`File1.cs`, `File2.cs`). At compile time, the C# compiler merges all parts into **one single class**! (Great when multiple developers work on the same large class or when Visual Studio auto-generates UI designer code).
- **`partial` Method:** Declared in one part of a `partial class` and implemented in another part.

```
   📄 File1.cs                         📄 File2.cs
   ┌──────────────────────────┐        ┌──────────────────────────┐
   │ public partial class Tax │        │ public partial class Tax │
   │ {                        │   +    │ {                        │
   │   public int Rate;       │        │   public void Calc() { } │
   │ }                        │        │ }                        │
   └────────────┬─────────────┘        └────────────┬─────────────┘
                └─────────────────┬─────────────────┘
                                  ▼ (Compiler Merges!)
                     ┌──────────────────────────┐
                     │ public class Tax         │
                     │ {                        │
                     │   public int Rate;       │
                     │   public void Calc() { } │
                     │ }                        │
                     └──────────────────────────┘
```

### 2. `static` Classes
A class marked `public static class Country` can contain **ONLY `static` members** and **cannot be instantiated (`new`)** or inherited! (Example: `System.Console`, `System.Math`, `System.Convert`).

### 3. Enumerations (`enum`)
An **`enum`** is a strongly-typed list of named constants backed by integers (`0, 1, 2...` by default), used so developers only pick from a fixed set of allowed choices!

```csharp
public enum AgeGroupEnumeration : short // Underlying type defaults to 'int', can be byte/short/long
{
    Child = 1,
    Teenager = 2,
    Adult = 10,
    SeniorCitizen = 20
}

// Usage:
AgeGroupEnumeration personGroup = AgeGroupEnumeration.Adult;
System.Console.WriteLine(personGroup);        // Output: Adult
System.Console.WriteLine((short)personGroup); // Output: 10
```

---

## 3. 📐 Structures (`struct`) vs. Classes: Value Types vs. Reference Types

### The Golden Distinction in C#: Value Types vs. Reference Types

- **Structures (`struct`) & Enums** are **Value Types** $\rightarrow$ Stored **directly on the Stack**!
  *(In fact, all C# primitive types like `int` (`System.Int32`), `double`, `bool`, `char` are actually **`struct`s** underneath!)*
- **Classes, Interfaces, Delegates & Arrays (`string`, `object`)** are **Reference Types** $\rightarrow$ Reference variable on **Stack**, actual Object on **Heap**!

### Animation: Copying a `struct` (Value Type) vs. Copying a `class` (Reference Type)

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  1. 📐 STRUCTURE (Value Type — Lives on STACK! Copying creates a NEW COPY!)  ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  Code:  Structure1 s1 = new Structure1(); s1.x = 10;                         ║
║         Structure1 s2 = s1;               s2.x = 99; // Modifies s2 ONLY!    ║
║                                                                              ║
║  STACK MEMORY:                                                               ║
║  ┌──────────────────────┐       ┌──────────────────────┐                     ║
║  │ Struct s1            │       │ Struct s2 (Independent Copy!)              ║
║  │   x = 10  (Unchanged)│       │   x = 99             │                     ║
║  └──────────────────────┘       └──────────────────────┘                     ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  2. 🧱 CLASS (Reference Type — Lives on HEAP! Copying shares SAME Object!)   ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  Code:  Class1 c1 = new Class1(); c1.x = 10;                                 ║
║         Class1 c2 = c1;           c2.x = 99; // Modifies the SHARED object!  ║
║                                                                              ║
║  STACK MEMORY:                  HEAP MEMORY (Address 0x500):                 ║
║  ┌─────────────────┐            ┌──────────────────────┐                     ║
║  │ c1 = 0x500 ─────┼───────────►│ Object               │                     ║
║  │ c2 = 0x500 ─────┼───────────►│   x = 99!            │ ◄── c1.x is ALSO 99!║
║  └─────────────────┘            └──────────────────────┘                     ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

| Feature | `struct` (Structure) | `class` (Class) |
|---------|---------------------|-----------------|
| **Type Category** | **Value Type** (Allocated on **Stack**) | **Reference Type** (Object allocated on **Heap**) |
| **Can it be `null`?** | ❌ No (unless wrapped in `Nullable<T>` / `?`) | ✅ Yes (`null` by default) |
| **Inheritance?** | ❌ Cannot inherit from another `struct` or `class` (Can only implement `interface`s!) | ✅ Supports full class inheritance |
| **`readonly struct`** *(C# 8.0+)* | Guarantees all fields & properties of the struct are `readonly` (immutable)! | N/A |

---

## 4. 🌍 `System.Object` Class, Boxing & Unboxing

### `System.Object` (`object`) — The Ultimate Parent of Everything!
Every single class, structure, enum, and array in C# automatically inherits from **`System.Object`** (keyword: `object`).
It provides **4 built-in methods** to every variable in C#:
1. **`Equals(object obj)`** *(virtual)* — Checks if two references point to the same object (can be overridden to compare field values).
2. **`GetHashCode()`** *(virtual)* — Returns a numeric hash code for hash-based collections.
3. **`ToString()`** *(virtual)* — Returns the string representation of the object (defaults to `Namespace.ClassName`; frequently overridden!).
4. **`GetType()`** — Returns the exact runtime type metadata (`System.Int32`, `Employee`, etc.).

### Animation: Boxing (Value $\rightarrow$ Reference) & Unboxing (Reference $\rightarrow$ Value)

```
┌────────────────────────────────────────────────────────────────────────────┐
│  📦 BOXING (Implicit): Converting a Value Type (Stack) into 'object' (Heap)│
│                                                                            │
│     int x = 10;                  object obj = x;                           │
│     STACK                        STACK                HEAP                 │
│     ┌──────────┐                 ┌──────────────┐     ┌──────────────┐     │
│     │ x = 10   │ ──(Boxing)────► │ obj = 0x900 ─┼────►│ Boxed int: 10│     │
│     └──────────┘                 └──────────────┘     └──────────────┘     │
├────────────────────────────────────────────────────────────────────────────┤
│  📤 UNBOXING (Explicit): Extracting Value Type back from 'object' (Heap)   │
│                                                                            │
│     int y = (int)obj;                                                      │
│     HEAP (0x900)                 STACK                                     │
│     ┌──────────────┐             ┌──────────┐                              │
│     │ Boxed int: 10│ ─(int)obj─► │ y = 10   │                              │
│     └──────────────┘             └──────────┘                              │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## 5. 🧬 Generics (`<T>`, Multiple Parameters & Constraints)

### Why Generics?
What if you want a class (`User<T>`) or method that can work with `int`, `double`, `string`, or `Employee` **without writing duplicate code** and **without the performance penalty of Boxing/Unboxing `object`**?
You use **Generics (`<T>`)** — where `T` is a placeholder type decided when you create the object or call the method!

```csharp
// 1. Generic Class with 2 Type Parameters <T1, T2> and a Constraint!
// 'where T1 : class' forces T1 to be a Reference Type!
public class User<T1, T2> where T1 : class
{
    public T1 RegistrationStatus;
    public T2 Age;
}

// 2. Generic Method inside a normal class:
public class Sample
{
    public void PrintData<T>(T obj)
    {
        System.Console.WriteLine("Data: " + obj);
    }
}

class Program
{
    static void Main()
    {
        User<string, int> u1 = new User<string, int>();
        u1.RegistrationStatus = "Active";
        u1.Age = 25;

        Sample s = new Sample();
        s.PrintData<int>(100);       // T becomes int
        s.PrintData<string>("Hello"); // T becomes string
    }
}
```

**Common Generic Constraints (`where T : ...`):**
- `where T : struct` $\rightarrow$ Must be a Value Type (`int`, `bool`, custom `struct`).
- `where T : class` $\rightarrow$ Must be a Reference Type (`string`, any class).
- `where T : new()` $\rightarrow$ Must have a public parameterless constructor.
- `where T : BaseClassName` or `where T : IInterfaceName` $\rightarrow$ Must inherit from that class or implement that interface.

---

## 6. ❓ Handling `null`: Nullable Types (`?`), `??` and `?.`

By default, Value Types (`int`, `bool`, `double`) **cannot store `null`**. To allow a Value Type to hold `null` (for example, an optional `NoOfChildren` database column), wrap it in `Nullable<T>` or add a question mark **`int?`**!

```
┌─────────────────────────────────────────────────────────────────────────┐
│  1. NULLABLE VALUE TYPE (int?)                                          │
│     int? children = null;                                               │
│     • children.HasValue  ──► returns false (if null) or true            │
│     • children.Value     ──► returns the actual int value               │
├─────────────────────────────────────────────────────────────────────────┤
│  2. NULL-COALESCING OPERATOR (??) — "Fallback if null!"                 │
│     int result = children ?? 0;                                         │
│     • If 'children' is NOT null ──► returns children's value            │
│     • If 'children' IS null     ──► returns 0 (the right-hand fallback!)│
├─────────────────────────────────────────────────────────────────────────┤
│  3. NULL-PROPAGATION / CONDITIONAL OPERATOR (?.) — "Safe Dot!"          │
│     Console.WriteLine(person?.Age);                                     │
│     • If 'person' is null ──► Safely evaluates to null (NO CRASH!) 🛡️   │
│     • Without '?.'        ──► Crashes with NullReferenceException! 💥   │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. 🔧 Extension Methods, `var` vs. `dynamic` & Inner Classes

### 1. Extension Methods (C# 3.0+)
Allows you to **inject new methods into an existing class or struct** (even `sealed` classes like `string` or `int`, or classes you don't own the source code for!) **without modifying or inheriting the original class**!
- **3 Rules:** Must be inside a **`static class`**, must be a **`static` method**, and the first parameter must have the **`this` keyword** (`this Product p`).

```csharp
public static class ProductExtensions // 1. Static Class
{
    // 2. Static Method + 3. 'this Product p' as first parameter!
    public static double GetDiscount(this Product p)
    {
        return p.Cost * 10 / 100;
    }
}

// Usage in Main():
Product prod = new Product() { Cost = 1000 };
double disc = prod.GetDiscount(); // Called just like an instance method on Product!
```

### 2. `var` (Implicitly Typed) vs. `dynamic` (Dynamically Typed)

| Feature | `var` (C# 3.0+) | `dynamic` (C# 4.0+) |
|---------|----------------|---------------------|
| **When is the type decided?** | **Compile-Time!** (`var x = 10;` is compiled as `int x = 10;`) | **Run-Time!** (Checked by CLR while running) |
| **Can it change data type later?** | ❌ **NO!** (`x = "Hello";` $\rightarrow$ Compiler Error!) | ✅ **YES!** (`dynamic d = 10; d = "Hello";` is valid!) |
| **IntelliSense Support?** | ✅ Full IntelliSense | ❌ No compile-time IntelliSense / type checking |

### 3. Inner Classes (Nested Classes)
A class declared **inside another class** (`OuterClass.InnerClass`). Useful for helper classes that only make sense in the context of the outer class.

---

## 8. 🗑️ Garbage Collection (Generations 0, 1, 2), Destructors & `IDisposable`

### Animation: How CLR's Garbage Collector Uses Generations (Gen 0, Gen 1, Gen 2)

As your program runs, the Heap fills up with objects. When an object has **no reference variables pointing to it** (an **Unreferenced Object**), the **Garbage Collector (GC)** deletes it to free RAM. To be super fast, GC divides the Managed Heap into **3 Generations**:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  🌱 GENERATION 0 (Short-Lived / Brand New Objects — Checked Most Frequently!)│
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                                    │
│  │ New Obj1 │  │ New Obj2 │  │ New Obj3 │  ◄── All new objects start in Gen 0│
│  │ (Active) │  │ (Dead ❌) │  │ (Active) │                                    │
│  └────┬─────┘  └──────────┘  └────┬─────┘                                    │
│       │            🗑️ Deleted!    │                                          │
│       ▼ (Survives GC!)            ▼ (Survives GC!)                           │
├──────────────────────────────────────────────────────────────────────────────┤
│  🌿 GENERATION 1 (Medium-Lived Objects — Buffer Between Gen 0 & Gen 2)       │
│  ┌──────────┐                ┌──────────┐                                    │
│  │   Obj1   │                │   Obj3   │                                    │
│  └────┬─────┘                └──────────┘                                    │
│       ▼ (Survives another GC pass!)                                          │
├──────────────────────────────────────────────────────────────────────────────┤
│  🌳 GENERATION 2 (Long-Lived Objects — Static data, App-wide singletons)     │
│  ┌──────────┐  (Checked least frequently because these objects stay alive!)  │
│  │   Obj1   │                                                                │
│  └──────────┘                                                                │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Destructors (`~ClassName`) vs. `IDisposable` (`Dispose()` & `using`)

Why do we need `IDisposable` if we already have Garbage Collection?
Because GC only cleans **Managed Memory** (C# objects), and runs at an unpredictable time in the future. If your class opens **Unmanaged Resources** (Database Connections, Open Files on disk), you want to close them **immediately and deterministically**!

| Feature | Destructor (`~Sample()`) | `IDisposable.Dispose()` + `using` |
|---------|-------------------------|-----------------------------------|
| **Syntax** | `~Sample() { /* cleanup */ }` | `public void Dispose() { /* cleanup */ }` |
| **When does it run?** | **Unpredictable!** Automatically called by GC right before object is destroyed at the end of app/GC cycle. | **Immediate!** Automatically called at the closing brace `}` of a **`using` block** (or end of scope with `using` declaration)! |

```csharp
using System;

public class DatabaseSample : IDisposable
{
    public DatabaseSample()
    {
        Console.WriteLine("Database connected!");
    }

    public void ReadData()
    {
        Console.WriteLine("Reading records...");
    }

    // Automatically called at the end of 'using' block!
    public void Dispose()
    {
        Console.WriteLine("Database connection closed & unmanaged memory freed immediately!");
    }
}

class Program
{
    static void Main()
    {
        // Classic 'using' block (or C# 8.0+ 'using DatabaseSample db = new DatabaseSample();')
        using (DatabaseSample db = new DatabaseSample())
        {
            db.ReadData();
        } // 🧹 db.Dispose() is GUARANTEED to run right here at the closing brace '}'!
    }
}
```

---

## 9. 📡 Delegates, Events, Lambdas, `Func`, `Action`, `Predicate` & Switch Expressions

### What is a Delegate?
A **Delegate** is a **type-safe object that holds a reference (pointer) to one or more methods**!
- **Single-Cast Delegate:** Points to **1 method** and can return a value.
- **Multi-Cast Delegate (`+=`):** Points to **multiple methods** and invokes all of them sequentially in a single call!

```mermaid
flowchart LR
    D["📡 Multicast Delegate Object\nmyDelegate += Add;\nmyDelegate += Multiply;"] -->|"1. Invokes First"| M1["➕ void Add(10, 5)\nPrints: 15"]
    D -->|"2. Invokes Second"| M2["✖️ void Multiply(10, 5)\nPrints: 50"]
```

### Evolution of Inline Methods: Anonymous Methods $\rightarrow$ Lambda Expressions (`=>`)

Instead of writing a separate named method just to attach to a delegate or event, you can write an **inline Lambda Expression** using `(parameters) => expression_or_body`!

### Built-In Predefined Delegates: `Func`, `Action`, `Predicate`

You almost never need to declare a custom `delegate` keyword yourself because .NET gives you **3 built-in generic delegates**:

| Predefined Delegate | Return Type | Parameters | Lambda Example |
|--------------------|------------|------------|----------------|
| **`Func<TIn..., TResult>`** | **Returns a value** of type `TResult` (the LAST generic type parameter!) | 0 to 16 input parameters | `Func<int, int, int> add = (a, b) => a + b;` |
| **`Action<TIn...>`** | **`void`** (Returns NOTHING!) | 0 to 16 input parameters | `Action<string> greet = (name) => Console.WriteLine("Hi " + name);` |
| **`Predicate<T>`** | Always returns **`bool`** (`true` / `false`) | Strictly **1 input parameter** of type `T` | `Predicate<int> isEven = (n) => n % 2 == 0;` |

### Events (Publisher — Subscriber Pattern)
An **Event** (`public event MyDelegateType MyEvent;`) wraps a delegate so that:
- The **Publisher Class** owns the event and is the **ONLY class allowed to raise/invoke it**.
- **Subscriber Classes** outside can only subscribe (`+=`) or unsubscribe (`-=`)!

```csharp
using System;

// 1. Publisher Class
public class Publisher
{
    // Auto-implemented Event using built-in Func/Action or EventHandler
    public event Action<int, int> myEvent;

    public void RaiseEvent(int a, int b)
    {
        // Invoke event safely using '?.' (if at least 1 subscriber is attached)
        myEvent?.Invoke(a, b);
    }
}

// 2. Subscriber Class
class Program
{
    static void Main()
    {
        Publisher pub = new Publisher();

        // Subscribe to the event using a Lambda Expression (=>)!
        pub.myEvent += (a, b) => Console.WriteLine("Addition Result: " + (a + b));
        pub.myEvent += (a, b) => Console.WriteLine("Multiplication Result: " + (a * b));

        // Publisher triggers the event -> Both subscribers run automatically!
        pub.RaiseEvent(10, 20);
    }
}
```

### Expression-Bodied Members (C# 6/7+) & Switch Expressions (C# 8.0+)
- **Expression-Bodied Method/Property:** One-line shorthand using `=>`:
  ```csharp
  public int GetSquare(int n) => n * n;
  ```
- **Switch Expression (C# 8.0+):** Concise, expression-based replacement for verbose `switch-case` blocks:
  ```csharp
  int operation = 1;
  string result = operation switch
  {
      1 => "Customer",
      2 => "Employee",
      3 => "Supplier",
      _ => "No Case Available" // '_' is the discard/default case!
  };
  ```

---

*⬅️ Back to [Part 5: Type Conversion, Constructors, Properties, Inheritance & Interfaces](./CSharp_Complete_Notes_Part5.md) | 📖 Continue to [Part 7: Arrays, Collections, Anonymous Types, Tuples, LINQ, Strings, DateTime, Math & Regex →](./CSharp_Complete_Notes_Part7.md)*
