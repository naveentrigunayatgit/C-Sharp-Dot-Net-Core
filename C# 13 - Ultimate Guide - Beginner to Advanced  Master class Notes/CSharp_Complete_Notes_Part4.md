# 📘 C# Complete Beginner Notes — Part 4: OOP Basics, Classes, Objects, Fields & Methods

> [!TIP] Object-Oriented Programming (OOP) is how real-world C# software is built! Every section below uses **Stack vs. Heap memory animations** so you can visually trace where your classes, objects, fields, and methods live in RAM.

---

## 📑 Table of Contents
1. [Understanding OOP, Classes & Objects](#1--understanding-oop-classes--objects)
2. [Stack vs. Heap Memory: Reference Variables & Objects](#2--stack-vs-heap-memory-reference-variables--objects)
3. [Understanding Fields & Access Modifiers](#3--understanding-fields--access-modifiers)
4. [`static`, `const`, `readonly` Fields & Local Constants](#4--static-const-readonly-fields--local-constants)
5. [Understanding Methods & Encapsulation](#5--understanding-methods--encapsulation)
6. [`this` Keyword & `static` Methods](#6--this-keyword--static-methods)
7. [Default Arguments, Named Arguments & Method Overloading](#7--default-arguments-named-arguments--method-overloading)
8. [Parameter Modifiers: Default, `ref`, `out`, `in`, `params` & `ref` Returns](#8--parameter-modifiers-default-ref-out-in-params--ref-returns)
9. [Local Functions, Static Local Functions & Recursion](#9--local-functions-static-local-functions--recursion)

---

## 1. 🧱 Understanding OOP, Classes & Objects

### Why OOP?
In small programs, writing all code inside `Main()` is fine. But in a real project (like a Banking App with Customers, Accounts, Loans, Employees), dumping thousands of lines into one place is a nightmare!
**Object-Oriented Programming (OOP)** solves this by organizing code around **real-world entities** using **Classes** and **Objects**.

```mermaid
flowchart LR
    subgraph ClassLibrary["📦 Class Library (.dll)\nCompiled Blueprint — Cannot run alone!"]
        CL["public class Customer\n────────────────────\n• customerID\n• customerName\n• GetDetails()"]
    end

    subgraph ConsoleApp["🚀 Console / Web App (.exe)\nHas static void Main() — Entry Point!"]
        M["Main()\n────────────────────\nCustomer c1 = new Customer();\nCustomer c2 = new Customer();"]
    end

    ClassLibrary -->|"Add Reference"| ConsoleApp
```

> [!IMPORTANT] **Class Library (`.dll`) vs. Executable (`.exe`):**
> - **Console App (`.exe`):** Has `Main()`, can be executed directly by the user.
> - **Class Library (`.dll` — Dynamic Link Library):** Contains reusable classes (like `Customer`, `Product`) WITHOUT a `Main()` method. It **cannot run on its own** — you reference it inside one or more `.exe` or web projects for **reusability**!

---

## 2. 🧠 Stack vs. Heap Memory: Reference Variables & Objects

### How Creating an Object Works in Two Steps (`new` Keyword)

```
   Customer       c1         =       new Customer() ;
   ───┬────      ─┬─                 ───────┬──────
      │           │                         └── Step 2: Creates the ACTUAL OBJECT in HEAP memory
      │           │                             and returns its memory address (e.g., 0x104A)
      │           └── Step 1: Creates a REFERENCE VARIABLE in STACK memory
      └── Data Type (Class Name)
```

### Animation: Reference Variables (Stack) Pointing to Objects (Heap)

```
Code:
  Customer c1, c2;          // Frame 1: Reference variables created on Stack (null by default)
  c1 = new Customer();      // Frame 2: Object 1 created on Heap; c1 holds its address!
  c2 = new Customer();      // Frame 3: Object 2 created on Heap; c2 holds its address!

┌──────────────────────────────┐        ┌───────────────────────────────────────────┐
│        STACK MEMORY          │        │               HEAP MEMORY                 │
│  (Local & Reference Vars)    │        │          (Actual Objects Live Here!)      │
├──────────────────────────────┤        ├───────────────────────────────────────────┤
│                              │        │                                           │
│  ┌────────────────────────┐  │        │   📍 Address: 0x1001 (Object 1)           │
│  │ Customer c1 = 0x1001 ──┼──┼───────►│   ┌───────────────────────────────────┐   │
│  └────────────────────────┘  │        │   │ customerID   = 101                │   │
│                              │        │   │ customerName = "Scott"            │   │
│  ┌────────────────────────┐  │        │   └───────────────────────────────────┘   │
│  │ Customer c2 = 0x2005 ──┼──┼───┐    │                                           │
│  └────────────────────────┘  │   │    │   📍 Address: 0x2005 (Object 2)           │
│                              │   └───►│   ┌───────────────────────────────────┐   │
│                              │        │   │ customerID   = 102                │   │
│                              │        │   │ customerName = "Smith"            │   │
│                              │        │   └───────────────────────────────────┘   │
└──────────────────────────────┘        └───────────────────────────────────────────┘
```

### Important Points to Remember About Objects
1. **Reference Variable $\neq$ Object!**
   - `Customer c1;` only creates a **reference variable** on the **Stack** (initialized to `null`). No object exists yet!
   - `new Customer()` actually allocates the **Object** on the **Heap**.
2. **Multiple Reference Variables Can Point to the SAME Object:**
   ```
   Customer c1 = new Customer();
   Customer c2 = c1; // Copies the address! Both c1 and c2 now point to the SAME object in Heap!
   ```
3. **Unreferenced Objects are Deleted by Garbage Collector (GC):**
   If you set `c1 = null;` and nothing else points to that Heap object, the CLR's **Garbage Collector** automatically deletes it!

---

## 3. 📋 Understanding Fields & Access Modifiers

### What are Fields?
**Fields** are variables declared **directly inside a class** (outside of any method) to store data inside an object.
- When you create an object with `new`, all its **instance fields** are stored inside that object on the **Heap** and automatically initialized to their **default values** (`0` for numbers, `null` for `string`, `false` for `bool`).

### Access Modifiers: Who Can Touch Your Class & Fields?

In C#, **Access Modifiers** control security and visibility across classes and projects (assemblies):

| Access Modifier | Inside Same Class | In Child Class (Same Project) | In Other Classes (Same Project) | In Child Class (Other Project) | In Other Classes (Other Project) |
|----------------|:-----------------:|:-----------------------------:|:-------------------------------:|:------------------------------:|:--------------------------------:|
| 🔒 **`private`** *(Default for Fields/Methods)* | ✅ Yes | ❌ No | ❌ No | ❌ No | ❌ No |
| 🛡️ **`protected`** | ✅ Yes | ✅ Yes | ❌ No | ✅ Yes | ❌ No |
| 🔐 **`private protected`** *(C# 7.2+)* | ✅ Yes | ✅ Yes | ❌ No | ❌ No | ❌ No |
| 📦 **`internal`** *(Default for Classes)* | ✅ Yes | ✅ Yes | ✅ Yes | ❌ No | ❌ No |
| 🤝 **`protected internal`** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ❌ No |
| 🌍 **`public`** | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes | ✅ Yes |

### Visual Diagram of Access Modifiers Across Projects

```
╔═══════════════════════════════════════╦═══════════════════════════════════════╗
║  📦 PROJECT 1 (ClassLibrary1.dll)     ║  📦 PROJECT 2 (ConsoleApp.exe)        ║
╠═══════════════════════════════════════╬═══════════════════════════════════════╣
║  ┌─────────────────────────────────┐  ║  ┌─────────────────────────────────┐  ║
║  │ class Product                   │  ║  │ class InternationalProduct      │  ║
║  │ {                               │  ║  │       : Product (Child Class)   │  ║
║  │   private int a;            ✅  │  ║  │ {                               │  ║
║  │   private protected int b;  ✅  │  ║  │   // Can access:                │  ║
║  │   protected int c;          ✅  │  ║  │   // c (protected)          ✅  │  ║
║  │   internal int d;           ✅  │  ║  │   // e (protected internal) ✅  │  ║
║  │   protected internal int e; ✅  │  ║  │   // f (public)             ✅  │  ║
║  │   public int f;             ✅  │  ║  └─────────────────────────────────┘  ║
║  │ }                               │  ║                                       ║
║  └─────────────────────────────────┘  ║  ┌─────────────────────────────────┐  ║
║  ┌─────────────────────────────────┐  ║  │ class Program (Other Class)     │  ║
║  │ class OtherClassInSameProject   │  ║  │ {                               │  ║
║  │ {                               │  ║  │   // Can ONLY access:           │  ║
║  │   // Can access: d, e, f    ✅  │  ║  │   // f (public)             ✅  │  ║
║  │ }                               │  ║  └─────────────────────────────────┘  ║
║  └─────────────────────────────────┘  ║                                       ║
╚═══════════════════════════════════════╩═══════════════════════════════════════┘
```

---

## 4. ⚡ `static`, `const`, `readonly` Fields & Local Constants

### Animation: Instance Fields vs. `static` Fields in Memory

Suppose a `Product` class has:
- **Instance Fields:** `productID`, `productName`, `cost` (Every product has its OWN ID, name, and cost!)
- **Static Field:** `static int TotalNoProducts` (Shared across ALL products!)

```
┌────────────────────────────────────────────────────────────────────────────┐
│                               HEAP MEMORY                                  │
├────────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│  🌟 CLASS-LEVEL MEMORY (Loaded once by Class Loader — Shared by ALL!)      │
│  ┌──────────────────────────────────────────────────────────┐              │
│  │ Product.TotalNoProducts = 3                              │              │
│  │ Product.CategoryName    = "Electronics" (const)          │              │
│  └──────────────────────────────────────────────────────────┘              │
│                                                                            │
│  📦 OBJECT 1 (p1)            📦 OBJECT 2 (p2)            📦 OBJECT 3 (p3)  │
│  ┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────┐ │
│  │ productID = 1001    │    │ productID = 1002    │    │ productID = 1003│ │
│  │ name      = "Mobile"│    │ name      = "Laptop"│    │ name      = "TV"│ │
│  │ cost      = 20000   │    │ cost      = 45000   │    │ cost      = 30000││
│  │ dateOfPurchase(ro)  │    │ dateOfPurchase(ro)  │    │ dateOfPurchase  │ │
│  └─────────────────────┘    └─────────────────────┘    └─────────────────┘ │
└────────────────────────────────────────────────────────────────────────────┘
```

### Complete Comparison: Instance vs `static` vs `const` vs `readonly`

| Feature | Instance Field | `static` Field | `const` (Constant) Field | `readonly` Field |
|---------|---------------|----------------|--------------------------|------------------|
| **Where is it stored?** | Inside **each Object** (Heap) | Once per **Class** (Heap) | Baked into compiled code (Class level) | Inside **each Object** (Heap) |
| **How to access?** | `objectName.FieldName` | `ClassName.FieldName` | `ClassName.FieldName` | `objectName.FieldName` |
| **When must it be initialized?** | Declaration, Constructor, or anywhere | Declaration, Static Constructor, or anywhere | **Strictly at Declaration ONLY!** (Compile-time) | At **Declaration** OR inside **Constructor**! (Run-time) |
| **Can value change later?** | ✅ Yes, anytime | ✅ Yes, anytime | ❌ **NEVER!** Fixed at compile-time | ❌ **No** (Once constructor finishes, it's locked!) |
| **Example Use Case** | `p1.cost = 20000;` | `Product.TotalProducts = 3;` | `const string Category = "Electronics";` | `readonly string dateOfPurchase;` (set when object is created) |

> [!TIP] **What is a Local Constant?**
> A `const` declared **inside a method** (stored on the Stack, cannot be modified, disappears when the method ends):
> ```csharp
> void CalculateTax()
> {
>     const double gstRate = 18.0; // Local constant! Cannot be changed inside this method.
> }
> ```

### Code Example: All 4 Field Types Working Together

```csharp
public class Product
{
    // 1. Instance Fields (Each object gets its own copy)
    public int productID;
    public string productName;
    public double cost;

    // 2. Static Field (ONE single copy shared by all objects)
    public static int TotalNoProducts;

    // 3. Constant Field (Must be initialized right here; accessed via ClassName)
    public const string CategoryName = "Electronics";

    // 4. Readonly Field (Can be initialized here OR in the constructor; accessed via objectName)
    public readonly string dateOfPurchase;

    // Constructor: Runs automatically every time 'new Product()' is called
    public Product()
    {
        dateOfPurchase = System.DateTime.Now.ToShortDateString(); // ✅ Allowed for readonly!
    }
}

class Program
{
    static void Main()
    {
        Product p1 = new Product();
        Product.TotalNoProducts++; // Accessed via ClassName!
        p1.productID = 1001;       // Accessed via object reference p1!
        p1.productName = "Mobile";
        p1.cost = 20000;

        System.Console.WriteLine("Category: " + Product.CategoryName);     // Constant -> ClassName
        System.Console.WriteLine("Purchased: " + p1.dateOfPurchase);       // Readonly -> ObjectName
        System.Console.WriteLine("Total Products: " + Product.TotalNoProducts);
    }
}
```

---

## 5. ⚙️ Understanding Methods & Encapsulation

### Why Encapsulation? (The Problem with Public Fields)
If you make fields `public`, any outside class can put garbage data into them (like `p1.cost = -5000;` or an invalid tax rate)!
**Encapsulation** = **Hiding data (`private` fields)** + **Exposing controlled access via `public` Getter & Setter methods** (with validation!).

```mermaid
flowchart LR
    EXT["👨‍💻 Outside Code\n(Main Method)"] -->|"Calls p1.SetCost(25000)"| SET["🛡️ public void SetCost(double value)\n─────────────────────────────\nif (value >= 0)\n    cost = value;"]
    SET -->|"Validates & Writes"| FIELD["🔒 private double cost;\n(Hidden Inside Object!)"]
    FIELD -->|"Reads Safely"| GET["📤 public double GetCost()\n─────────────────────────────\nreturn cost;"]
    GET -->|"Returns 25000"| EXT
```

### Anatomy of a Method, Local Variables & Parameters

```
   AccessModifier   Modifier   ReturnType   MethodName ( Type param1, Type param2 )
   ──────┬───────   ───┬────   ────┬─────   ────┬─────   ────────────┬────────────
     public         static      double     CalculateTax   (double percentage)
```

- **Parameters (Arguments):** Variables declared in the method's parentheses `(double percentage)` that receive input values from the caller. Stored on the method's **Stack**.
- **Local Variables:** Variables declared inside the method body `{ double t; }`. Also stored on the method's **Stack** and destroyed as soon as the method finishes!

---

## 6. 👈 `this` Keyword & `static` Methods

### What is the `this` Keyword?
Inside an instance method, **`this`** is an automatic hidden reference variable that points to the **current object** for which the method was called!

```
When you call:   p1.CalculateTax(10);   ──► Inside CalculateTax(), 'this' points to p1!
When you call:   p2.CalculateTax(10);   ──► Inside CalculateTax(), 'this' points to p2!
```

**Why do we need `this`?** When a parameter or local variable has the **exact same name** as a field (`cost`), `cost` refers to the parameter, while `this.cost` refers to the object's field!

```csharp
public class Product
{
    private double cost;
    private double tax;

    public void SetCost(double cost)
    {
        this.cost = cost; // 'this.cost' = Object's field | 'cost' = Parameter!
    }

    // Instance Method: Can access BOTH instance fields (cost, tax) AND static fields!
    public void CalculateTax(double percentage)
    {
        double t; // Local variable
        if (this.cost <= 20000)
            t = this.cost * 10 / 100;
        else
            t = this.cost * percentage / 100;

        this.tax = t;
    }
}
```

### Instance Method vs. `static` Method

| Feature | Instance Method | `static` Method |
|---------|----------------|-----------------|
| **How is it called?** | Using an **Object**: `p1.CalculateTax()` | Using the **Class Name**: `Product.GetTotalQuantity(p1, p2)` |
| **Does it have `this`?** | ✅ **Yes!** (`this` points to the calling object) | ❌ **NO!** (`this` keyword is NOT allowed in `static` methods!) |
| **What fields can it access directly?** | Both **Instance fields** AND **`static` fields** | **ONLY `static` fields!** (Unless you pass an object reference as a parameter!) |

```csharp
// Passing Object References as Arguments to a Static Method:
public static int GetTotalQuantity(Product product1, Product product2)
{
    // Can access instance fields ONLY through the passed object references (product1, product2)!
    return product1.GetQuantity() + product2.GetQuantity();
}
```

---

## 7. 🎭 Default Arguments, Named Arguments & Method Overloading

### 1. Default Arguments (Optional Parameters — C# 4.0+)
You can assign a default value to a parameter in the method signature. If the caller omits that argument, the default value is used automatically!
```csharp
public void CalculateTax(double percentage = 4.5) // 4.5 is the default!
{
    // ...
}

// Calling:
p1.CalculateTax(10.0); // percentage = 10.0
p1.CalculateTax();     // percentage = 4.5 (Uses default!)
```

### 2. Named Arguments (C# 4.0+)
When a method has many parameters, you can pass arguments in **any order** by writing `parameterName: value`. This makes code super readable!
```csharp
public void SetDetails(int productID, string productName, double cost) { ... }

// Calling in custom order using Named Arguments:
p1.SetDetails(cost: 25000, productID: 101, productName: "Keyboard");
```

### 3. Method Overloading (Compile-Time Polymorphism)
Having **multiple methods with the SAME name** in the same class, as long as their **parameter list differs** (in number, data types, or order of parameters).

```
┌────────────────────────────────────────────────────────────────────────┐
│  🎭 METHOD OVERLOADING: Same Name, Different Parameters!               │
│                                                                        │
│  1. CalculateTax()                          ◄── 0 parameters           │
│  2. CalculateTax(double percentage)         ◄── 1 parameter (double)   │
│  3. CalculateTax(double cost, double pct)   ◄── 2 parameters           │
│                                                                        │
│  ⚠️ Note: Changing ONLY the return type does NOT count as overloading! │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 8. 🔄 Parameter Modifiers: Default, `ref`, `out`, `in`, `params` & `ref` Returns

### Animation: Pass-by-Value (Default) vs. Pass-by-Reference (`ref` / `out` / `in`)

````carousel
```
🎬 1. DEFAULT (Pass-by-Value) — "Photocopy of the variable!"
──────────────────────────────────────────────────────────────────────
  Caller (Main Stack)                Method (DoWork Stack)
  ┌─────────────────┐                ┌─────────────────┐
  │ int a = 10      │ ──(Copies 10)─►│ int x = 10      │
  │                 │                │ x = 99;         │ (Changes copy only!)
  └─────────────────┘                └─────────────────┘
  Result in Main(): 'a' is STILL 10! ❌
```
<!-- slide -->
```
🎬 2. 'ref' MODIFIER (Two-Way Reference) — "Shared Memory Box!"
──────────────────────────────────────────────────────────────────────
  Caller (Main Stack)                Method (DoWork(ref int x))
  ┌─────────────────┐
  │ int a = 10 ─────┼───────────────► (x points to the EXACT SAME box as 'a'!)
  │    ──► becomes  │                 x = 99;
  │        99! ✅   │
  └─────────────────┘
  Rule: 'a' MUST be initialized before calling DoWork(ref a)!
```
<!-- slide -->
```
🎬 3. 'out' MODIFIER (One-Way Output) — "Method MUST fill the box!"
──────────────────────────────────────────────────────────────────────
  Caller (Main Stack)                Method (DoWork(out int x))
  ┌─────────────────┐
  │ out int a ──────┼───────────────► Method MUST assign a value to 'x'
  │    ──► receives │                 before returning!
  │        99! ✅   │                 x = 99;
  └─────────────────┘
  Rule: Useful when a method needs to return MULTIPLE values!
        Supports inline declaration (C# 7.0+): DoWork(out int a);
```
<!-- slide -->
```
🎬 4. 'in' MODIFIER (Read-Only Reference — C# 7.2+)
──────────────────────────────────────────────────────────────────────
  Caller (Main Stack)                Method (DoWork(in int x))
  ┌─────────────────┐
  │ int a = 10 ─────┼───────────────► 'x' shares the box (no copy cost),
  └─────────────────┘                 but is READ-ONLY!
                                      x = 99; ❌ COMPILER ERROR!
```
````

### Summary Table of Parameter Modifiers

| Modifier | Direction | Must Caller Initialize Before Passing? | Can Method Modify It? | Must Method Assign Before Returning? |
|----------|-----------|:--------------------------------------:|:---------------------:|:------------------------------------:|
| *(None)* | ➡️ In (Copy) | ✅ Yes | ✅ (Modifies local copy only) | ❌ No |
| **`ref`** | ↔️ **In & Out** | ✅ **Yes** | ✅ **Yes** (Modifies caller's variable!) | ❌ No |
| **`out`** | ⬅️ **Out Only** | ❌ No (Can declare inline: `out int x`) | ✅ **Yes** (Modifies caller's variable!) | ✅ **YES! Mandatory!** |
| **`in`** | ➡️ **In (Read-only Ref)** | ✅ **Yes** | ❌ **NO! Read-only!** | ❌ No |
| **`params`** | ➡️ **Variable-length Array** | Pass comma-separated values `(10, 20, 30)` | ✅ (Inside method as `Type[]`) | ❌ No (Must be the **last** parameter!) |

### Code Example: `ref`, `out`, `in`, `params`, and `ref return`

```csharp
class ParameterModifiersDemo
{
    // 1. 'ref' and 'out' and 'in'
    static void Calculate(in int price, ref int bonus, out int finalTotal)
    {
        // price = 500; ❌ ERROR! 'in' parameter is read-only!
        bonus += 50;                    // ✅ Modifies caller's 'bonus' variable
        finalTotal = price + bonus;     // ✅ Mandatory assignment to 'out' parameter
    }

    // 2. 'params' — Accepts ANY number of arguments as an array!
    static void PrintSubjects(params string[] subjects)
    {
        for (int i = 0; i < subjects.Length; i++)
        {
            System.Console.Write(subjects[i] + " ");
        }
        System.Console.WriteLine();
    }

    static void Main()
    {
        int myPrice = 1000;
        int myBonus = 100;

        // C# 7.0+ Inline 'out' variable declaration: 'out int total'
        Calculate(in myPrice, ref myBonus, out int total);

        System.Console.WriteLine("Updated Bonus: " + myBonus); // 150
        System.Console.WriteLine("Final Total: " + total);     // 1150

        // Calling 'params' method with 2, 4, or any number of strings!
        PrintSubjects("Math", "Science");
        PrintSubjects("C#", "ASP.NET", "SQL", "Azure");
    }
}
```

### What is `ref return` (C# 7.3+)?
Normally, `return grade;` returns a **copy** of the value. With **`ref return`**, a method returns a **direct memory reference** to a field, so modifying the returned ref variable in `Main()` directly updates the field inside the object!

```csharp
class Student
{
    public int grade = 2;

    public ref int DoWork()
    {
        return ref grade; // Returns memory reference to 'grade' field!
    }
}

// In Main():
Student s = new Student();
ref int g = ref s.DoWork();
g = 5; // Directly changes s.grade in the Heap to 5!
System.Console.WriteLine(s.grade); // Output: 5
```

---

## 9. 🪆 Local Functions, Static Local Functions & Recursion

### 1. Local Functions (C# 7.0+) vs. Static Local Functions (C# 8.0+)
A **Local Function** is a helper method written **inside another method**. It is private to that outer method and cannot be called from anywhere else!
- **Normal Local Function:** Can access variables and parameters of the enclosing method.
- **`static` Local Function (C# 8.0+):** **Cannot** access local variables/parameters of the outer method (prevents accidental modification!).

```csharp
public void DisplayMarks(int mark1, int mark2, int mark3)
{
    double avg = GetAverageMark(mark1, mark2, mark3);
    System.Console.WriteLine("Average: " + avg);

    // 🔒 Static Local Function (Lives INSIDE DisplayMarks!)
    static double GetAverageMark(int m1, int m2, int m3)
    {
        return (double)(m1 + m2 + m3) / 3;
    }
}
```

### 2. Recursion (A Method Calling Itself!)
**Recursion** is when a method calls **itself** repeatedly until a stopping condition (**Base Case**) is reached.
Classic example: **Factorial of $n$ ($n!$)** where $5! = 5 \times 4 \times 3 \times 2 \times 1 = 120$.

### Animation: Call Stack Unwinding During `Factorial(5)`

```
🎬 PHASE 1: Winding the Call Stack (Calling Down to Base Case n == 0)
─────────────────────────────────────────────────────────────────────
  Factorial(5)      ──► returns 5 * Factorial(4)
    └── Factorial(4)    ──► returns 4 * Factorial(3)
          └── Factorial(3)  ──► returns 3 * Factorial(2)
                └── Factorial(2)──► returns 2 * Factorial(1)
                      └── Factorial(1)──► returns 1 * Factorial(0)
                            └── Factorial(0) ──► 🛑 BASE CASE! Returns 1!

🎬 PHASE 2: Unwinding the Call Stack (Multiplying Results Back Up!)
─────────────────────────────────────────────────────────────────────
                            ┌── Factorial(0) = 1
                      ┌── Factorial(1) = 1 * 1 = 1
                ┌── Factorial(2) = 2 * 1 = 2
          ┌── Factorial(3) = 3 * 2 = 6
    ┌── Factorial(4) = 4 * 6 = 24
  Factorial(5) = 5 * 24 = 120 ✅
```

```csharp
class RecursionDemo
{
    public double Factorial(int number)
    {
        if (number == 0)
        {
            return 1; // 🛑 Base Case (Stops infinite recursion!)
        }
        else
        {
            return number * Factorial(number - 1); // Recursive Call!
        }
    }

    static void Main()
    {
        RecursionDemo obj = new RecursionDemo();
        System.Console.WriteLine("Factorial of 5 is: " + obj.Factorial(5)); // Output: 120
    }
}
```

---

*⬅️ Back to [Part 3: Control Statements, Loops & Bank Project](./CSharp_Complete_Notes_Part3.md) | 📖 Continue to [Part 5: Type Conversion, Constructors, Properties, Inheritance & Interfaces →](./CSharp_Complete_Notes_Part5.md)*
