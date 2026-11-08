# 📘 C# Complete Beginner Notes — Part 5: Type Conversion, Constructors, Properties, Indexers, Inheritance, Abstract Classes & Interfaces

> [!TIP] This part covers the **4 Pillars of Object-Oriented Programming** in C#: **Encapsulation** (Properties/Constructors), **Inheritance**, **Polymorphism** (Overloading/Overriding), and **Abstraction** (Abstract Classes & Interfaces)!

---

## 📑 Table of Contents
1. [Type Conversion in C#](#1--type-conversion-in-c)
2. [Constructors & Object Initializers](#2--constructors--object-initializers)
3. [Properties (`get` / `set`) & Auto-Properties](#3--properties-get--set--auto-properties)
4. [Indexers (`this[int index]`)](#4--indexers-thisint-index)
5. [Inheritance & the `base` Keyword](#5--inheritance--the-base-keyword)
6. [Method Hiding (`new`) vs. Method Overriding (`virtual` / `override`) & `sealed`](#6--method-hiding-new-vs-method-overriding-virtual--override--sealed)
7. [Abstraction: Abstract Classes & Abstract Methods](#7--abstraction-abstract-classes--abstract-methods)
8. [Interfaces, Multiple Inheritance & Explicit Implementation](#8--interfaces-multiple-inheritance--explicit-implementation)

---

## 1. 🔄 Type Conversion in C#

Because C# is a **strongly-typed language**, you cannot directly store a value of one data type into a variable of another incompatible type without converting it first! There are **4 ways** to convert types in C#:

```mermaid
flowchart TD
    TC["🔄 4 Ways of Type Conversion in C#"] --> C1["1. Implicit Casting\n(Small ──► Big Type)\nAutomatic & Zero Data Loss!"]
    TC --> C2["2. Explicit Casting (type)val\n(Big ──► Small Type)\nManual & Risk of Data Loss!"]
    TC --> C3["3. Parse / TryParse\n(string ──► Any Primitive Type)\nSpecifically for text-to-number!"]
    TC --> C4["4. Convert Class Methods\n(Any Type ──► Any Type)\nSystem.Convert.ToInt32(), etc."]
```

### Animation: Implicit Casting (Cup to Bucket) vs. Explicit Casting (Bucket to Cup)

```
╔══════════════════════════════════════════════════════════════════════════╗
║  1. 🟢 IMPLICIT CASTING (Automatic: Smaller Type ──► Larger Type)        ║
╠══════════════════════════════════════════════════════════════════════════╣
║                                                                          ║
║    sbyte a = 10;     (1 Byte Cup)      int b = a;     (4 Byte Bucket)    ║
║       ┌──────┐                         ┌──────────────────┐              ║
║       │  10  │  ──── Pour Safely ────► │        10        │  ✅ Safe!    ║
║       └──────┘                         └──────────────────┘              ║
║    Hierarchy: sbyte ──► short ──► int ──► long ──► float ──► double      ║
╠══════════════════════════════════════════════════════════════════════════╣
║  2. 🟠 EXPLICIT CASTING (Manual: Larger Type ──► Smaller Type)           ║
╠══════════════════════════════════════════════════════════════════════════╣
║                                                                          ║
║    float a = 10.75F;                   int b = (int)a;                   ║
║    ┌──────────────┐                    ┌──────────┐                      ║
║    │   10 . 75    │  ── (int)a ──────► │    10    │  ⚠️ .75 SPILLED!     ║
║    └──────────────┘                    └──────────┘  (Decimal lost!)     ║
║                                                                          ║
║    int x = 500;                        byte y = (byte)x; (Max is 255!)   ║
║    ┌──────────────┐                    ┌──────────┐                      ║
║    │     500      │  ── (byte)x ─────► │   244    │  ⚠️ OVERFLOW!        ║
║    └──────────────┘                    └──────────┘  (500 - 256 = 244!)  ║
╚══════════════════════════════════════════════════════════════════════════╝
```

### `Parse()` vs. `TryParse()` vs. `Convert` Methods

When reading user input from `Console.ReadLine()`, the input is ALWAYS a `string`. How should you convert `"100"` or `"abc"` into an `int`?

```
┌────────────────────────────────────────────────────────────────────────────┐
│  🎬 What happens if the user types "Hello" instead of a number?            │
│                                                                            │
│  1. int.Parse("Hello")                                                     │
│     ──► 💥 CRASHES with FormatException!                                   │
│                                                                            │
│  2. bool ok = int.TryParse("Hello", out int n)                             │
│     ──► 🛡️ SAFE! Does NOT crash!                                           │
│         Returns ok = false, and sets n = 0 (default value)!                │
│     If user typed "45":                                                    │
│         Returns ok = true, and sets n = 45! ✅                             │
│                                                                            │
│  3. Convert.ToInt32(null) vs int.Parse(null)                               │
│     • Convert.ToInt32(null) ──► Returns 0 safely! ✅                       │
│     • int.Parse(null)       ──► 💥 Crashes with ArgumentNullException!     │
└────────────────────────────────────────────────────────────────────────────┘
```

| Conversion Method | Converts To C# Type | CTS Method Name |
|-------------------|--------------------|-----------------|
| `Convert.ToSByte(val)` / `Convert.ToByte(val)` | `sbyte` / `byte` | `ToSByte` / `ToByte` |
| `Convert.ToInt16(val)` / `Convert.ToUInt16(val)` | `short` / `ushort` | `ToInt16` / `ToUInt16` |
| **`Convert.ToInt32(val)`** / `Convert.ToUInt32(val)` | **`int`** / `uint` | **`ToInt32`** / `ToUInt32` |
| `Convert.ToInt64(val)` / `Convert.ToUInt64(val)` | `long` / `ulong` | `ToInt64` / `ToUInt64` |
| `Convert.ToSingle(val)` / `Convert.ToDouble(val)` | `float` / `double` | `ToSingle` / `ToDouble` |
| `Convert.ToDecimal(val)` | `decimal` | `ToDecimal` |
| `Convert.ToChar(val)` / `Convert.ToString(val)` / `Convert.ToBoolean(val)` | `char` / `string` / `bool` | `ToChar` / `ToString` / `ToBoolean` |

```csharp
class TypeConversionDemo
{
    static void Main()
    {
        // 1. Implicit Casting (int -> double)
        int num = 100;
        double d = num; // 100.0 (Automatic)

        // 2. Explicit Casting (double -> int)
        double price = 99.95;
        int wholePrice = (int)price; // 99 (.95 is truncated)

        // 3. TryParse (Best practice for user input!)
        System.Console.Write("Enter age: ");
        string input = System.Console.ReadLine();

        bool isConverted = int.TryParse(input, out int age);
        if (isConverted)
            System.Console.WriteLine("Valid Age: " + age);
        else
            System.Console.WriteLine("Invalid number entered!");
    }
}
```

---

## 2. 🏗️ Constructors & Object Initializers

### What is a Constructor?
A **Constructor** is a special method inside a class that has the **EXACT SAME NAME as the class**, has **NO return type** (not even `void`), and runs **automatically** the moment an object is created with `new`!
- **Main Purpose:** To initialize fields of the object with starting values.

### Instance Constructor vs. Static Constructor

```
┌─────────────────────────────────────────┬─────────────────────────────────────────┐
│  📦 INSTANCE CONSTRUCTOR                │  ⚡ STATIC CONSTRUCTOR                  │
├─────────────────────────────────────────┼─────────────────────────────────────────┤
│  public Employee(int id, string name)   │  static Employee()                      │
│  {                                      │  {                                      │
│      this.empID = id;                   │      companyName = "Microsoft";         │
│      this.empName = name;               │  }                                      │
│  }                                      │                                         │
├─────────────────────────────────────────┼─────────────────────────────────────────┤
│  • Initializes INSTANCE fields          │  • Initializes STATIC fields            │
│  • Runs EVERY TIME you write 'new'      │  • Runs ONLY ONCE in the entire program │
│    (3 objects = runs 3 times!)          │    (when the class is first accessed!)  │
│  • Can have parameters & be overloaded  │  • NO parameters & NO access modifiers! │
└─────────────────────────────────────────┴─────────────────────────────────────────┘
```

### Constructor Overloading, Constructor Chaining (`: this(...)`) & Object Initializer

```csharp
public class Employee
{
    public int empID;
    public string empName;
    public string job;
    public static string companyName;

    // 1. Static Constructor (Runs ONCE automatically before everything else!)
    static Employee()
    {
        companyName = "ABC Industries";
    }

    // 2. Parameterless Constructor
    public Employee()
    {
        this.empID = 1;
    }

    // 3. Parameterized Constructor #1 (Chains to Parameterless Constructor first via ': this()')
    public Employee(int empID, string empName) : this()
    {
        this.empID = empID;
        this.empName = empName;
    }

    // 4. Parameterized Constructor #2 (Chains to Constructor #1 via ': this(empID, empName)')
    public Employee(int empID, string empName, string job) : this(empID, empName)
    {
        this.job = job;
    }
}

class Program
{
    static void Main()
    {
        // Calling Parameterized Constructor:
        Employee e1 = new Employee(101, "Scott", "Manager");

        // C# 3.0+ OBJECT INITIALIZER Syntax { prop = value }
        // Runs the constructor FIRST, then assigns additional fields/properties!
        Employee e2 = new Employee() { empID = 102, empName = "Allen", job = "Developer" };
    }
}
```

> [!NOTE] **What is a `private` Constructor?**
> If a class has ONLY a `private` constructor, **no outside class can create an object (`new`) of that class** (and it cannot be inherited). This is used for utility classes that only have `static` members or in the **Singleton Design Pattern**.

---

## 3. 🛡️ Properties (`get` / `set`) & Auto-Properties

### Why Properties Instead of `Get___()` and `Set___()` Methods?
In Part 4, we wrote two separate methods (`GetCost()` and `SetCost(val)`) for every private field. **Properties** combine both into a single, clean syntax that **looks like a field** when you use it, but **acts like a method** underneath!

```
                      p1.Tax = 500;          Console.WriteLine(p1.Tax);
                            │                                 ▲
                            ▼                                 │
              ┌───────────────────────────────────────────────┴───┐
              │  public double Tax                                │
              │  {                                                │
              │      set { if (value >= 0) _tax = value; } ◄── 'value' keyword holds 500!
              │      get { return _tax; }                         │
              │  }                                                │
              └───────────────────────────────┬───────────────────┘
                                              ▼
                                    🔒 private double _tax;
```

### The 4 Flavors of Properties in C#

| Property Type | Syntax Example | When to Use |
|--------------|---------------|-------------|
| **1. Full Property** *(with validation)* | `private double _cost;`<br>`public double Cost { set { if (value >= 0) _cost = value; } get { return _cost; } }` | When you need **validation logic** or calculations inside `set` or `get`. |
| **2. Read-Only Property** | `public double Tax { get { return _tax; } }` *(No `set` accessor!)* | Outside classes can **read** the value, but **cannot modify** it. |
| **3. Write-Only Property** | `public string Password { set { _password = value; } }` *(No `get` accessor!)* | Outside classes can **set** the value, but **cannot read** it back. |
| **4. Auto-Implemented Property** *(C# 3.0+)* | `public string ProductName { get; set; } = "Default";`<br>`public int ID { get; private set; }` | When **no custom validation** is needed! C# automatically creates a hidden private field in the background. |

---

## 4. 🗂️ Indexers (`this[int index]`)

### Simple Explanation
An **Indexer** lets you access elements of a private array inside an object using **array brackets `obj[0]`** directly on the object variable itself!
- Defined using the **`this` keyword** followed by square brackets: `public string this[int index]`.
- Just like properties, indexers have `set` and `get` accessors, and **can be overloaded** (e.g., `this[int index]` and `this[string name]`).

```csharp
public class Car
{
    // Private array of 3 brand names hidden inside the Car class
    private string[] _brands = new string[] { "BMW", "Skoda", "Honda" };
    private string[] _names  = new string[] { "X1",  "Laura", "Civic" };

    // 1. Indexer with 'int' index: c[0]
    public string this[int index]
    {
        set { this._brands[index] = value; }
        get { return this._brands[index]; }
    }

    // 2. Overloaded Indexer with 'string' index: c["First"]
    public string this[string indexName]
    {
        get
        {
            return this._names[System.Array.IndexOf(this._brands, indexName)];
        }
    }
}

class Program
{
    static void Main()
    {
        Car c = new Car();
        System.Console.WriteLine(c[0]);      // Calls get of int indexer -> Output: BMW
        c[0] = "Audi";                       // Calls set of int indexer -> Changes "BMW" to "Audi"
        System.Console.WriteLine(c["Honda"]); // Calls get of string indexer -> Output: Civic
    }
}
```

---

## 5. 🧬 Inheritance & the `base` Keyword

### What is Inheritance? ("IS-A" Relationship)
**Inheritance** allows a **Child Class (Derived / Sub Class)** to automatically inherit and reuse all non-private fields, properties, and methods of a **Parent Class (Base / Super Class)** using the colon `:` syntax: `class ChildClass : ParentClass`.

```mermaid
flowchart TD
    subgraph Single["1. Single Inheritance"]
        P1["Employee (Parent)"] --> C1["Manager (Child)"]
    end

    subgraph MultiLevel["2. Multi-Level Inheritance"]
        P2["Person"] --> M2["Employee"] --> C2["Manager"]
    end

    subgraph Hierarchical["3. Hierarchical Inheritance"]
        P3["Employee"] --> C3A["Manager"]
        P3 --> C3B["SalesMan"]
    end
```

> [!WARNING] **Does C# Support Multiple Inheritance with Classes?**
> ❌ **NO!** A class in C# **cannot inherit from two parent classes** at the same time (to avoid ambiguity when both parents have a method with the same name — the "Diamond Problem").
> ✅ However, C# **DOES** support **Multiple Inheritance using Interfaces**!

### Animation: How a Child Class Object Looks in Heap Memory & Constructor Order (`base`)

When you write `Manager mgr = new Manager(101, "Scott", "NY", "Accounting");`, **ONE single object** is created on the Heap containing **both** the `Employee` (parent) fields AND the `Manager` (child) fields!
Furthermore, the **Parent Class Constructor ALWAYS executes first**, followed by the Child Class Constructor!

```
Code:   Manager mgr = new Manager(101, "Scott", "New York", "Accounting");

┌──────────────────────────────────────────────────────────────────────┐
│                   SINGLE 'Manager' OBJECT IN HEAP                    │
├──────────────────────────────────────────────────────────────────────┤
│  🧬 Inherited from Parent Class (Employee):                          │
│     • EmpID    = 101           ◄── Initialized FIRST by              │
│     • EmpName  = "Scott"           base(empID, empName, location)    │
│     • Location = "New York"                                          │
├──────────────────────────────────────────────────────────────────────┤
│  ➕ Defined in Child Class (Manager):                                │
│     • DepartmentName = "Accounting" ◄── Initialized SECOND by        │
│                                         Manager's constructor!       │
└──────────────────────────────────────────────────────────────────────┘
```

### What is the `base` Keyword Used For?
1. **`base.FieldName` / `base.MethodName()`:** Accesses the Parent class's members from inside the Child class.
2. **`: base(arg1, arg2)` on a Child Constructor:** Passes arguments up to the Parent class's parameterized constructor!

```csharp
public class Employee // Parent Class
{
    public int EmpID { get; set; }
    public string EmpName { get; set; }

    public Employee(int empID, string empName)
    {
        this.EmpID = empID;
        this.EmpName = empName;
    }
}

public class Manager : Employee // Child Class inherits from Employee
{
    public string DepartmentName { get; set; }

    // Calls Parent Constructor FIRST using ': base(empID, empName)'
    public Manager(int empID, string empName, string departmentName) : base(empID, empName)
    {
        this.DepartmentName = departmentName;
    }
}
```

---

## 6. 🎭 Method Hiding (`new`) vs. Method Overriding (`virtual` / `override`) & `sealed`

Suppose both the Parent class (`Employee`) and Child class (`Manager`) define a method with the **exact same signature** (`GetHealthInsuranceAmount()`). There are **two ways** to do this, and they behave very differently when using a **Parent Reference pointing to a Child Object** (`Employee e = new Manager();`)!

### Animation: Method Hiding (`new`) vs. Method Overriding (`virtual` + `override`)

```
Suppose we hold a Child Object using a Parent Reference Variable:
      Employee emp = new Manager();
      emp.GetHealthInsuranceAmount(); // ❓ Which method runs: Employee's or Manager's?

╔══════════════════════════════════════════════════════════════════════════════╗
║  CASE 1: METHOD HIDING (Parent: normal method | Child: 'new' keyword)        ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  Decided at COMPILE-TIME based on the REFERENCE VARIABLE TYPE (Employee)!    ║
║                                                                              ║
║   [ Employee emp ] ──► Looks at variable type 'Employee'                     ║
║                    ──► Runs Employee.GetHealthInsuranceAmount()! ($500)      ║
║                        (Child's 'new' method is IGNORED!)                    ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  CASE 2: METHOD OVERRIDING (Parent: 'virtual' | Child: 'override') ⭐        ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  Decided at RUN-TIME based on the ACTUAL OBJECT in Heap (Manager)!           ║
║  (This is called Runtime Polymorphism / Dynamic Polymorphism!)               ║
║                                                                              ║
║   [ Employee emp ] ──► Checks actual Heap Object: "It's a Manager!"          ║
║                    ──► Runs Manager.GetHealthInsuranceAmount()! ($1,500) ✅  ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

```csharp
public class Employee
{
    // Marked 'virtual' so child classes are given permission to override it!
    public virtual string GetHealthInsuranceAmount()
    {
        return "Health Insurance Amount is: $500";
    }
}

public class Manager : Employee
{
    // 'override' replaces/extends the parent's virtual method at runtime!
    public override string GetHealthInsuranceAmount()
    {
        System.Console.WriteLine(base.GetHealthInsuranceAmount()); // Optionally call parent's version too
        return "Additional Manager Coverage: $1000";
    }
}
```

### What are `sealed` Classes and `sealed` Methods?
- **`sealed class ClassName`:** Prevents any class from inheriting from it! (`class Child : SealedParent` $\rightarrow$ ❌ Compiler Error!).
- **`sealed override void MethodName()`:** Can only be applied to an `override` method in a child class; prevents any grandchild class from overriding that method further!

---

## 7. 🎨 Abstraction: Abstract Classes & Abstract Methods

### What is an Abstract Class?
Sometimes a Parent class (like `Person` or `Employee` or `Shape`) is too general to exist on its own in the real world — you only ever create specific child objects like `Manager`, `SalesMan`, or `Circle`.
- Marking a class **`abstract`** means: **"You CANNOT instantiate (`new`) this class directly! You can only inherit from it!"**
- An abstract class can contain **both normal (non-abstract) methods/fields** AND **`abstract` methods**.

### What is an `abstract` Method?
An **`abstract` method** is a method with **NO body** (`public abstract double GetBonus();`) declared inside an `abstract` class.
- **Rule:** Every non-abstract Child class that inherits from the abstract class **MUST implement (`override`) all abstract methods** of the parent!

```csharp
public abstract class Employee // ❌ Cannot do: new Employee()!
{
    public int EmpID { get; set; }
    public string EmpName { get; set; }

    // Abstract Method: NO body! Child classes are FORCED to implement this!
    public abstract string GetHealthInsuranceAmount();
}

public class Manager : Employee
{
    // ✅ Mandatory override of the parent's abstract method!
    public override string GetHealthInsuranceAmount()
    {
        return "Manager Health Insurance: $1500";
    }
}
```

---

## 8. 🔌 Interfaces, Multiple Inheritance & Explicit Implementation

### What is an Interface?
An **Interface** is a **100% pure contract** (`interface IEmployee`). Historically in C#, an interface contains **ONLY declarations** of methods, properties, indexers, and events (no fields, no constructors), and every class that implements the interface **must provide the body for every member**!
*(By convention, all interface names start with a capital **`I`**, like `IEmployee`, `ITaxable`).*

### Abstract Class vs. Interface (Classic Interview Question!)

| Feature | `abstract class` | `interface` |
|---------|-----------------|-------------|
| **Keyword** | `abstract class Employee` | `interface IEmployee` |
| **Can you create an object (`new`)?** | ❌ No (Can only create reference variables) | ❌ No (Can only create reference variables) |
| **Instance Fields allowed?** | ✅ **Yes!** Can have normal fields & constructors | ❌ **No instance fields** & **No constructors**! |
| **Method Bodies?** | Can have **both** normal methods (with body) and `abstract` methods (no body) | Traditionally **all methods are abstract** (no body, public by default) *(C# 8.0+ added optional Default Interface Methods)* |
| **Multiple Inheritance?** | ❌ A class can inherit from **ONLY 1 class** | ✅ A class can implement **MULTIPLE interfaces** (`class Manager : IEmployee, IPerson`)! |

### Dynamic Polymorphism & Multiple Inheritance with Interfaces

```mermaid
flowchart TD
    I1["🔌 interface IEmployee\n+ GetHealthInsurance()"] --> M["👔 class Manager"]
    I2["🔌 interface IPerson\n+ DateOfBirth { get; set; }"] --> M
    
    REF["🔌 Interface Reference Variable:\nIEmployee emp;\n──────────────────────────────\nemp = new Manager();   ──► Calls Manager's method!\nemp = new SalesMan();  ──► Calls SalesMan's method!"]
```

### What is Explicit Interface Implementation?
What if a class implements **two interfaces** (`IInterface1` and `IInterface2`), and **BOTH interfaces have a method with the exact same name** (`void Method1()`)?
You use **Explicit Interface Implementation** (`void IInterface1.Method1()`) — no `public` keyword, prefixed with the interface name, and called via the interface reference variable!

```csharp
public interface IInterface1
{
    void Method1();
}

public interface IInterface2
{
    void Method1(); // Same method name!
}

// Multiple Inheritance with Interfaces!
public class Sample : IInterface1, IInterface2
{
    // Explicit Implementation for IInterface1 (Notice: NO 'public' keyword!)
    void IInterface1.Method1()
    {
        System.Console.WriteLine("IInterface1.Method1 executed");
    }

    // Explicit Implementation for IInterface2
    void IInterface2.Method1()
    {
        System.Console.WriteLine("IInterface2.Method1 executed");
    }
}

class Program
{
    static void Main()
    {
        // Called through the respective Interface reference variable!
        IInterface1 ref1 = new Sample();
        ref1.Method1(); // Output: IInterface1.Method1 executed

        IInterface2 ref2 = new Sample();
        ref2.Method1(); // Output: IInterface2.Method1 executed
    }
}
```

---

*⬅️ Back to [Part 4: OOP Basics, Classes, Objects, Fields & Methods](./CSharp_Complete_Notes_Part4.md) | 📖 Continue to [Part 6: Namespaces, Structs, Boxing, Generics, Null Handling, GC/IDisposable, Delegates, Events & Lambdas →](./CSharp_Complete_Notes_Part6.md)*
