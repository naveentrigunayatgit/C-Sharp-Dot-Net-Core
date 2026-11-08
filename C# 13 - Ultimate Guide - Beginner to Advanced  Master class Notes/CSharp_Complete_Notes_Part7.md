# 📘 C# Complete Beginner Notes — Part 7: Arrays, Collections, Anonymous Types, Tuples, LINQ, Strings, DateTime, Math & Regex

> [!TIP] Working with groups of data (**Arrays**, **Collections**, and **LINQ**) and manipulating text/dates (**Strings**, **`StringBuilder`**, **`DateTime`**) makes up **80%+ of everyday C# coding**! Watch the visual memory diagrams below to master every collection and LINQ operator.

---

## 📑 Table of Contents
1. [Arrays in C# (`for`, `foreach`, `System.Array`, Multi-Dim, Jagged, Shallow vs. Deep Copy)](#1--arrays-in-c-for-foreach-systemarray-multi-dim-jagged-shallow-vs-deep-copy)
2. [Collections (`List<T>`, `Dictionary`, `HashSet`, `Stack`, `Queue`, `Hashtable`, `ArrayList`)](#2--collections-listt-dictionary-hashset-stack-queue-hashtable-arraylist)
3. [Collection Interfaces (`IEnumerable`, `yield return`, `IComparable`, Covariance & Contravariance)](#3--collection-interfaces-ienumerable-yield-return-icomparable-covariance--contravariance)
4. [Anonymous Types, Tuples (`ValueTuple`), Deconstruction & Discards (`_`)](#4--anonymous-types-tuples-valuetuple-deconstruction--discards-_)
5. [LINQ (Language Integrated Query)](#5--linq-language-integrated-query)
6. [`string` Immutability vs. `StringBuilder`](#6--string-immutability-vs-stringbuilder)
7. [`DateTime`, `Math` & Regular Expressions (`Regex`)](#7--datetime-math--regular-expressions-regex)

---

## 1. 📊 Arrays in C# (`for`, `foreach`, `System.Array`, Multi-Dim, Jagged, Shallow vs. Deep Copy)

### What is an Array?
An **Array** stores **multiple values of the SAME type** in a single contiguous block of **Heap memory**, accessed by a **0-based index** (`0` to `Length - 1`).

```
   int[] a = new int[5] { 10, 20, 30, 40, 50 };

   STACK                  HEAP MEMORY (a.Length == 5)
   ┌──────────────┐       ┌──────┬──────┬──────┬──────┬──────┐
   │ a = 0x400 ───┼──────►│  10  │  20  │  30  │  40  │  50  │
   └──────────────┘       └──────┴──────┴──────┴──────┴──────┘
                           a[0]   a[1]   a[2]   a[3]   a[4]
```

### Multi-Dimensional Array (`[,]`) vs. Jagged Array (`[][]`)

```
╔════════════════════════════════════════════════════════════════════════════╗
║  1. 🟦 MULTI-DIMENSIONAL ARRAY: int[,] a = new int[3, 4];                  ║
║     Every row MUST have the EXACT SAME number of columns (Rectangular Grid)║
║                                                                            ║
║       Col 0  Col 1  Col 2  Col 3                                           ║
║  Row 0 [10]   [20]   [30]   [40]                                           ║
║  Row 1 [50]   [60]   [70]   [80]                                           ║
║  Row 2 [90]   [10]   [20]   [30]                                           ║
╠════════════════════════════════════════════════════════════════════════════╣
║  2. 🪜 JAGGED ARRAY ("Array of Arrays"): int[][] j = new int[3][];         ║
║     Each row is an independent array and can have a DIFFERENT length!      ║
║                                                                            ║
║  j[0] ──► [10] [20] [30]             (Length 3)                            ║
║  j[1] ──► [40] [50] [60] [70] [80]   (Length 5)                            ║
║  j[2] ──► [90] [99]                  (Length 2)                            ║
╚════════════════════════════════════════════════════════════════════════════╝
```

### Essential `System.Array` Static Methods

| Method | What Does It Do? | Example |
|--------|------------------|---------|
| `Array.IndexOf(arr, val)` | Searches linearly and returns the **0-based index** of `val` (or **`-1`** if not found). | `Array.IndexOf(a, 30)` $\rightarrow$ `2` |
| `Array.BinarySearch(arr, val)` | Fast half-splitting search on a **SORTED array**! | `Array.BinarySearch(a, 30)` $\rightarrow$ `2` |
| `Array.Clear(arr, index, count)` | Resets elements back to their default value (`0` / `null`). | `Array.Clear(a, 0, 2);` |
| `Array.Resize(ref arr, newSize)` | Creates a new array of `newSize` and copies existing elements over. | `Array.Resize(ref a, 10);` |
| `Array.Sort(arr)` / `Array.Reverse(arr)` | Sorts in ascending order / Reverses order in-place. | `Array.Sort(a);` |

### Animation: Shallow Copy (`CopyTo` / `Clone`) vs. Deep Copy

When you have an **Array of Objects** (`Employee[]`), what happens when you copy the array?

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  ⚠️ SHALLOW COPY (arr.CopyTo() or arr.Clone())                               │
│  Copies ONLY the object references! Both arrays point to the SAME objects!   │
│                                                                              │
│   oldArray[0] ──┐          ┌────────────────────────┐                        │
│                 ├─────────►│ Shared Employee Object │ (Change one =          │
│   newArray[0] ──┘          └────────────────────────┘  changes BOTH!)        │
├──────────────────────────────────────────────────────────────────────────────┤
│  ✅ DEEP COPY (Looping & calling new Employee() / ICloneable for each item)  │
│  Creates brand-new, independent objects in Heap memory for the new array!    │
│                                                                              │
│   oldArray[0] ────────────►┌────────────────────────┐                        │
│                            │ Employee Object #1     │                        │
│                            └────────────────────────┘                        │
│   newArray[0] ────────────►┌────────────────────────┐                        │
│                            │ Cloned Employee #2     │ (100% Independent!)    │
│                            └────────────────────────┘                        │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. 🧰 Collections (`List<T>`, `Dictionary`, `HashSet`, `Stack`, `Queue`, `Hashtable`, `ArrayList`)

### Why Collections Instead of Arrays?
Arrays have a **fixed size** — once you create `new int[5]`, it cannot grow or shrink automatically. **Collections** (in `System.Collections.Generic`) **grow and shrink dynamically** as you add or remove items!

```mermaid
flowchart TD
    COL["🧰 .NET Collections"] --> GEN["✅ Generic Collections (Type-Safe, Fast, No Boxing)\nnamespace: System.Collections.Generic"]
    COL --> NONGEN["⚠️ Non-Generic Legacy Collections (Stores 'object', Uses Boxing)\nnamespace: System.Collections"]

    GEN --> L["📋 List&lt;T&gt;\nDynamic indexed list"]
    GEN --> D["🔑 Dictionary&lt;TKey, TValue&gt;\nFast Key-Value lookup"]
    GEN --> SL["🗂️ SortedList&lt;TKey, TValue&gt;\nAuto-sorted by Key"]
    GEN --> HS["🚫 HashSet&lt;T&gt;\nUnique values only (No duplicates!)"]
    GEN --> ST["🥞 Stack&lt;T&gt;\nLIFO (Last-In, First-Out)"]
    GEN --> Q["🚶‍♂️ Queue&lt;T&gt;\nFIFO (First-In, First-Out)"]

    NONGEN --> AL["ArrayList (Use List&lt;T&gt; instead)"]
    NONGEN --> HT["Hashtable (Use Dictionary instead)"]
```

### 1. `List<T>` — The Most Popular Collection in C#!

| Category | `List<T>` Methods | What They Do |
|----------|------------------|--------------|
| **Adding** | `Add(item)` / `AddRange(collection)` | Appends 1 item / multiple items to the end of the list |
| **Inserting** | `Insert(index, item)` / `InsertRange(index, col)` | Inserts at a specific index and shifts subsequent items right |
| **Removing** | `Remove(item)`, `RemoveAt(index)`, `RemoveRange(idx, cnt)`, `RemoveAll(predicate)`, `Clear()` | Removes matching item(s) and shrinks the list automatically |
| **Searching** | `Contains(item)`, `IndexOf(item)`, `BinarySearch(item)` | Checks existence or finds index |
| **Lambda Search** | `Exists(p)`, `Find(p)`, `FindIndex(p)`, `FindLast(p)`, `FindAll(p)` | Uses a Predicate Lambda (e.g., `marks.FindAll(m => m >= 35)`) |
| **Transforming** | `Sort()`, `Reverse()`, `ToArray()`, `ForEach(action)`, `ConvertAll(converter)` | Sorts, converts to array, loops, or transforms every item to a new type |

### 2. Animation: `Stack<T>` (LIFO) vs. `Queue<T>` (FIFO) vs. `HashSet<T>` vs. `Dictionary<K,V>`

```
╔═══════════════════════════════════════╦═══════════════════════════════════════╗
║  🥞 STACK<T> (Last-In, First-Out)     ║  🚶‍♂️ QUEUE<T> (First-In, First-Out)    ║
║  Like a stack of plates!              ║  Like a ticket line at a movie!       ║
╠═══════════════════════════════════════╬═══════════════════════════════════════╣
║      Push(30) ──►  ┌──────┐ ──► Pop() ║  Enqueue(30) ─► [30][20][10] ─►Dequeue║
║      Push(20)      ├──────┤  (Returns ║                  ▲        ▲           ║
║      Push(10)      │  30  │   30 1st!)║                Added    Removed       ║
║                    │  20  │           ║                Last     First (10)!   ║
║                    │  10  │           ║                                       ║
║                    └──────┘           ║  • Peek() views front item without    ║
║  • Peek() views top without removing! ║    removing it!                       ║
╠═══════════════════════════════════════╬═══════════════════════════════════════╣
║  🔑 DICTIONARY<TKey, TValue>          ║  🚫 HASHSET<T> (Unique Set Operations)║
╠═══════════════════════════════════════╬═══════════════════════════════════════╣
║  Key (Unique!) ──► Value              ║  Automatically ignores duplicates!    ║
║  [ 101 ]       ──► "Scott"            ║  • UnionWith()     (Combines sets)    ║
║  [ 102 ]       ──► "Allen"            ║  • IntersectWith() (Common items only)║
║  • ContainsKey(101)                   ║  • ExceptWith()    (Difference)       ║
╚═══════════════════════════════════════╩═══════════════════════════════════════┘
```

### Object Relations in Real Projects
- **One-to-One:** One `Student` object has a reference property to one `Branch` object (`public Branch branch { get; set; }`).
- **One-to-Many:** One `Department` object contains a `List<Employee>` property (`public List<Employee> Employees { get; set; }`).
- **Many-to-Many:** One `Student` has `List<Course>`, and each `Course` has `List<Student>`.

---

## 3. 🔌 Collection Interfaces (`IEnumerable`, `yield return`, `IComparable`, Covariance & Contravariance)

### 1. How `foreach` Actually Works Underneath (`IEnumerable` & `IEnumerator`)
Every collection implements `IEnumerable<T>`, which has a single method `GetEnumerator()`. When you run a `foreach` loop, C# translates it into calling `MoveNext()` and `Current` on the `IEnumerator`!
- **`yield return` (Iterator Method):** Lets you return elements **one by one on demand** without building a temporary `List<T>` first!

```csharp
using System;
using System.Collections.Generic;

class YieldDemo
{
    // Iterator Method using 'yield return'
    static IEnumerable<int> GetEvenNumbers()
    {
        yield return 2; // Pauses here & sends 2 to caller, resumes on next MoveNext()!
        yield return 4;
        yield return 6;
    }

    static void Main()
    {
        foreach (int n in GetEvenNumbers())
        {
            Console.Write(n + " "); // Output: 2 4 6
        }
    }
}
```

### 2. Sorting Custom Objects: `IComparable<T>` vs. `IComparer<T>`
- **`IComparable<T>` (`CompareTo`):** Implemented **inside the entity class itself** (e.g., `Employee : IComparable<Employee>`) to define the **1 default sort order** (e.g., by `EmpID`).
- **`IComparer<T>` (`Compare`):** Implemented in a **separate helper class** so you can sort by **multiple custom criteria** (e.g., by `EmpName`, by `Salary`, by `Job`)!

### 3. Covariance (`out`) vs. Contravariance (`in`) in Generic Interfaces
- **Covariance (`out T`, e.g., `IEnumerable<out T>`):** Allows passing a **more derived (Child) type** where a **Parent type** is expected (`IEnumerable<Object> list = new List<String>();` $\rightarrow$ Allowed for **reading/output**!).
- **Contravariance (`in T`, e.g., `IComparer<in T>`, `Action<in T>`):** Allows passing a **more general (Parent) type** where a **Child type** is expected (Allowed for **input parameters**!).

---

## 4. 🎁 Anonymous Types, Tuples (`ValueTuple`), Deconstruction & Discards (`_`)

### Comparison: Anonymous Types vs. `ValueTuple` (C# 7.0+)

| Feature | Anonymous Type (`new { ... }`) | `ValueTuple` (`(int, string)`) |
|---------|-------------------------------|--------------------------------|
| **Syntax** | `var p = new { Name = "Scott", Age = 20 };` | `(string Name, int Age) p = ("Scott", 20);` |
| **Mutability** | 🔒 **Read-Only** (Properties cannot be modified after creation) | ✏️ **Mutable** (Fields can be changed) |
| **Can be a Method Return Type?** | ❌ Not easily (Requires `object` or `dynamic` because type has no name!) | ✅ **YES!** Ideal for returning multiple values from a method! |

```csharp
class TupleDemo
{
    // Returning multiple named values easily using ValueTuple!
    static (int CustomerID, string CustomerName, string Email) GetCustomerDetails()
    {
        return (101, "Scott", "scott@gmail.com");
    }

    static void Main()
    {
        // Deconstructing Tuple + Using Discard '_' to ignore CustomerID!
        (_, string name, string email) = GetCustomerDetails();
        System.Console.WriteLine(name + " - " + email); // Output: Scott - scott@gmail.com
    }
}
```

---

## 5. 🔍 LINQ (Language Integrated Query)

### What is LINQ?
**LINQ** (in `using System.Linq;`) lets you filter, sort, group, project, and aggregate **any collection** (`List<T>`, Array, Database) using clean C# Lambda Expressions!

### Animation: The Core LINQ Pipeline

```
  Source Collection: List<Employee> employees
         │
         ▼  .Where(e => e.Job == "Manager")        ◄── 1. FILTER rows matching condition
         │
         ▼  .OrderBy(e => e.Salary)                ◄── 2. SORT ascending (or OrderByDescending)
         │  .ThenBy(e => e.EmpName)                ◄──    Secondary sort if salaries tie!
         │
         ▼  .Select(e => new { e.EmpName, e.Job }) ◄── 3. PROJECT / TRANSFORM columns
         │
         ▼  Result Sequence!
```

### Crucial Interview Table: `First` vs. `FirstOrDefault` vs. `Single` vs. `SingleOrDefault`

| LINQ Method | If 1 Match Found | If Multiple Matches Found | If **0 Matches** Found |
|-------------|-----------------|--------------------------|------------------------|
| **`First(predicate)`** | Returns 1st match | Returns 1st match | 💥 Throws `InvalidOperationException`! |
| ⭐ **`FirstOrDefault(predicate)`** | Returns 1st match | Returns 1st match | 🛡️ Returns **`null` / default** (Safe!) |
| **`Last(predicate)`** / **`LastOrDefault`** | Returns last match | Returns last match | 💥 Exception / 🛡️ Returns `null` |
| **`ElementAt(idx)`** / **`ElementAtOrDefault`** | Returns item at index | N/A | 💥 Exception / 🛡️ Returns `null` |
| **`Single(predicate)`** | Returns that 1 match | 💥 **Throws Exception!** (Must be strictly 1!) | 💥 Throws `InvalidOperationException`! |
| **`SingleOrDefault(predicate)`** | Returns that 1 match | 💥 **Throws Exception!** (Must be $\le 1$!) | 🛡️ Returns **`null` / default** (Safe!) |

### Code Example: LINQ Filtering, Sorting, Projection & Aggregations (`Min`, `Max`, `Sum`, `Average`, `Count`)

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

class Employee
{
    public int EmpID { get; set; }
    public string EmpName { get; set; }
    public string Job { get; set; }
    public double Salary { get; set; }
}

class LinqDemo
{
    static void Main()
    {
        List<Employee> employees = new List<Employee>()
        {
            new Employee() { EmpID = 101, EmpName = "Henry", Job = "Designer",  Salary = 7200 },
            new Employee() { EmpID = 102, EmpName = "Jack",  Job = "Developer", Salary = 4500 },
            new Employee() { EmpID = 103, EmpName = "Gabriel",Job = "Developer", Salary = 6000 },
            new Employee() { EmpID = 104, EmpName = "William",Job = "Manager",   Salary = 9500 }
        };

        // 1. Where + OrderByDescending: Get all Developers sorted by highest salary
        List<Employee> devs = employees
            .Where(e => e.Job == "Developer")
            .OrderByDescending(e => e.Salary)
            .ToList();

        // 2. FirstOrDefault: Safe lookup (returns null if not found instead of crashing!)
        Employee emp = employees.FirstOrDefault(e => e.EmpID == 104);
        Console.WriteLine("Found: " + emp?.EmpName); // William

        // 3. Aggregations: Min, Max, Sum, Average, Count
        double maxSalary = employees.Max(e => e.Salary);         // 9500
        double avgSalary = employees.Average(e => e.Salary);     // 6800
        int devCount     = employees.Count(e => e.Job == "Developer"); // 2

        Console.WriteLine($"Max: {maxSalary}, Avg: {avgSalary}, Devs: {devCount}");
    }
}
```

---

## 6. 🧵 `string` Immutability vs. `StringBuilder`

### Animation: Why `string` is Immutable vs. Why `StringBuilder` is Fast!

In C#, **`string` is IMMUTABLE** (unchangeable!). Every time you modify or append to a `string` (`s = s + " world";`), C# **cannot edit the existing string** in Heap memory — it creates a **brand-new string object** and abandons the old one for the Garbage Collector!
If you concatenate strings inside a loop 1,000 times, **`StringBuilder`** (in `System.Text`) modifies a **single mutable buffer in-place**!

```
╔══════════════════════════════════════════════════════════════════════════════╗
║  🐢 STRING (Immutable — Creates a NEW Heap Object on Every Modification!)    ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  string s = "Hello";      ──► Heap Object #1: [ "Hello" ] (Abandoned! ❌)     ║
║  s = s + " ";             ──► Heap Object #2: [ "Hello " ] (Abandoned! ❌)    ║
║  s = s + "World";         ──► Heap Object #3: [ "Hello World" ] ◄── s points ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  ⚡ STRINGBUILDER (Mutable — Updates the SAME Heap Object In-Place!)         ║
╠══════════════════════════════════════════════════════════════════════════════╣
║  StringBuilder sb = new StringBuilder("Hello");                              ║
║  sb.Append(" ");          ──► Same Heap Buffer: [ "Hello World" ] ✅         ║
║  sb.Append("World");          (Zero wasted objects!)                         ║
╚══════════════════════════════════════════════════════════════════════════════┘
```

### Essential `string` Methods Cheat Sheet

| Category | Methods / Properties | Examples (`str = "Developer"`) |
|----------|---------------------|--------------------------------|
| **Case & Trim** | `ToUpper()`, `ToLower()`, `Trim()` | `" Hi ".Trim()` $\rightarrow$ `"Hi"` |
| **Substring & Split** | `Substring(startIndex, length)`, `Split(' ')`, `string.Join(",", arr)` | `"Developer".Substring(0, 3)` $\rightarrow$ `"Dev"` |
| **Checking** | `Equals()`, `StartsWith()`, `EndsWith()`, `Contains()`, `IndexOf()`, `string.IsNullOrEmpty(s)`, `string.IsNullOrWhiteSpace(s)` | `"Developer".Contains("vel")` $\rightarrow$ `true` |
| **Modifying** | `Insert(idx, str)`, `Remove(idx, count)`, `Replace(old, new)` | `"Developer".Replace("e", "a")` |
| **Formatting** | `string.Format("{0} is {1}", name, age)` or **String Interpolation `$"..."`** | `$"Hello {name}, age {age}"` |

---

## 7. 📅 `DateTime`, `Math` & Regular Expressions (`Regex`)

### 1. `DateTime` & `TimeSpan` (`System` Structs)
```csharp
using System;

class DateAndMathDemo
{
    static void Main()
    {
        // Creating & Reading DateTime:
        DateTime now = DateTime.Now;               // Current local date & time
        DateTime dob = new DateTime(2000, 5, 15);  // Year, Month, Day

        // Formatting DateTime:
        Console.WriteLine(now.ToString("dd-MM-yyyy HH:mm:ss")); // e.g., 08-11-2026 10:15:30
        Console.WriteLine(now.ToString("dd MMM, yyyy"));        // e.g., 08 Nov, 2026

        // Date Addition & Subtraction (TimeSpan):
        DateTime nextMonth = now.AddMonths(1).AddDays(5);
        TimeSpan ageSpan = now.Subtract(dob); // or: now - dob
        Console.WriteLine("Total Days Lived: " + ageSpan.TotalDays);

        // Math Static Methods:
        Console.WriteLine(Math.Round(10.567, 2)); // 10.57
        Console.WriteLine(Math.Floor(10.9));      // 10 (Rounds down)
        Console.WriteLine(Math.Ceiling(10.1));    // 11 (Rounds up)
        Console.WriteLine(Math.Pow(2, 3));        // 8  (2^3)
        Console.WriteLine(Math.Sqrt(25));         // 5
    }
}
```

### 2. Regular Expressions (`System.Text.RegularExpressions.Regex`)
Used to validate whether input strings match a required pattern (like Email, Mobile Number, Zip Code, Password rules):
- `^[0-9]*$` or `^\d+$` $\rightarrow$ Digits only (`0` to `9`)
- `^[a-zA-Z]*$` $\rightarrow$ Alphabet letters only
- `^\d{10}$` $\rightarrow$ Strictly a 10-digit mobile number!

```csharp
using System;
using System.Text.RegularExpressions;

Regex regex = new Regex(@"^\d{10}$"); // Must be exactly 10 digits from start (^) to end ($)
bool isValidMobile = regex.IsMatch("9876543210"); // true
```

---

*⬅️ Back to [Part 6: Namespaces, Structs, Boxing, Generics, Null Handling, GC/IDisposable, Delegates, Events & Lambdas](./CSharp_Complete_Notes_Part6.md) | 📖 Continue to [Part 8: IO & Serialization, Exception Handling, 3-Tier Bank Project, Threading, Tasks, Async/Await & C# 9–13 Features →](./CSharp_Complete_Notes_Part8.md)*
