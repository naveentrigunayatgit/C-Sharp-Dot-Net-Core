# 📘 C# Complete Beginner Notes — Part 2: C# Language Fundamentals

> [!TIP] Every concept below includes **step-by-step visual animations** and simple real-world analogies so you can see exactly what happens inside your computer when your code runs!

---

## 📑 Table of Contents
1. [Introduction to C#](#1--introduction-to-c)
2. [Objects, Classes, Fields & Methods (Briefing)](#2--objects-classes-fields--methods-briefing)
3. [Introducing Namespaces](#3--introducing-namespaces)
4. [C# Language Tokens](#4--c-language-tokens)
5. [Versions of C#](#5--versions-of-c)
6. [C# Naming Conventions](#6--c-naming-conventions)
7. [Installing Visual Studio 2022 & First Project Setup](#7--installing-visual-studio-2022--first-project-setup)
8. [Creating Your First C# Application](#8--creating-your-first-c-application)
9. [The `System.Console` Class](#9--the-systemconsole-class)
10. [Variables & Stack Memory](#10--variables--stack-memory)
11. [Primitive Data Types](#11--primitive-data-types)
12. [Operators in C#](#12--operators-in-c)

---

## 1. 🎯 Introduction to C#

### What is C#?
- Written as **C#** (C-Hash), pronounced **"C Sharp"**.
- Created by **Anders Hejlsberg** at Microsoft in **2002**.
- Part of the **.NET platform** (often called **C#.NET**).

### What Can You Build with C#?

```mermaid
flowchart TD
    CS["🎯 C# Language"] --> A["💻 Console Apps\n(Command Prompt)"]
    CS --> B["🪟 Windows Forms / WPF\n(Desktop GUI Apps)"]
    CS --> C["⚙️ Windows Services\n(Background Apps)"]
    CS --> D["🌐 + ASP.NET = Web Apps"]
    CS --> E["📱 + Xamarin / MAUI = Mobile Apps"]
```

### 4 Core Characteristics of C#

````carousel
```
╔══════════════════════════════════════════════════════════════╗
║  1. 🧱 OBJECT-ORIENTED LANGUAGE (OOP)                        ║
╠══════════════════════════════════════════════════════════════╣
║  Everything in C# is organized around CLASSES and OBJECTS.   ║
║                                                              ║
║   ┌─────────────────┐         ┌──────────────┐               ║
║   │  Employee Class │ ──────► │  emp1 Object │               ║
║   │   (Blueprint)   │ ──────► │  emp2 Object │               ║
║   └─────────────────┘         └──────────────┘               ║
╚══════════════════════════════════════════════════════════════╝
```
<!-- slide -->
```
╔══════════════════════════════════════════════════════════════╗
║  2. 🔠 CASE-SENSITIVE LANGUAGE                               ║
╠══════════════════════════════════════════════════════════════╣
║  Uppercase and lowercase letters mean DIFFERENT things!      ║
║                                                              ║
║   static void Main()   ✅ VALID (lowercase 's' in static)    ║
║   Static void Main()   ❌ ERROR! (uppercase 'S' not allowed) ║
╚══════════════════════════════════════════════════════════════╝
```
<!-- slide -->
```
╔══════════════════════════════════════════════════════════════╗
║  3. 🔒 STRONGLY-TYPED LANGUAGE                               ║
╠══════════════════════════════════════════════════════════════╣
║  Once a box (variable) is labeled for numbers, you CANNOT    ║
║  put text inside it!                                         ║
║                                                              ║
║   int x = 10;        ✅ Valid (10 is an integer)             ║
║   x = "Hello";       ❌ ERROR! Cannot put string into int!   ║
╚══════════════════════════════════════════════════════════════╝
```
<!-- slide -->
```
╔══════════════════════════════════════════════════════════════╗
║  4. ⚙️ COMPILER-BASED LANGUAGE                               ║
╠══════════════════════════════════════════════════════════════╣
║  Your code is compiled before running:                       ║
║                                                              ║
║  [C# Code (.cs)] ──(CSC Compiler)──► [IL Code (.exe)]        ║
║                  ──(CLR / JIT)────► [Machine Code] ──► 🖥️   ║
╚══════════════════════════════════════════════════════════════╝
```
````

---

## 2. 🧱 Objects, Classes, Fields & Methods (Briefing)

### Real-World Analogy: Architect's Blueprint vs Actual Houses 🏠

```mermaid
flowchart LR
    subgraph Blueprint["📐 CLASS (Model / Blueprint)"]
        C["class Car\n───────────────\n📋 Fields (Data):\n • regNumber (string)\n • model (string)\n • year (int)\n • price (double)\n───────────────\n⚡ Methods (Actions):\n • CalculateEMI()"]
    end

    subgraph RealWorld["🚗 OBJECTS (Physical Things in Memory)"]
        O1["Object 1: myCar\n───────────────\nregNumber = 'ABC-123'\nmodel = 'Honda Civic'\nyear = 2023"]
        O2["Object 2: yourCar\n───────────────\nregNumber = 'XYZ-999'\nmodel = 'Tesla Model 3'\nyear = 2024"]
    end

    Blueprint -->|"Create Object 1"| O1
    Blueprint -->|"Create Object 2"| O2
```

### The 4 Key Terms Explained Simply

| Term | What is it? | Real-World Example | C# Example |
|------|------------|-------------------|------------|
| **Object** | A physical thing or entity in the real world | **You**, your **Laptop**, **New York City** | `car1`, `laptop1`, `student1` |
| **Class** | A **blueprint / description** of what an object looks like (NOT a collection of objects!) | The concept/category of **"Person"**, **"Laptop"**, or **"City"** | `class Car { ... }` |
| **Fields** | The **details / data** stored inside each object | Car's price, model, registration number | `string model; int year;` |
| **Methods** | A **group of statements** that perform an action or calculation using the fields | Calculating the car's monthly EMI payment | `void CalculateEMI() { ... }` |

> [!IMPORTANT] **Class-Based vs Prototype-Based OOP:**
> - **Prototype-Based** (like JavaScript): You can create objects directly without a class.
> - **Class-Based** (like **C#**): You **MUST** create a **Class** first! Without a class, you cannot create an object.

---

## 3. 📂 Introducing Namespaces

### Simple Explanation
Imagine your computer has 100 files. Do you dump all 100 files on your Desktop? No! You put related files into **Folders** 📁.
In C#, a **Namespace** is a **folder for grouping related classes**!

```mermaid
flowchart TD
    NS["📂 namespace University"] --> C1["📄 class Student"]
    NS --> C2["📄 class Teacher"]
    NS --> C3["📄 class Staff"]
    
    NS2["📂 namespace Garage"] --> C4["📄 class Car"]
```

### How to Access a Class Inside a Namespace (`.` Membership Operator)
The dot `.` is called the **Membership Operator**. It means: *"The right side belongs to the left side."*

```
   NamespaceName . ClassName
         ▲       ▲     ▲
         │       │     └── Member inside the namespace
         │       └──────── Membership Operator (.)
         └──────────────── Group / Container

   Example:  Garage.Car
             System.Console
```

```csharp
namespace Garage
{
    class Car
    {
        // Car details here
    }
}

// Accessing Car from outside:
// Garage.Car
```

---

## 4. 🧩 C# Language Tokens

Every English sentence is made of words and punctuation. Similarly, every C# program is made of **4 types of Tokens** (the smallest building blocks of code):

```mermaid
flowchart TD
    T["🧩 C# Language Tokens"] --> K["🔑 1. Keywords\nReserved words\n(lowercase only)"]
    T --> O["➕ 2. Operators\nSymbols that perform\noperations"]
    T --> L["🔢 3. Literals\nFixed values\n(numbers, text, true/false)"]
    T --> I["🏷️ 4. Identifiers\nNames given to classes,\nvariables, methods"]
```

### Visual Breakdown of Tokens in a Line of Code

```
   int       age       =        20      ;
  ──┬──     ──┬──     ─┬─      ──┬─
    │         │        │         └── 🔢 Literal (Fixed number value)
    │         │        └──────────── ➕ Operator (Assignment symbol)
    │         └───────────────────── 🏷️ Identifier (User-defined variable name)
    └─────────────────────────────── 🔑 Keyword (Reserved word in lowercase)
```

### Detailed Look at All 4 Token Types

| Token Type | Rule / Meaning | Examples |
|------------|---------------|----------|
| **1. Keywords** | Predefined reserved words with special meaning. **ALWAYS lowercase!** | `class`, `struct`, `void`, `static`, `private`, `int`, `string`, `if`, `for` |
| **2. Operators** | Symbols that take 1 or more **operands** (inputs) and return **1 result**. | `10 + 5` → `+` is the operator, `10` & `5` are operands, returns `15` |
| **3. Literals** | Fixed values written directly in code. | • **Numbers** (no quotes): `10`, `25.5`<br>• **Single Character** (single quotes `''`): `'A'`<br>• **String / Text** (double quotes `""`): `"ABC"`, `"Hello"`<br>• **Boolean**: `true`, `false` |
| **4. Identifiers** | Names of classes, variables, methods, namespaces (both user-defined & predefined). | `Employee`, `Main`, `x`, `emp1`, `System`, `Console`, `WriteLine` |

---

## 5. 📜 Versions of C#

C# has evolved continuously since 2002. Below is a quick reference sheet (great for interviews!):

| C# Version | Key New Features Introduced |
|------------|-----------------------------|
| **C# 1.0** (2002) | Classes, Objects, Structures, Interfaces, Events, Delegates, Threading |
| **C# 2.0** (2005) | Generics, Partial Classes, Iterators, Nullable Types, Static Classes |
| **C# 3.0** (2007) | Auto-Implemented Properties, **LINQ**, Expression Trees, Object/Collection Initializers |
| **C# 4.0** (2010) | `dynamic` variables, Named Arguments, Optional Arguments |
| **C# 5.0** (2012) | **`async` and `await`**, Task Parallel Library enhancements |
| **C# 6.0** (2015) | Static Imports, Exception Filters, Null Propagator (`?.`), String Interpolation (`$"..."`) |
| **C# 7.0 – 7.3** | Tuples, Discards (`_`), Pattern Matching, `async Main`, `readonly struct`, `ref` returns |
| **C# 8.0** (2019) | Switch Expressions, `using` declarations, Static Local Functions, Nullable Reference Types |
| **C# 9 – 13** | Records, Top-level statements, File-scoped namespaces, Primary constructors, Collection expressions |

---

## 6. 📏 C# Naming Conventions

Professional C# developers follow strict capitalization rules so code is easy to read at a glance:

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🐪 1. camelCase  (First word lowercase, next words Capitalized)        │
│     Example:  customerName,  totalMarks,  bankAccountBalance            │
│     Used For: Local Variables & Method Parameters                       │
├─────────────────────────────────────────────────────────────────────────┤
│  🏛️ 2. PascalCase (EVERY word starts with a Capital letter)             │
│     Example:  CustomerName,  CalculateInterest,  System,  WriteLine     │
│     Used For: Classes, Structs, Namespaces, Fields, Methods, Properties │
├─────────────────────────────────────────────────────────────────────────┤
│  🔌 3. IPascalCase (Capital 'I' prefix + PascalCase)                    │
│     Example:  ICustomerService,  IDisposable                            │
│     Used For: Interfaces                                                │
├─────────────────────────────────────────────────────────────────────────┤
│  🔒 4. _camelCase (Underscore '_' prefix + camelCase)                   │
│     Example:  _customerName,  _accountBalance                           │
│     Used For: Private Fields                                            │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7. 🛠️ Installing Visual Studio 2022 & First Project Setup

### Step-by-Step Visual Installation Flow

```mermaid
flowchart LR
    S1["1. Visit\nvisualstudio.microsoft.com"] --> S2["2. Download\nCommunity 2022\n(Free Edition)"]
    S2 --> S3["3. Select Workloads:\n☑️ .NET Desktop Dev\n☑️ ASP.NET & Web Dev"]
    S3 --> S4["4. Individual Components:\n☑️ .NET Framework 3.5–4.8\n☑️ .NET 5, 6, etc."]
    S4 --> S5["5. Install & Sign In\nwith Microsoft Account"]
```

### Recommended Editor Tweaks in Visual Studio
1. **Theme:** Go to `Tools` → `Options` → `Environment` → `General` → Choose **Dark** or **Light** theme.
2. **Font Size:** `Tools` → `Options` → `Fonts and Colors` → Set Size (e.g., `14` or `20` for clarity).
3. **Word Wrap:** `Tools` → `Options` → `Text Editor` → `All Languages` → Check ☑️ **Word wrap** and ☑️ **Show visual glyphs for word wrap** (wraps long lines automatically).

---

## 8. 🚀 Creating Your First C# Application

### Anatomy of Every C# Program

```
┌─ Solution (Collection of Projects, e.g., MySolution.sln)
│
└─── 📁 Project (Collection of .cs files, e.g., MyFirstApp)
      │
      └─── 📄 Program.cs (Source code file — extension is ALWAYS .cs)
```

```csharp
class Sample
{
    static void Main()
    {
        System.Console.WriteLine("Hello");
        System.Console.ReadKey();
    }
}
```

### Animation: How Your First Program Runs Step-by-Step

```
  [You Click ▶ Start in Visual Studio]
                  │
                  ▼
  ┌──────────────────────────────────────────────────────────┐
  │ Step 1: CLR searches for "static void Main()"            │
  │         💡 Why 'static'? So CLR can call Main() directly │
  │            WITHOUT creating an object of class Sample!   │
  │         💡 Why 'void'? Main() returns nothing!           │
  │         💡 Why capital 'M' in Main? C# is case-sensitive!│
  └───────────────────────────┬──────────────────────────────┘
                              │
                              ▼
  ┌──────────────────────────────────────────────────────────┐
  │ Step 2: Executes System.Console.WriteLine("Hello");      │
  │                                                          │
  │    ┌────────────────────────────────────┐                │
  │    │ C:\> MyFirstApp.exe               │                │
  │    │ Hello                              │                │
  │    │ _                                  │                │
  │    └────────────────────────────────────┘                │
  └───────────────────────────┬──────────────────────────────┘
                              │
                              ▼
  ┌──────────────────────────────────────────────────────────┐
  │ Step 3: Executes System.Console.ReadKey();               │
  │         ⏸️ Console window PAUSES and waits for you       │
  │            to press any key (otherwise it flashes &      │
  │            closes immediately!)                          │
  └──────────────────────────────────────────────────────────┘
```

---

## 9. 🖥️ The `System.Console` Class

`Console` is a **static class** inside the `System` namespace (part of the Base Class Library). Because all its methods are `static`, we call them directly using `System.Console.MethodName()` without creating an object.

### The 5 Essential `Console` Methods

| Method | Return Type | What Does It Do? | Cursor Behavior |
|--------|------------|------------------|-----------------|
| `Write(value)` | `void` | Prints value on screen **side-by-side** | Stays on the **SAME line** ➡️ |
| `WriteLine(value)` | `void` | Prints value on screen **line-by-line** | Jumps to the **NEXT line** ⤵️ |
| `ReadKey()` | `void` / KeyInfo | Waits until user presses **any single key** | Pauses program execution ⏸️ |
| `Clear()` | `void` | **Wipes/clears** all text on the console screen | Resets cursor to top-left 🧹 |
| `ReadLine()` | `string` | Reads user input typed on keyboard until `Enter` is pressed | **Always returns a `string`!** ⌨️ |

### Animation: `WriteLine` vs `Write` vs `Clear`

````carousel
```
🎬 SCENE 1: Using WriteLine() (Prints Line-by-Line)

Code:
  System.Console.WriteLine("Welcome");
  System.Console.WriteLine("to");
  System.Console.WriteLine("C# Programming");

Console Screen Output:
  ┌──────────────────────────────┐
  │ Welcome                  ⤵️  │
  │ to                       ⤵️  │
  │ C# Programming           ⤵️  │
  │ _  ◄── Cursor waits here     │
  └──────────────────────────────┘
```
<!-- slide -->
```
🎬 SCENE 2: Using Write() (Prints Side-by-Side)

Code:
  System.Console.Write("Welcome ");
  System.Console.Write("to ");
  System.Console.Write("C# Programming");

Console Screen Output:
  ┌────────────────────────────────────┐
  │ Welcome to C# Programming_         │
  │                          ▲         │
  │            Cursor stays on same line!
  └────────────────────────────────────┘
```
<!-- slide -->
```
🎬 SCENE 3: Using ReadKey() and Clear()

Code:
  System.Console.WriteLine("Welcome to C#");
  System.Console.ReadKey();   // ⏸️ Waits for key press
  System.Console.Clear();     // 🧹 Wipes screen clean!
  System.Console.WriteLine("Thank you");

Console Screen (Before Key Press):     Console Screen (After Key Press):
  ┌──────────────────────────┐           ┌──────────────────────────┐
  │ Welcome to C#            │           │ Thank you                │
  │ _ (Waiting for key...)   │  ──────►  │ _                        │
  └──────────────────────────┘           └──────────────────────────┘
```
````

---

## 10. 📦 Variables & Stack Memory

### What is a Variable?
A **Variable** is a **named box (memory location) in RAM** that stores **one specific type of value** temporarily while your program runs.
- Its **data type is fixed** at declaration (cannot change).
- Its **value can change** as many times as you want (that's why it's called *variable*!).

### Animation: How Stack Memory Works When a Method Runs

```
🎬 Frame 1: CLR calls Main()          🎬 Frame 2: int a = 100;
┌─────────────────────────┐          ┌─────────────────────────┐
│      MAIN() STACK       │          │      MAIN() STACK       │
│                         │          │  ┌───────────────────┐  │
│       (Empty)           │  ─────►  │  │ int a = 100       │  │
│                         │          │  └───────────────────┘  │
└─────────────────────────┘          └─────────────────────────┘

🎬 Frame 3: a = 200; (Reassigned)     🎬 Frame 4: Main() Ends!
┌─────────────────────────┐          ┌─────────────────────────┐
│      MAIN() STACK       │          │                         │
│  ┌───────────────────┐  │          │   💥 STACK DELETED!     │
│  │ int a = 200       │  │  ─────►  │   All local variables   │
│  └───────────────────┘  │          │   are wiped from RAM!   │
└─────────────────────────┘          └─────────────────────────┘
```

### Rules for Naming Variables
- ✅ Allowed: `studentName`, `marks_1`, `totalAmount` (Follow **camelCase**!)
- ❌ **No spaces:** `student name` (Invalid!)
- ❌ **No special symbols** (except `_`): `total$`, `a+b`, `#num` (Invalid!)
- ❌ **No duplicate names** in the same method: Declaring `int x;` twice is an error.
- ❌ **Cannot use C# keywords:** `int void = 10;` or `int class = 5;` (Invalid!)

### Code Example: Variable Declaration vs Literal Quotes Trap!

```csharp
class Sample
{
    static void Main()
    {
        // Declare & Initialize variables
        string studentName = "Scott";
        int age = 20;

        // ⚠️ TRAP: Never put variable names in double quotes!
        System.Console.WriteLine("age"); // Prints the word: age
        System.Console.WriteLine(age);   // Prints the value: 20 ✅

        // Printing a combined message:
        System.Console.Write("Hey ");
        System.Console.Write(studentName);
        System.Console.Write(", your age is ");
        System.Console.WriteLine(age);
        // Output: Hey Scott, your age is 20

        System.Console.ReadKey();
    }
}
```

---

## 11. 🔢 Primitive Data Types

### Primitive vs Non-Primitive Types

```mermaid
flowchart TD
    Types["📊 C# Data Types"] --> P["🔹 Primitive Types\nStore strictly a SINGLE value\n(Building blocks)"]
    Types --> NP["🔸 Non-Primitive Types\nStore MULTIPLE values or complex structures"]
    
    P --> P1["Signed Integers:\nsbyte, short, int, long"]
    P --> P2["Unsigned Integers (Positive only):\nbyte, ushort, uint, ulong"]
    P --> P3["Floating-Point (Decimals):\nfloat, double, decimal"]
    P --> P4["Non-Numerical:\nchar, bool"]
    
    NP --> NP1["string (Multiple characters!)"]
    NP --> NP2["Class, Struct, Interface, Enum, Array"]
```

### Complete Reference Table of C# Basic Data Types

| Category | C# Keyword | CTS Type | Memory Size | Range / Precision | Default Value | Literal Suffix |
|----------|-----------|----------|-------------|-------------------|---------------|----------------|
| **Signed Integer** *(+ and -)* | `sbyte` | `SByte` | 1 byte (8-bit) | `-128` to `127` | `0` | — |
| | `short` | `Int16` | 2 bytes (16-bit) | `-32,768` to `32,767` | `0` | — |
| | ⭐ **`int`** | `Int32` | 4 bytes (32-bit) | `-2,147,483,648` to `2,147,483,647` | `0` | *(Default for whole numbers)* |
| | `long` | `Int64` | 8 bytes (64-bit) | $\approx -9.22 \times 10^{18}$ to $9.22 \times 10^{18}$ | `0` | `L` |
| **Unsigned Integer** *(0 and + only)* | `byte` | `Byte` | 1 byte (8-bit) | `0` to `255` | `0` | — |
| | `ushort` | `UInt16` | 2 bytes (16-bit) | `0` to `65,535` | `0` | — |
| | `uint` | `UInt32` | 4 bytes (32-bit) | `0` to `4,294,967,295` | `0` | `U` |
| | `ulong` | `UInt64` | 8 bytes (64-bit) | `0` to $\approx 1.84 \times 10^{19}$ | `0` | `UL` |
| **Decimals** | `float` | `Single` | 4 bytes | Up to **7 decimal digits** precision | `0.0F` | **`F` or `f`** (Required!) |
| | ⭐ **`double`** | `Double` | 8 bytes | Up to **15 decimal digits** precision | `0.0D` | `D` or `d` *(Default for decimals)* |
| | `decimal` | `Decimal` | 16 bytes | Up to **28 decimal digits** (Best for money 💰) | `0.0M` | **`M` or `m`** (Required!) |
| **Character** | `char` | `Char` | 2 bytes (Unicode) | Any single character in single quotes `'A'` | `'\0'` (null) | Single quotes `' '` |
| **Boolean** | `bool` | `Boolean` | 1 bit | `true` or `false` | `false` | — |
| **String** *(Non-primitive)* | `string` | `String` | 2 bytes $\times$ length | 0 to 2 billion Unicode characters `"Hello"` | `null` | Double quotes `" "` |

### Important ASCII / Unicode Numbers to Know
Every `char` is stored as a number underneath!
- `'A'` to `'Z'` $\rightarrow$ **65 to 90**
- `'a'` to `'z'` $\rightarrow$ **97 to 122**
- `'0'` to `'9'` $\rightarrow$ **48 to 57**
- Space `' '` $\rightarrow$ **32** | Backspace $\rightarrow$ **8** | Enter $\rightarrow$ **13**

### Code Example: Using `MinValue`, `MaxValue`, and `default()`

```csharp
class PrimitiveTypesDemo
{
    static void Main()
    {
        sbyte a = sbyte.MaxValue;     // 127
        sbyte b = 100;                // Normal literal
        sbyte c = default(sbyte);     // 0 (gets default value of any type!)

        int maxInt = int.MaxValue;    // 2147483647
        int minInt = int.MinValue;    // -2147483648

        float price = 99.95F;         // 'F' suffix required for float!
        double rate = 45.123456789;   // Default for decimals (D is optional)
        decimal salary = 85000.75M;   // 'M' suffix required for decimal!

        char grade = 'A';             // Single quotes for char
        string name = "Scott";        // Double quotes for string (6 chars = 12 bytes)
        bool isPassed = true;         // true or false

        System.Console.WriteLine(a);         // 127
        System.Console.WriteLine(c);         // 0
        System.Console.WriteLine(salary);    // 85000.75
        System.Console.ReadKey();
    }
}
```

---

## 12. ➕ Operators in C#

An **Operator** is a symbol that performs an action on one or more inputs (**operands**) and produces a result.

### 1. Arithmetical & Assignment Operators

| Arithmetical (`a = 10, b = 3`) | Result | Compound Assignment (`a = 10`) | Meaning | Result |
|-------------------------------|--------|-------------------------------|---------|--------|
| `a + b` (Addition) | `13` | `a += 20` | `a = a + 20` | `30` |
| `a - b` (Subtraction) | `7` | `a -= 20` | `a = a - 20` | `10` |
| `a * b` (Multiplication) | `30` | `a *= 3` | `a = a * 3` | `30` |
| `a / b` (Division) | `3.333...` (if decimal) | `a /= 3` | `a = a / 3` | `10` |
| `a % b` (Modulus / Remainder) | `1` | `a %= 3` | `a = a % 3` | `1` |

### 2. Increment (`++`) & Decrement (`--`) Animation: Pre vs Post!

> [!IMPORTANT] This is one of the most common beginner questions!
> - **Pre (`++a` / `--a`):** **Step 1:** Change variable in memory $\rightarrow$ **Step 2:** Return the NEW value.
> - **Post (`a++` / `a--`):** **Step 1:** Return the OLD value first $\rightarrow$ **Step 2:** Change variable in memory afterward.

```
🎬 Memory Trace Animation (Starting with: decimal a = 10M;)
════════════════════════════════════════════════════════════════════════
Statement                        Console Output     Memory Box [ a ]
────────────────────────────────────────────────────────────────────────
decimal a = 10M;                 (nothing)          [ 10 ]
Console.WriteLine(++a);  (PRE)   Prints: 11         [ 10 ──► 11 ] (Changed FIRST, then printed)
Console.WriteLine(a++);  (POST)  Prints: 11         [ 11 ──► 12 ] (Printed 11 FIRST, then became 12!)
Console.WriteLine(a);            Prints: 12         [ 12 ]
Console.WriteLine(--a);  (PRE)   Prints: 11         [ 12 ──► 11 ] (Changed FIRST, then printed)
Console.WriteLine(a--);  (POST)  Prints: 11         [ 11 ──► 10 ] (Printed 11 FIRST, then became 10!)
Console.WriteLine(a);            Prints: 10         [ 10 ]
════════════════════════════════════════════════════════════════════════
```

### 3. Comparison Operators (Always Return `bool`: `true` or `false`)
Assuming `a = 10`:
- `a == 10` (Equal to) $\rightarrow$ `true`
- `a != 10` (Not equal to) $\rightarrow$ `false`
- `a < 10` (Less than) $\rightarrow$ `false`
- `a > 10` (Greater than) $\rightarrow$ `false`
- `a <= 10` (Less than or equal to) $\rightarrow$ `true`
- `a >= 10` (Greater than or equal to) $\rightarrow$ `true`

### 4. Logical Operators (`&` vs `&&`, `|` vs `||`, `^`, `!`)

```
┌──────────────────────────────────────────────────────────────────────────┐
│  🔥 SHORT-CIRCUIT ANIMATION: Why && and || are faster than & and |       │
├──────────────────────────────────────────────────────────────────────────┤
│  Suppose Condition 1 is FALSE in an AND check:                           │
│                                                                          │
│  Single & (Logical AND):                                                 │
│    [ Cond 1: FALSE ] ──► Still checks [ Cond 2 ] ❌ (Wasted work!)        │
│                                                                          │
│  Double && (Conditional AND — Short-Circuit):                            │
│    [ Cond 1: FALSE ] ──► 🛑 STOPS IMMEDIATELY! Returns false! ⚡          │
│                          (Since Cond 1 is false, whole AND is false!)    │
├──────────────────────────────────────────────────────────────────────────┤
│  Suppose Condition 1 is TRUE in an OR check:                             │
│                                                                          │
│  Single | (Logical OR):                                                  │
│    [ Cond 1: TRUE ]  ──► Still checks [ Cond 2 ] ❌ (Wasted work!)        │
│                                                                          │
│  Double || (Conditional OR — Short-Circuit):                             │
│    [ Cond 1: TRUE ]  ──► 🛑 STOPS IMMEDIATELY! Returns true! ⚡           │
└──────────────────────────────────────────────────────────────────────────┘
```

| Operator | Name | Rule | Example (`a=10, b=3`) |
|----------|------|------|-----------------------|
| `&` | Logical AND | Both must be `true` (Checks both sides always) | `a == 10 & b == 10` $\rightarrow$ `false` |
| **`&&`** | **Conditional AND** | Both must be `true` (**Skips 2nd if 1st is `false`**) | `a == 10 && b == 10` $\rightarrow$ `false` |
| `\|` | Logical OR | At least one must be `true` (Checks both sides always) | `a == 10 \| b == 10` $\rightarrow$ `true` |
| **`\|\|`** | **Conditional OR** | At least one must be `true` (**Skips 2nd if 1st is `true`**) | `a == 10 \|\| b == 10` $\rightarrow$ `true` |
| **`^`** | **Logical XOR (Exclusive OR)** | **Strictly ONE** must be `true` (If both `true` $\rightarrow$ `false`!) | `a == 10 ^ b == 10` $\rightarrow$ `true` |
| **`!`** | **Logical NOT (Negation)** | Reverses `true` $\leftrightarrow$ `false` | `!(a == 10)` $\rightarrow$ `false` |

### 5. Concatenation Operator (`+`)
When **at least one** operand is a `string`, `+` glues them together into a single `string`:
```csharp
string name = "Scott";
int age = 20;
string msg = "Hey " + name + ", your age is " + age + ".";
// Result: "Hey Scott, your age is 20."
```

### 6. Ternary Conditional Operator (`? :`)
A shorthand one-line `if-else`:

```
   (Condition)  ?  Value_If_True  :  Value_If_False
        │                ▲                  ▲
        ├── If TRUE ─────┘                  │
        └── If FALSE ───────────────────────┘
```

```csharp
int age = 20;
string title = (age < 13) ? "Child" : (age >= 13 && age <= 19) ? "Teenager" : "Adult";
System.Console.WriteLine(title); // Prints: Adult
```

### 7. Operator Precedence (Who Runs First?)

```
   Expression:   double z = 10 + 4 * 30 / 10;

   Step 1 (* has higher priority than +, left-to-right with /):
                 4 * 30 = 120
   Step 2 (/ runs next):
                 120 / 10 = 12
   Step 3 (+ runs last):
                 10 + 12 = 22 ✅
```

**Priority Order (Top = Highest, Bottom = Lowest):**
1. Post-increment/decrement (`a++`, `a--`)
2. Pre-increment/decrement & Negation (`++a`, `--a`, `!`)
3. Multiplication, Division, Modulus (`*`, `/`, `%`)
4. Addition, Subtraction, Concatenation (`+`, `-`)
5. Comparison (`<`, `>`, `<=`, `>=`, `==`, `!=`)
6. Logical (`&`, `^`, `|`, `&&`, `||`)
7. Ternary (`? :`)
8. Assignment (`=`, `+=`, `-=`, `*=`, `/=`, `%=`)

---

*📖 Continue to [Part 3: Control Statements, Loops & Bank Project →](./CSharp_Complete_Notes_Part3.md)*
