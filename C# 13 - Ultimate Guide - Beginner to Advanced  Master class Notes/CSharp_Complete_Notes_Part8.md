# 📘 C# Complete Beginner Notes — Part 8: IO & Serialization, Exception Handling, 3-Tier Bank Project, Threading, Tasks, Async/Await & C# 9–13 Features

> [!TIP] This final part takes you all the way to **Master-Level C#**! Every topic — from **File Streams** and **JSON/XML Serialization** to **Multi-Threading**, **`async` / `await`**, and the newest **C# 9, 10, 11, 12 & 13 features** — is broken down with step-by-step diagrams and beginner-friendly examples.

---

## 📑 Table of Contents
1. [Number Systems (Binary, Octal, Hex) & Character Encoding (ASCII, Unicode)](#1--number-systems-binary-octal-hex--character-encoding-ascii-unicode)
2. [`System.IO`: Files, Directories, Streams & Serialization (Binary, JSON, XML)](#2--systemio-files-directories-streams--serialization-binary-json-xml)
3. [Exception Handling (`try-catch-finally`, Custom Exceptions & Filters)](#3--exception-handling-try-catch-finally-custom-exceptions--filters)
4. [🏦 Harsha Bank Project — Complete 3-Tier Architecture (PL, BLL, DAL, Entities)](#4--harsha-bank-project--complete-3-tier-architecture-pl-bll-dal-entities)
5. [Multi-Threading & Thread Synchronization (`Thread`, `lock`, `Monitor`, Signaling)](#5--multi-threading--thread-synchronization-thread-lock-monitor-signaling)
6. [Task Parallel Library (TPL — `Task`, `Task<T>`) & `async` / `await`](#6--task-parallel-library-tpl--task-taskt--async--await)
7. [🚀 Modern C# 9, 10, 11, 12 & 13 (.NET 6–9) New Features](#7--modern-c-9-10-11-12--13-net-69-new-features)

---

## 1. 🔢 Number Systems (Binary, Octal, Hex) & Character Encoding (ASCII, Unicode)

### Number Systems Quick Reference

| Number System | Base | Allowed Digits | C# Literal Prefix / Conversion | Example for Decimal `13` |
|---------------|------|----------------|-------------------------------|--------------------------|
| **Decimal** | Base `10` | `0–9` | Normal number (`13`) | `13` |
| **Binary** | Base `2` | `0, 1` | Prefix `0b` (`0b1101`) or `Convert.ToString(13, 2)` | `1101` ($8 + 4 + 0 + 1$) |
| **Octal** | Base `8` | `0–7` | `Convert.ToString(13, 8)` / `Convert.ToInt32("15", 8)` | `15` ($1 \times 8 + 5$) |
| **Hexadecimal** | Base `16` | `0–9`, `A–F` (`10–15`) | Prefix `0x` (`0x0D`) or `Convert.ToString(13, 16)` | `D` |

### Character Encoding: Converting Text $\leftrightarrow$ Byte Arrays (`byte[]`)
Computers store everything on disk or network as **bytes (`byte[]`)**. `System.Text.Encoding` converts strings into bytes and back:
- **`Encoding.ASCII`:** 1 byte per character (7-bit, supports English `0–127` only).
- **`Encoding.Unicode` (UTF-16):** 2 bytes per character (Supports all world languages & emojis!).
- **`Encoding.UTF8`:** Variable 1 to 4 bytes per character (Standard for Web, JSON, and files!).

```csharp
byte[] bytes = System.Text.Encoding.UTF8.GetBytes("Hello C#");
string text  = System.Text.Encoding.UTF8.GetString(bytes);
```

---

## 2. 💾 `System.IO`: Files, Directories, Streams & Serialization (Binary, JSON, XML)

### Static vs. Instance IO Classes in `System.IO`

| Static Class (One-off operations) | Instance Class (Multiple operations on same file/folder) | Key Methods / Properties |
|----------------------------------|---------------------------------------------------------|--------------------------|
| **`File`** | **`FileInfo`** | `Create()`, `WriteAllText()`, `ReadAllText()`, `WriteAllLines()`, `ReadAllLines()`, `Copy()`, `Move()`, `Delete()`, `Exists()`, `.Length`, `.FullName` |
| **`Directory`** | **`DirectoryInfo`** | `CreateDirectory()`, `GetFiles()`, `GetDirectories()`, `Move()`, `Delete()`, `Exists()` |
| — | **`DriveInfo`** | `DriveInfo.GetDrives()`, `.Name`, `.DriveType`, `.TotalSize`, `.AvailableFreeSpace` |

### Animation: How Streams Work (`FileStream` + `StreamWriter` / `StreamReader`)

A **Stream** is a pipeline of bytes flowing between your C# program and a physical file on disk:

```
   👨‍💻 Your C# Code ("Hello World")
         │
         ▼  StreamWriter (Converts string ──► bytes) / BinaryWriter (Primitive types ──► bytes)
   ┌───────────────────────────────┐
   │  🌊 FileStream (Byte Pipeline)│  ◄── FileMode.Create / Open, FileAccess.Write / Read
   └──────────────┬────────────────┘
                  ▼
         📄 Physical File on Disk (c:\practice\data.txt)
```

```csharp
using System.IO;

// Using 'using' statement automatically flushes & closes the file when done!
using (StreamWriter sw = new StreamWriter(@"c:\practice\notes.txt"))
{
    sw.WriteLine("Line 1: C# Streams are easy!");
    sw.WriteLine("Line 2: Automatically closed by using block.");
}

using (StreamReader sr = new StreamReader(@"c:\practice\notes.txt"))
{
    string content = sr.ReadToEnd();
    System.Console.WriteLine(content);
}
```

### What is Serialization & Deserialization?
- **Serialization:** Converting a live **C# Object in Heap memory** into a flat format (**JSON**, **XML**, or **Binary**) so it can be saved to a file or sent over the internet!
- **Deserialization:** Reconstructing the **C# Object** back from JSON, XML, or Binary!

```mermaid
flowchart LR
    OBJ["📦 C# Object in Heap\nCustomer { ID = 101, Name = 'Scott' }"] -->|"Serialize"| JSON["📄 JSON / XML / Binary\n{ \"ID\": 101, \"Name\": \"Scott\" }"]
    JSON -->|"Deserialize"| OBJ2["📦 Restored C# Object\nCustomer { ID = 101, Name = 'Scott' }"]
```

---

## 3. 🚨 Exception Handling (`try-catch-finally`, Custom Exceptions & Filters)

### What is an Exception?
An **Exception** is a **runtime error** (like dividing by zero, reading a null object, or accessing index 10 of a 5-item array). If unhandled, your program **crashes abruptly**!

### Animation: How `try - catch - finally` Protects Your App

```
   ┌────────────────────────────────────────────────────────────┐
   │  try                                                       │
   │  {                                                         │
   │      int a = 10, b = 0;                                    │
   │      int c = a / b;       ◄── 💥 DivideByZeroException!    │
   │      Console.WriteLine(c);◄── ⏭️ Skipped! Jumps to catch!  │
   │  }                                                         │
   └─────────────────────────────┬──────────────────────────────┘
                                 │ (CLR Exception Manager catches it!)
                                 ▼
   ┌────────────────────────────────────────────────────────────┐
   │  catch (DivideByZeroException ex)                          │
   │  {                                                         │
   │      Console.WriteLine("Cannot divide by zero!");          │
   │  }                                                         │
   └─────────────────────────────┬──────────────────────────────┘
                                 │
                                 ▼ (ALWAYS runs whether error happened or not!)
   ┌────────────────────────────────────────────────────────────┐
   │  finally                                                   │
   │  {                                                         │
   │      // Close DB connections / files here!                 │
   │  }                                                         │
   └────────────────────────────────────────────────────────────┘
```

### Common Built-In Exceptions in .NET

| Exception Class | When Is It Thrown? |
|----------------|-------------------|
| **`Exception`** | Base parent class of ALL exceptions (`ex.Message`, `ex.StackTrace`, `ex.InnerException`). |
| **`FormatException`** | Converting invalid text to number (`int.Parse("abc")`). |
| **`IndexOutOfRangeException`** | Accessing an array index outside `0 .. Length - 1`. |
| **`NullReferenceException`** | Accessing a field/method on a reference variable that is `null`! |
| **`DivideByZeroException`** | Dividing an integer or decimal by `0`. |
| **`ArgumentNullException`** / **`ArgumentOutOfRangeException`** / **`ArgumentException`** | A method received `null` or an invalid argument value. |
| **`InvalidOperationException`** | Calling a method when the object is in an invalid state (e.g., `LINQ First()` on an empty list). |

### Custom Exceptions & `catch when` Exception Filters (C# 6.0+)
```csharp
using System;

// 1. Custom Exception Class (Inherits from Exception)
public class InsufficientFundsException : Exception
{
    public InsufficientFundsException(string message) : base(message) { }
}

class BankDemo
{
    static void Main()
    {
        int balance = 500, withdraw = 1000;
        try
        {
            if (withdraw > balance)
                throw new InsufficientFundsException("Balance is too low!");
        }
        // 2. 'when' Exception Filter — Only catches if condition is true!
        catch (InsufficientFundsException ex) when (balance < 0)
        {
            Console.WriteLine("Account is overdrawn: " + ex.Message);
        }
        catch (InsufficientFundsException ex)
        {
            Console.WriteLine("Transaction declined: " + ex.Message);
        }
        finally
        {
            Console.WriteLine("Thank you for using our ATM.");
        }
    }
}
```

---

## 4. 🏦 Harsha Bank Project — Complete 3-Tier Architecture (PL, BLL, DAL, Entities)

In real-world enterprise applications, we never mix Console `ReadLine`/`WriteLine` code with data storage or business rules! Instead, we split the solution into **4 separate Class Library / Console Projects**:

```mermaid
flowchart TD
    PL["🖥️ 1. Presentation Layer (HarshaBank.Presentation — .exe)\nONLY interacts with User (Console.ReadLine / WriteLine, Menus)"]
    BLL["🧠 2. Business Logic Layer (HarshaBank.BusinessLogicLayer — .dll)\nValidates rules, performs calculations, assigns CustomerCode"]
    DAL["🗄️ 3. Data Access Layer (HarshaBank.DataAccessLayer — .dll)\nStores & retrieves List&lt;Customer&gt; (Add, Update, Delete, GetCustomers)"]
    ENT["📦 4. Entities + Exceptions + Configuration (.dll)\nCustomer class (ICloneable), Custom Exceptions, Settings"]

    PL -->|"Calls"| BLL
    BLL -->|"Calls"| DAL
    PL -.->|"Uses"| ENT
    BLL -.->|"Uses"| ENT
    DAL -.->|"Uses"| ENT
```

- **Why Clone Objects in DAL (`ICloneable`)?** Since classes are Reference Types, if DAL returns a direct reference to a `Customer` object inside its private `List<Customer>`, outside code could accidentally corrupt the database list! Cloning returns a safe copy.

---

## 5. 🧵 Multi-Threading & Thread Synchronization (`Thread`, `lock`, `Monitor`, Signaling)

### What is a Thread?
By default, every C# program has **1 Main Thread** that runs code sequentially. If `Method1()` takes 10 seconds to download a file, `Method2()` is completely frozen waiting for it!
**Multi-Threading** (`System.Threading.Thread`) lets you run multiple methods **concurrently (at the same time)** on separate threads!

```
  SINGLE-THREADED (Sequential):
  Main Thread:  [─────── Method1 (5s) ───────][─────── Method2 (5s) ───────]  (Total: 10s)

  MULTI-THREADED (Concurrent):
  Thread 1:     [─────── Method1 (5s) ───────]
  Thread 2:     [─────── Method2 (5s) ───────]                                (Total: 5s! ⚡)
```

### Essential `Thread` Methods & Properties
- **`thread.Start()`:** Starts execution of the thread.
- **`Thread.Sleep(milliseconds)`:** Pauses the current thread for the specified time.
- **`thread.Join()`:** Makes the calling thread (e.g., `Main`) **wait** until `thread` finishes executing!
- **`thread.Priority`:** `Highest`, `AboveNormal`, `Normal`, `BelowNormal`, `Lowest`.

### Animation: Thread Synchronization (`lock` / `Monitor`) for Shared Resources

What happens if **two threads** try to withdraw money or access a **Shared Resource** at the exact same millisecond? Data corruption (**Race Condition**)!
The **`lock` keyword** (which uses `Monitor.Enter` and `Monitor.Exit` underneath) puts a **padlock** on the critical section so **only 1 thread can enter at a time**!

```
   Thread 1 ──► 🔓 Enters lock(_lockObj) ──► [ Uses Shared Resource ] ──► Unlocks!
   Thread 2 ──► 🛑 Waits outside in queue... ────────────────────────────► Now Thread 2 enters!
```

| Synchronization Tool | Purpose |
|---------------------|---------|
| **`lock (obj)`** / **`Monitor`** | Allows **only 1 thread** inside a critical code block at a time (`Monitor.Wait` / `Monitor.Pulse` for signaling). |
| **`ManualResetEvent`** | Like a **Toll Gate**: `WaitOne()` blocks threads; `Set()` opens the gate for **ALL waiting threads** until `Reset()` is called! |
| **`AutoResetEvent`** | Like a ** Subway Turnstile**: `Set()` lets **strictly 1 waiting thread** through and automatically closes the gate behind it! |
| **`Semaphore`** | Limits access to a resource to at most **$N$ concurrent threads** (e.g., max 3 simultaneous downloads). |
| **`Mutex`** | Like `lock`, but works **across multiple separate OS processes** (e.g., ensuring only 1 instance of your app can run). |
| **Concurrent Collections** | `ConcurrentQueue<T>`, `ConcurrentStack<T>`, `ConcurrentDictionary<K,V>` (`System.Collections.Concurrent`) — Thread-safe collections with built-in locking! |

---

## 6. ⚡ Task Parallel Library (TPL — `Task`, `Task<T>`) & `async` / `await`

### Why `Task` Instead of `Thread`?
Creating raw OS `Thread` objects is heavy on memory and hard to compose or get return values from.
**`Task` and `Task<TResult>`** (`System.Threading.Tasks`) use the **CLR Thread Pool** automatically, support returning values (`Task<int>`), chaining (`ContinueWith`), and **`async` / `await`**!

### Animation: How `async` and `await` Work (Non-Blocking Execution!)

```
  Caller calls:  string data = await ReadFileAsync();

  1. Execution enters ReadFileAsync() on current thread.
  2. Hits 'await File.ReadAllTextAsync(path)' ──► ⏳ Disk IO starts in background!
  3. ⚡ THREAD IS FREED IMMEDIATELY! (UI stays responsive / Server handles other requests!)
  4. 🔔 When Disk IO finishes, execution resumes right after 'await' and returns 'data'!
```

### Best Practices for `async` and `await`
1. Mark the method signature with **`async`**.
2. Return **`Task`** (for `void` methods) or **`Task<T>`** (for methods returning a value of type `T`). **Avoid `async void`** (except for UI event handlers)!
3. Name async methods with the **`Async` suffix** (e.g., `GetCustomerAsync()`).
4. Inside an `async` method, use **`await`** (never block threads with `.Wait()` or `.Result` when `await` can be used!).

```csharp
using System;
using System.IO;
using System.Threading.Tasks;

class AsyncDemo
{
    // Async method returning Task<string>
    static async Task<string> ReadMyFileAsync(string filePath)
    {
        using (StreamReader reader = new StreamReader(filePath))
        {
            // 'await' pauses this method WITHOUT blocking the thread!
            string content = await reader.ReadToEndAsync();
            return content;
        }
    }

    // Async Main method (C# 7.1+)
    static async Task Main()
    {
        Console.WriteLine("Reading file asynchronously...");
        string text = await ReadMyFileAsync(@"c:\practice\notes.txt");
        Console.WriteLine("File Content: " + text);
    }
}
```

---

## 7. 🚀 Modern C# 9, 10, 11, 12 & 13 (.NET 6–9) New Features

Here is your complete visual guide to all the modern C# features covered in the final sections of the course:

### 1. Code Simplification: Top-Level Statements, File-Scoped Namespaces & `global using`

```csharp
// 📄 GlobalUsings.cs (C# 10 — Applies across ALL .cs files in the project!)
global using System;
global using System.Collections.Generic;

// 📄 Employee.cs (C# 10 File-Scoped Namespace — No curly braces needed, saves indentation!)
namespace MyCompany.HR;

// C# 9 Target-Typed 'new()' expression:
// List<string> names = new();
```

### 2. Advanced Pattern Matching (C# 7 $\rightarrow$ C# 11)

```csharp
// Property Pattern, Relational Pattern (<, >=), Logical Pattern (and, or, not), and List Pattern!
string GetShippingMessage(Order order) => order switch
{
    // Property + Relational + Logical Pattern:
    { Weight: > 50, Destination.Country: "USA" } => "Heavy Domestic Shipping",
    { Weight: >= 10 and <= 50 }                  => "Standard Shipping",
    null                                         => "Invalid Order",
    _                                            => "Regular Shipping"
};

// C# 11 List & Slice Pattern (..) on Arrays/Lists:
int[] numbers = { 10, 20, 30, 40, 50 };
bool matches = numbers is [10, .., 50]; // true! Starts with 10, any middle items (..), ends with 50!
```

### 3. Immutability, `init`-Only Properties & `record` / `record struct` (C# 9 & 10)

```
┌────────────────────────────────────────────────────────────────────────────┐
│  💎 RECORDS (record class / record struct): Built for Immutable Data!      │
├────────────────────────────────────────────────────────────────────────────┤
│  public record Person(string Name, int Age);                               │
│                                                                            │
│  What the compiler auto-generates for you in ONE line:                     │
│  1. 'init'-only immutable properties (Name, Age)                           │
│  2. Value-based Equality (p1 == p2 checks VALUES, not memory addresses!)   │
│  3. Non-destructive mutation via 'with' expression:                        │
│     Person p2 = p1 with { Age = 25 }; (Clones p1 & updates only Age!)      │
│  4. Formatted ToString() & Deconstruct() method automatically!             │
└────────────────────────────────────────────────────────────────────────────┘
```

### 4. Index-From-End (`^`) & Range (`..`) Operators (C# 8+)

```
  string[] cities = { "NY", "London", "Paris", "Tokyo", "Mumbai" };
  Index from start:     0       1        2        3         4
  Index from end (^):  ^5      ^4       ^3       ^2        ^1   (Note: ^1 is the LAST item!)

  • cities[^1]    ──► "Mumbai"
  • cities[1..4]  ──► { "London", "Paris", "Tokyo" } (Start inclusive, End exclusive!)
```

### 5. C# 11, 12 & 13 Highlights Cheat Sheet

| Feature | Version | Syntax & Example |
|---------|---------|------------------|
| **Raw String Literals (`"""`)** | C# 11 | Multi-line strings with quotes/JSON without escaping backslashes:<br>`string json = """ { "name": "Scott" } """;` |
| **`required` Members** | C# 11 | Forces caller to set property in Object Initializer:<br>`public required string Name { get; init; }` |
| **`file`-Local Types** | C# 11 | `file class Helper { }` $\rightarrow$ Visible ONLY inside the current `.cs` file! |
| **Primary Constructors in Classes** | C# 12 | Declare constructor parameters right on the class header:<br>`public class Student(int id, string name) { public int ID => id; }` |
| **Collection Expressions (`[...]`)** | C# 12 | Unified clean syntax for arrays, lists, spans, and spread operator `..`:<br>`List<int> nums = [1, 2, 3, ..otherNums];` |
| **Default Lambda Parameters & Alias Any Type** | C# 12 | `var add = (int a, int b = 1) => a + b;`<br>`using Point = (int X, int Y);` |
| **`params` Collections** | C# 13 | `params` now works with `List<T>`, `IEnumerable<T>`, `Span<T>`, not just arrays! |
| **`field` Backing Keyword** | C# 13 | Access the compiler-generated backing field inside a property without declaring a separate `_field`:<br>`public int Age { get; set => field = value >= 0 ? value : 0; }` |
| **Implicit Index (`^`) in Object Initializers** | C# 13 | Initialize array elements from the end inside `{ [^1] = 50 }`! |

---

## 🎓 Complete Study Guide Navigation
- 📘 [Part 1: .NET Fundamentals (What is .NET, CLI, CLR, Architecture, .NET Core, Visual Studio)](./CSharp_Complete_Notes_Part1.md)
- 📘 [Part 2: C# Language Fundamentals (Intro, OOP Briefing, Tokens, Naming, Console, Variables, Types, Operators)](./CSharp_Complete_Notes_Part2.md)
- 📘 [Part 3: Control Statements, Loops & Bank Project Menus (`if`, `switch`, `while`, `for`, `break`, `continue`, `goto`)](./CSharp_Complete_Notes_Part3.md)
- 📘 [Part 4: OOP Basics, Classes, Objects, Fields & Methods (`static`, `const`, `readonly`, `ref`, `out`, `in`, `params`, Recursion)](./CSharp_Complete_Notes_Part4.md)
- 📘 [Part 5: Type Conversion, Constructors, Properties, Indexers, Inheritance, Abstract Classes & Interfaces](./CSharp_Complete_Notes_Part5.md)
- 📘 [Part 6: Namespaces, Structs, Boxing, Generics, Null Handling, GC/IDisposable, Delegates, Events & Lambdas](./CSharp_Complete_Notes_Part6.md)
- 📘 [Part 7: Arrays, Collections, Anonymous Types, Tuples, LINQ, Strings, DateTime, Math & Regex](./CSharp_Complete_Notes_Part7.md)
- 📘 **Part 8: IO & Serialization, Exception Handling, 3-Tier Bank Project, Threading, Tasks, Async/Await & C# 9–13 Features** *(Current File)*
