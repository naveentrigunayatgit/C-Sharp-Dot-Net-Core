# 📘 C# Complete Beginner Notes — Part 3: Control Statements, Loops & Bank Project

> [!TIP] By default, C# executes statements **top-to-bottom** line by line. **Control Statements** let you steer the flow — jumping forward based on conditions or looping backward to repeat tasks!

---

## 📑 Table of Contents
1. [Overview of Control Statements](#1--overview-of-control-statements)
2. [Conditional Statements: `if`, `if-else`, `else-if`, `nested-if`](#2--conditional-statements-if-if-else-else-if-nested-if)
3. [`switch-case` Statement](#3--switch-case-statement)
4. [`while` and `do-while` Loops](#4--while-and-do-while-loops)
5. [`for` Loop & Block-Level Scope](#5--for-loop--block-level-scope)
6. [`break` Statement](#6--break-statement)
7. [`continue` Statement](#7--continue-statement)
8. [`nested for` Loops](#8--nested-for-loops)
9. [`goto` Statement](#9--goto-statement)
10. [🏦 Harsha Bank Project — Practical Implementation](#10--harsha-bank-project--practical-implementation)

---

## 1. 🧭 Overview of Control Statements

```mermaid
flowchart TD
    CS["🧭 C# Control Statements"] --> COND["🔀 1. Conditional Statements\n(Jump Forward based on condition)"]
    CS --> LOOP["🔁 2. Looping Statements\n(Jump Backward / Repeat code)"]
    CS --> JUMP["⏭️ 3. Jumping Statements\n(Alter loop or method flow)"]

    COND --> C1["Simple if"]
    COND --> C2["if - else"]
    COND --> C3["else - if Ladder"]
    COND --> C4["Nested if"]
    COND --> C5["switch - case"]

    LOOP --> L1["while Loop"]
    LOOP --> L2["do - while Loop"]
    LOOP --> L3["for Loop"]
    LOOP --> L4["nested for Loop"]

    JUMP --> J1["break (Stop loop/switch)"]
    JUMP --> J2["continue (Skip current turn)"]
    JUMP --> J3["goto (Jump to label)"]
```

---

## 2. 🔀 Conditional Statements: `if`, `if-else`, `else-if`, `nested-if`

### All 4 Forms Visualized Side-by-Side

````carousel
```
╔══════════════════════════════════════════════════════════════╗
║  1. SIMPLE IF — "Do it ONLY if true, otherwise do nothing"   ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║                 ┌─────────────────────┐                      ║
║                 │  marks >= 35 ?      │                      ║
║                 └──────────┬──────────┘                      ║
║                            │                                 ║
║              ┌──── TRUE ───┴─── FALSE ────┐                  ║
║              ▼                            │                  ║
║   ┌─────────────────────┐                 │ (Skips block!)   ║
║   │ Print "Congrats!"   │                 │                  ║
║   └──────────┬──────────┘                 │                  ║
║              └─────────────┬──────────────┘                  ║
║                            ▼                                 ║
║                     [ Next Statement ]                       ║
╚══════════════════════════════════════════════════════════════╝
```
<!-- slide -->
```
╔══════════════════════════════════════════════════════════════╗
║  2. IF - ELSE — "Two roads: guaranteed ONE will run!"        ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║                 ┌─────────────────────┐                      ║
║                 │  marks >= 35 ?      │                      ║
║                 └──────────┬──────────┘                      ║
║                            │                                 ║
║              ┌──── TRUE ───┴─── FALSE ────┐                  ║
║              ▼                            ▼                  ║
║   ┌─────────────────────┐      ┌─────────────────────┐       ║
║   │ Print "Congrats!"   │      │ Print "Better luck" │       ║
║   └──────────┬──────────┘      └──────────┬──────────┘       ║
║              └─────────────┬──────────────┘                  ║
║                            ▼                                 ║
║                     [ Next Statement ]                       ║
╚══════════════════════════════════════════════════════════════╝
```
<!-- slide -->
```
╔══════════════════════════════════════════════════════════════╗
║  3. ELSE - IF LADDER — "Check one by one until one matches"  ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║     ┌────────────────┐   TRUE                                ║
║     │ marks >= 85 ?  ├──────────► [ Grade = 'O' ] ──┐        ║
║     └───────┬────────┘                              │        ║
║             │ FALSE                                 │        ║
║             ▼                                       │        ║
║     ┌────────────────┐   TRUE                       │        ║
║     │ marks >= 60 ?  ├──────────► [ Grade = 'A' ] ──┤        ║
║     └───────┬────────┘                              │        ║
║             │ FALSE                                 │        ║
║             ▼                                       │        ║
║     ┌────────────────┐   TRUE                       │        ║
║     │ marks >= 35 ?  ├──────────► [ Grade = 'C' ] ──┤        ║
║     └───────┬────────┘                              │        ║
║             │ FALSE (All above failed!)             │        ║
║             ▼                                       │        ║
║      [ Grade = 'F' ] ───────────────────────────────┤        ║
║                                                     ▼        ║
║                                              [ End of if ]   ║
╚══════════════════════════════════════════════════════════════╝
```
<!-- slide -->
```
╔══════════════════════════════════════════════════════════════╗
║  4. NESTED IF — "An if statement INSIDE another if!"         ║
╠══════════════════════════════════════════════════════════════╣
║                                                              ║
║     ┌──────────────────────────────┐                         ║
║     │ OUTER IF: marks >= 35 ?      │                         ║
║     └───────┬──────────────┬───────┘                         ║
║        TRUE │              │ FALSE                           ║
║             ▼              └────────────► [ Grade = 'F' ]    ║
║     ┌──────────────────────────────┐                         ║
║     │ INNER IF: marks >= 85 ?      │  ◄── Checked ONLY if    ║
║     └───────┬──────────────┬───────┘      Outer IF is TRUE!  ║
║        TRUE │              │ FALSE                           ║
║             ▼              ▼                                 ║
║     [ Grade = 'O' ]  [ Check 60..85, etc. ]                  ║
╚══════════════════════════════════════════════════════════════╝
```
````

### Complete Code Examples (`else-if` vs `nested-if`)

```csharp
class GradeCalculator
{
    static void Main()
    {
        int marks = 70;
        char gradeLetter;

        // ─── APPROACH 1: Else-If Ladder ───
        if (marks >= 85)
            gradeLetter = 'O';
        else if (marks >= 60 && marks < 85)
            gradeLetter = 'A';   // ✅ Matches here for marks = 70! Skips the rest!
        else if (marks >= 50 && marks < 60)
            gradeLetter = 'B';
        else if (marks >= 35 && marks < 50)
            gradeLetter = 'C';
        else
            gradeLetter = 'F';

        System.Console.WriteLine(gradeLetter); // Output: A

        // ─── APPROACH 2: Nested-If (Same Result!) ───
        if (marks >= 35) // Outer If: Did the student pass?
        {
            // Inner If: Checked ONLY when marks >= 35 is TRUE!
            if (marks >= 85)
                gradeLetter = 'O';
            else if (marks >= 60 && marks < 85)
                gradeLetter = 'A';
            else if (marks >= 50 && marks < 60)
                gradeLetter = 'B';
            else
                gradeLetter = 'C';
        }
        else
        {
            gradeLetter = 'F';
        }

        System.Console.WriteLine(gradeLetter); // Output: A
        System.Console.ReadKey();
    }
}
```

---

## 3. 🎛️ `switch-case` Statement

### When to Use `switch-case`?
When you want to check **a single variable** against **many exact fixed values** (like checking a grade letter `'O'`, `'A'`, `'B'`, or a menu choice `1`, `2`, `3`).

```mermaid
flowchart TD
    S["switch (gradeLetter)"] --> C1{"case 'O':"}
    C1 -->|"Match!"| A1["desc = 'Outstanding'\nbreak; ──► Exit switch"]
    C1 -->|"No Match"| C2{"case 'A':"}
    C2 -->|"Match!"| A2["desc = 'Excellent'\nbreak; ──► Exit switch"]
    C2 -->|"No Match"| C3{"case 'B':"}
    C3 -->|"Match!"| A3["desc = 'Good'\nbreak; ──► Exit switch"]
    C3 -->|"No Match"| D["default:\ndesc = 'None'\nbreak;"]
    
    A1 --> END["Next Statement after switch"]
    A2 --> END
    A3 --> END
    D --> END
```

> [!WARNING] **Never forget `break;` at the end of each `case`!**
> `break` tells C# to jump out of the `switch` block immediately after a matching case runs, preventing it from falling through into the next case.

### Code Example

```csharp
class SwitchExample
{
    static void Main()
    {
        char gradeLetter = 'A';
        string gradeDescription;

        switch (gradeLetter)
        {
            case 'O':
                gradeDescription = "Outstanding";
                break;
            case 'A':
                gradeDescription = "Excellent"; // ✅ Matches 'A', runs this, then breaks!
                break;
            case 'B':
                gradeDescription = "Good";
                break;
            case 'C':
                gradeDescription = "Average";
                break;
            case 'F':
                gradeDescription = "Fail";
                break;
            default:
                gradeDescription = "None";      // Runs if NO case above matches
                break;
        }

        System.Console.WriteLine(gradeDescription); // Output: Excellent
        System.Console.ReadKey();
    }
}
```

---

## 4. 🔁 `while` and `do-while` Loops

A **Loop** repeats a block of code as long as a condition is `true`. Every loop has **3 key parts**:
1. **Initialization** (Starting value, e.g., `int i = 1;`)
2. **Condition** (When to stop, e.g., `i <= 10`)
3. **Increment / Decrement** (Stepping forward/backward, e.g., `i++` or `i--`)

### Visual Comparison: `while` (Entry-Controlled) vs `do-while` (Exit-Controlled)

```
┌─────────────────────────────────────────┬─────────────────────────────────────────┐
│  🔍 WHILE LOOP ("Think First, Act Later")│  🚀 DO-WHILE LOOP ("Act First, Think Later")│
├─────────────────────────────────────────┼─────────────────────────────────────────┤
│                                         │                                         │
│         [ 1. Initialization ]           │         [ 1. Initialization ]           │
│                   │                     │                   │                     │
│                   ▼                     │                   ▼                     │
│        ┌──► < 2. Condition? > ──FALSE─┐ │        ┌──► [ 2. Loop Body ]            │
│        │          │ TRUE              │ │        │    (Runs AT LEAST ONCE!)       │
│        │          ▼                   │ │        │          │                     │
│        │    [ 3. Loop Body ]          │ │        │          ▼                     │
│        │          │                   │ │        │    [ 3. Increment i++ ]        │
│        │          ▼                   │ │        │          │                     │
│        └─── [ 4. Increment i++ ]      │ │        │          ▼                     │
│                                       │ │        └──TRUE── < 4. Condition? >      │
│                   ┌───────────────────┘ │                   │ FALSE               │
│                   ▼                     │                   ▼                     │
│             [ Exit Loop ]               │             [ Exit Loop ]               │
├─────────────────────────────────────────┼─────────────────────────────────────────┤
│  If condition is FALSE at start:        │  If condition is FALSE at start:        │
│  Runs **0 times**!                      │  Still runs **1 time**!                 │
└─────────────────────────────────────────┴─────────────────────────────────────────┘
```

> [!IMPORTANT] **Don't forget `i++` or `i--`!** If you forget to update the loop variable inside a `while` loop, `i` stays `1` forever (`1 <= 10` is always `true`), causing an **Infinite Loop**! ♾️

### Code Example: `while` vs `do-while` (Including the False Condition Proof!)

```csharp
class WhileAndDoWhileDemo
{
    static void Main()
    {
        // ─── 1. WHILE LOOP: Print 1 to 10 ───
        int i = 1;                         // 1. Initialization
        while (i <= 10)                    // 2. Condition
        {
            System.Console.Write(i + " "); // 3. Body
            i++;                           // 4. Increment
        }
        // Output: 1 2 3 4 5 6 7 8 9 10

        System.Console.WriteLine();

        // ─── 2. WHILE LOOP (Decremental): Print 9 down to 0 ───
        i = 9;                             // Start at 9
        while (i >= 0)                     // End at 0
        {
            System.Console.Write(i + " ");
            i--;                           // Decrement!
        }
        // Output: 9 8 7 6 5 4 3 2 1 0

        System.Console.WriteLine();

        // ─── 3. DO-WHILE LOOP when Condition is FALSE from the start! ───
        int x = 80;
        do
        {
            System.Console.WriteLine(x);   // Runs ONCE before checking condition!
            x++;
        } while (x <= 10);                 // 81 <= 10 is FALSE -> Stops! (Note the semicolon ';')
        // Output: 80

        System.Console.ReadKey();
    }
}
```

---

## 5. 🎯 `for` Loop & Block-Level Scope

### Why Do We Need `for` Loop?
In `while` and `do-while`, Initialization, Condition, and Increment are scattered across different lines. If your loop has 100 lines of code, it's hard to see them all at once!
The **`for` loop** puts all 3 parts **on a single line**:

### Animation: Execution Order Inside a `for` Loop Header

```
        Executed ONLY ONCE
          at the very start!
        ┌────────┴────────┐
   for ( int i = 1 ;   i <= 10 ;   i++ )
                       └──┬───┘   └─┬─┘
                          │         ▲
          Step 2: Check ──┘         │
          Condition                 │
             │                      │
        (If TRUE)                   │
             ▼                      │
     ┌───────────────┐              │
     │   For Block   ├──────────────┘
     │ (Loop Body)   │  Step 3: After body finishes,
     └───────────────┘  run i++, then go back to Step 2!
```

### What is a Block-Level Variable? (Scope Rule)
When you declare `int i = 1` inside `for (int i = 1; ...)`, `i` is a **block-level variable**. It lives **ONLY inside that `for` loop's `{ }` braces** and is destroyed as soon as the loop finishes!

```csharp
class ForLoopDemo
{
    static void Main()
    {
        // Loop 1: 'i' is created for this loop and destroyed when Loop 1 ends
        for (int i = 1; i <= 10; i++)
        {
            System.Console.Write(i + " ");
        }
        // System.Console.WriteLine(i); ❌ ERROR! 'i' does not exist outside the loop!

        System.Console.WriteLine();

        // Loop 2: Because 'i' from Loop 1 is gone, we can reuse the name 'i' here!
        for (int i = 9; i >= 0; i--)
        {
            System.Console.Write(i + " ");
        }

        System.Console.ReadKey();
    }
}
```

### When to Choose Which Loop?
| Loop Type | Best Used When... | Real-World Example |
|-----------|------------------|-------------------|
| **`for` Loop** | You know the **exact number of iterations** in advance. | Printing 1 to 10, iterating through an array |
| **`while` Loop** | You **don't know** how many times it will run (depends on external data). | Reading rows from a database or file until the end |
| **`do-while` Loop** | You must run the code **at least once** regardless of condition. | Showing a **User Menu** in a console app at least once! |

---

## 6. 🛑 `break` Statement

### Simple Explanation
`break` means **"EMERGENCY STOP — Exit the loop right now!"**
When C# hits `break;` inside a loop, it **immediately terminates the entire loop** and jumps to the first statement after the loop.

### Animation: `break` when `i == 5`

```
Loop: for (int i = 0; i < 10; i++)
      {
          if (i == 5) break;
          Console.Write(i + " ");
      }

Iteration Trace:
  i = 0 ──► (0 == 5? False) ──► Prints: 0
  i = 1 ──► (1 == 5? False) ──► Prints: 1
  i = 2 ──► (2 == 5? False) ──► Prints: 2
  i = 3 ──► (3 == 5? False) ──► Prints: 3
  i = 4 ──► (4 == 5? False) ──► Prints: 4
  i = 5 ──► (5 == 5? TRUE!) ──► 💥 break! ──► [ Jumps OUT of loop completely! ]
  (6, 7, 8, 9 NEVER run!)

Final Output:  0 1 2 3 4
```

> 💡 **Real-World Example:** Checking a student's marks across 6 subjects in a loop. As soon as the student fails in **1 subject**, you `break` out of the loop — no need to check the remaining subjects!

---

## 7. ⏭️ `continue` Statement

### Simple Explanation
`continue` means **"Skip ONLY this turn, and move to the next number!"**
Unlike `break` (which kills the whole loop), `continue` **skips the remaining lines in the current iteration** and jumps straight to the loop's increment (`i++`).

### Animation: `break` vs `continue` Side-by-Side

```
┌─────────────────────────────────────────┬─────────────────────────────────────────┐
│  🛑 BREAK at i == 6 (Loop 1 to 10)      │  ⏭️ CONTINUE at i == 6 (Loop 1 to 10)   │
├─────────────────────────────────────────┼─────────────────────────────────────────┤
│  1 ──► Printed ✅                       │  1 ──► Printed ✅                       │
│  2 ──► Printed ✅                       │  2 ──► Printed ✅                       │
│  3 ──► Printed ✅                       │  3 ──► Printed ✅                       │
│  4 ──► Printed ✅                       │  4 ──► Printed ✅                       │
│  5 ──► Printed ✅                       │  5 ──► Printed ✅                       │
│  6 ──► 💥 BREAK! (Loop dies here!)      │  6 ──► ⏭️ CONTINUE! (Skips printing 6,  │
│  7 ──► ❌ Never reached                 │                      jumps to i++ = 7!) │
│  8 ──► ❌ Never reached                 │  7 ──► Printed ✅                       │
│  9 ──► ❌ Never reached                 │  8 ──► Printed ✅                       │
│  10 ─► ❌ Never reached                 │  9 ──► Printed ✅                       │
│                                         │  10 ─► Printed ✅                       │
├─────────────────────────────────────────┼─────────────────────────────────────────┤
│  Output: 1 2 3 4 5                      │  Output: 1 2 3 4 5 7 8 9 10             │
└─────────────────────────────────────────┴─────────────────────────────────────────┘
```

```csharp
for (int i = 1; i <= 10; i++)
{
    if (i == 6)
    {
        continue; // Skips Console.WriteLine(i) ONLY when i is 6!
    }
    System.Console.Write(i + " ");
}
// Output: 1 2 3 4 5 7 8 9 10
```

> 💡 **Real-World Example:** Calculating monthly interest for 1,000 bank accounts in a loop. If an account is **suspended**, you use `continue` to skip interest calculation for that one account while still processing the remaining 999 accounts!

---

## 8. 🔁🔁 `nested for` Loops

### Simple Explanation
A **`nested for` loop** is a `for` loop inside another `for` loop:
- **Outer Loop (`i`):** Controls the **Rows** (how many lines).
- **Inner Loop (`j`):** Controls the **Columns** (what gets printed on each line).
- **Rule:** For **every 1 turn** of the Outer Loop, the Inner Loop runs **from start to finish**!

### Animation: Triangle Pattern (`j` runs from `1` to `i`)

```csharp
for (int i = 1; i <= 5; i++)          // Outer Loop: 5 Rows
{
    for (int j = 1; j <= i; j++)      // Inner Loop: Prints 1 up to current 'i'
    {
        System.Console.Write(j + " ");
    }
    System.Console.WriteLine();       // Jumps to next line after inner loop finishes
}
```

```
🎬 Step-by-Step Execution Trace:
──────────────────────────────────────────────────────────────────────
Outer Loop (i)   Inner Loop (j <= i) Runs...           Screen Output
──────────────────────────────────────────────────────────────────────
  i = 1          j = 1                                 1
  i = 2          j = 1, 2                              1 2
  i = 3          j = 1, 2, 3                           1 2 3
  i = 4          j = 1, 2, 3, 4                        1 2 3 4
  i = 5          j = 1, 2, 3, 4, 5                     1 2 3 4 5
──────────────────────────────────────────────────────────────────────
```

> 💡 **Real-World Example:** A bank has **100 branches** (Outer Loop runs 100 times), and each branch has **1,000 accounts** (Inner Loop runs 1,000 times per branch).

---

## 9. 🔖 `goto` Statement

### Simple Explanation
`goto` lets you jump directly to a **bookmark (Label)** anywhere inside the **same method**.
1. Create a label using `LabelName:` (with a **colon `:`**, not a semicolon!).
2. Jump to it using `goto LabelName;` (with a **semicolon `;`**).

### Animation: Forward Jump with `goto` (Skipping Lines)

```csharp
System.Console.WriteLine("USA");
System.Console.WriteLine("UK");
System.Console.WriteLine("India");

goto mylabel; // 🚀 Jumps directly to 'mylabel:' below!

System.Console.WriteLine("France"); // ❌ Skipped!
System.Console.WriteLine("Italy");  // ❌ Skipped!
System.Console.WriteLine("Iran");   // ❌ Skipped!

mylabel:      // 🔖 Bookmark (Colon ':')
System.Console.WriteLine("Nepal");
System.Console.WriteLine("Dubai");
```

```
Output:
  USA
  UK
  India
  Nepal
  Dubai
```

> [!CAUTION] **Best Practice:** Avoid using `goto` to jump backward (which creates messy, unstructured loops). Always prefer `for`, `while`, or `do-while` loops instead!

---

## 10. 🏦 Harsha Bank Project — Practical Implementation

In this course project, we build a complete **Console Banking Application (`HarshaBank.Presentation`)** step by step!

### Architecture & Navigation Flow of the Banking App

```mermaid
flowchart TD
    START(["▶ Start Harsha Bank App"]) --> LOGIN["🔐 Login Screen\nRead Username & Password\nvia Console.ReadLine()"]
    LOGIN --> CHECK_USER{"Is Username != empty?"}
    CHECK_USER -->|"No (Blank)"| EXIT["👋 Print 'Thank you'\n& Exit"]
    CHECK_USER -->|"Yes"| CHECK_PASS{"username == 'system'\nAND\npassword == 'manager'?"}
    
    CHECK_PASS -->|"False"| INVALID["❌ Print 'Invalid username\nor password'"] --> EXIT
    CHECK_PASS -->|"True"| MAIN_MENU["📋 MAIN MENU (do-while loop)\n1. Customers\n2. Accounts\n3. Funds Transfer\n4. Funds Transfer Statement\n5. Account Statement\n0. Exit"]

    MAIN_MENU --> CHOICE{"switch (mainMenuChoice)"}
    CHOICE -->|"case 1"| CUST_MENU["👥 CustomersMenu() Method\n(do-while loop until 0)\n1. Add Customer\n2. Delete Customer\n3. Update Customer\n4. View Customers\n0. Back to Main Menu"]
    CHOICE -->|"case 2"| ACC_MENU["💳 AccountsMenu() Method\n(do-while loop until 0)\n1. Add Account\n2. Delete Account\n3. Update Account\n4. View Accounts\n0. Back to Main Menu"]
    CHOICE -->|"case 0"| EXIT

    CUST_MENU -->|"Press 0"| MAIN_MENU
    ACC_MENU -->|"Press 0"| MAIN_MENU
```

### Key Concept Introduced in the Project: String-to-Int Conversion!
Remember that `System.Console.ReadLine()` **ALWAYS returns a `string`** (even if the user types `1` or `2`).
To store the user's menu choice in an `int` variable, we use one of two methods:
1. **`int.Parse( System.Console.ReadLine() )`**
2. **`System.Convert.ToInt32( System.Console.ReadLine() )`**

```
  User types: 1 ──► Console.ReadLine() returns "1" (string)
                ──► int.Parse("1") or Convert.ToInt32("1") converts it to 1 (int)
                ──► Stored in: int mainMenuChoice = 1; ✅
```

### Complete Working Code: Login + Main Menu + Customers & Accounts Menus

```csharp
class Program
{
    // 🚀 Application execution starts from Main()
    static void Main()
    {
        // 1. Display Application Title & Login Heading
        System.Console.WriteLine("************** Harsha Bank **************");
        System.Console.WriteLine("::Login Page::");

        // 2. Declare variables to store credentials (camelCase for local variables!)
        string userName = null, password = null;

        // 3. Read userName from keyboard
        System.Console.Write("Username: ");
        userName = System.Console.ReadLine();

        // 4. Ask for Password ONLY if userName is not empty!
        if (userName != "")
        {
            System.Console.Write("Password: ");
            password = System.Console.ReadLine();
        }

        // 5. Validate Credentials
        if (userName == "system" && password == "manager")
        {
            // Declare variable to store menu choice (-1 = default dummy value)
            int mainMenuChoice = -1;

            // Show Main Menu repeatedly using do-while until user presses 0
            do
            {
                System.Console.WriteLine("\n:::Main Menu:::");
                System.Console.WriteLine("1. Customers");
                System.Console.WriteLine("2. Accounts");
                System.Console.WriteLine("3. Funds Transfer");
                System.Console.WriteLine("4. Funds Transfer Statement");
                System.Console.WriteLine("5. Account Statement");
                System.Console.WriteLine("0. Exit");

                System.Console.Write("Enter choice: ");
                // Convert string from ReadLine() into int using int.Parse()
                mainMenuChoice = int.Parse(System.Console.ReadLine());

                // Check menu choice using switch-case
                switch (mainMenuChoice)
                {
                    case 1:
                        CustomersMenu(); // Calls separate method for Customers Menu
                        break;
                    case 2:
                        AccountsMenu();  // Calls separate method for Accounts Menu
                        break;
                    case 3:
                        // TODO: Funds Transfer
                        break;
                    case 4:
                        // TODO: Funds Transfer Statement
                        break;
                    case 5:
                        // TODO: Account Statement
                        break;
                }
            } while (mainMenuChoice != 0); // Keep repeating until user enters 0!
        }
        else
        {
            System.Console.WriteLine("Invalid username or password");
        }

        // 6. Exit Message
        System.Console.WriteLine("Thank you! Visit again.");
        System.Console.ReadKey();
    }

    // 👥 Separate Static Method for Customers Menu (Keeps switch-case clean!)
    static void CustomersMenu()
    {
        int customerMenuChoice = -1;

        do
        {
            System.Console.WriteLine("\n:::Customers Menu:::");
            System.Console.WriteLine("1. Add Customer");
            System.Console.WriteLine("2. Delete Customer");
            System.Console.WriteLine("3. Update Customer");
            System.Console.WriteLine("4. View Customers");
            System.Console.WriteLine("0. Back to Main Menu");

            System.Console.Write("Enter choice: ");
            // Convert string to int using System.Convert.ToInt32()
            customerMenuChoice = System.Convert.ToInt32(System.Console.ReadLine());

        } while (customerMenuChoice != 0); // Pressing 0 exits back to Main Menu!
    }

    // 💳 Separate Static Method for Accounts Menu
    static void AccountsMenu()
    {
        int accountsMenuChoice = -1;

        do
        {
            System.Console.WriteLine("\n:::Accounts Menu:::");
            System.Console.WriteLine("1. Add Account");
            System.Console.WriteLine("2. Delete Account");
            System.Console.WriteLine("3. Update Account");
            System.Console.WriteLine("4. View Accounts");
            System.Console.WriteLine("0. Back to Main Menu");

            System.Console.Write("Enter choice: ");
            accountsMenuChoice = System.Convert.ToInt32(System.Console.ReadLine());

        } while (accountsMenuChoice != 0); // Pressing 0 exits back to Main Menu!
    }
}
```

---

*⬅️ Back to [Part 1: .NET Fundamentals](./CSharp_Complete_Notes_Part1.md) | [Part 2: C# Language Fundamentals](./CSharp_Complete_Notes_Part2.md)*
