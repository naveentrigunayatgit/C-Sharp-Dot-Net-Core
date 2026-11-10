# 3️⃣1️⃣ C# Essentials for ASP.NET Core

---

## 31.1 Extension Methods

### 🧒 Simple Explanation
What if you want to add a new method to the existing C# `string` or `DateTime` class, but you don't own Microsoft's source code to edit it?
An **Extension Method** allows you to "inject" a new method into any existing class as if it were a native part of that class!

### 💻 Code

```csharp
// 1. Must be in a STATIC class
public static class StringExtensions
{
    // 2. Must be a STATIC method
    // 3. First parameter must use 'this' before the target type
    public static int WordCount(this string str)
    {
        if (string.IsNullOrWhiteSpace(str)) return 0;
        return str.Split(new[] { ' ', '.', '?' }, StringSplitOptions.RemoveEmptyEntries).Length;
    }
}

// Usage anywhere in your application:
string message = "ASP.NET Core is awesome";
int words = message.WordCount(); // Called directly on the string instance! Output: 4
```

---

## 31.2 Anonymous Methods & Lambda Expressions

```csharp
// 1. Traditional Named Method
public bool IsEven(int n) => n % 2 == 0;

// 2. Anonymous Method (Old delegate syntax)
Func<int, bool> isEvenAnon = delegate(int n) { return n % 2 == 0; };

// 3. Lambda Expression (Clean modern syntax)
Func<int, bool> isEvenLambda = n => n % 2 == 0;
```

---

## 31.3 Dictionaries & Collections

A `Dictionary<TKey, TValue>` stores data in ultra-fast `O(1)` key-value lookups:

```csharp
Dictionary<string, string> countries = new Dictionary<string, string>()
{
    { "US", "United States" },
    { "UK", "United Kingdom" },
    { "IN", "India" }
};

// Check key existence before accessing to avoid KeyNotFoundException:
if (countries.ContainsKey("IN"))
{
    string name = countries["IN"]; // "India"
}
```

---

## 31.4 LINQ In-Depth (Language Integrated Query) 🔍

LINQ allows querying collections and database tables with clean C# expressions:

```csharp
List<int> numbers = new List<int>() { 15, 3, 42, 8, 99, 24 };

// 1. OrderBy & OrderByDescending
var sortedAsc = numbers.OrderBy(n => n);
var sortedDesc = numbers.OrderByDescending(n => n);

// 2. First vs FirstOrDefault
int firstOver20 = numbers.First(n => n > 20); // 42 (Throws exception if not found!)
int firstOver100 = numbers.FirstOrDefault(n => n > 100); // 0 (Returns default 0 instead of throwing!)

// 3. Single vs SingleOrDefault
// Throws exception if 0 matches OR if MORE THAN ONE match exists!
int only42 = numbers.Single(n => n == 42); 

// 4. Select (Projection)
List<string> labels = numbers.Select(n => $"Item #{n}").ToList();

// 5. Min, Max, Count, Sum, Average
int min = numbers.Min(); // 3
int max = numbers.Max(); // 99
double avg = numbers.Average();
```

---

## 31.5 C# 9+ Top-Level Statements & Nullable Reference Types

### 1. Top-Level Statements
In modern .NET (.NET 6, 8, 10), you don't need boilerplate `namespace MyProject { class Program { static void Main() { ... } } }`.
You write executable code directly at the top of the file!

### 2. Nullable Reference Types
In modern C#, reference types (`string`, `Person`) are **non-nullable by default**:
- `string name = null;` ⚠️ Compiler warning!
- `string? name = null;` ✅ Explicitly allowed to be null.
- `name!` ➡️ Null-forgiving operator: tells the compiler *"Trust me, I know this is not null!"*.

---

### 🎯 Interview Questions & Answers

1. **How do you define a C# extension method?**
   *Answer:* Inside a `static class`, create a `static` method whose first parameter is preceded by the `this` modifier specifying the extended type.
2. **What is the difference between `First()` and `FirstOrDefault()`?**
   *Answer:* `First()` returns the first matching element and throws an `InvalidOperationException` if no elements match. `FirstOrDefault()` returns the default value for the type (`null` for objects, `0` for numbers) without throwing.
3. **What is the difference between `SingleOrDefault()` and `FirstOrDefault()`?**
   *Answer:* `FirstOrDefault()` returns the first match regardless of how many matches exist. `SingleOrDefault()` verifies that *at most one* match exists; if two or more items match, it throws an exception.
