# 1️⃣5️⃣ Unit Testing with xUnit

---

## 15.1 What is Unit Testing & xUnit?

### 🧒 Simple Explanation
When you make a change in your code, how do you know you didn't accidentally break something else?
Testing manually by opening the browser and clicking 50 buttons takes 15 minutes every time!
A **Unit Test** is an automated small program that calls a single C# method with test inputs and asserts whether the result matches the expected output in **milliseconds**! ⚡

**xUnit** is the premier open-source unit testing framework for .NET.

---

## 15.2 The AAA Pattern: Arrange, Act, Assert

Every well-structured unit test follows 3 clean steps:

| Step | Action | Analogy (Baking) 🎂 |
|------|--------|---------------------|
| **1. Arrange** | Set up test data, mock objects, and variables | Gather flour, eggs, sugar on counter |
| **2. Act** | Call the actual method you want to test | Put cake in oven & bake |
| **3. Assert** | Verify that the result matches expectations | Taste cake: is it sweet and cooked? |

```mermaid
flowchart LR
    A["1. Arrange<br/>(Prepare inputs & objects)"] --> B["2. Act<br/>(Invoke target method)"]
    B --> C["3. Assert<br/>(Verify expected outcome)"]
```

---

## 15.3 `[Fact]` vs `[Theory]`

### 1. `[Fact]` (Single test scenario)
Runs once with hardcoded parameters:
```csharp
[Fact]
public void Add_TwoNumbers_ReturnsSum()
{
    // Arrange
    int a = 10, b = 20;

    // Act
    int result = a + b;

    // Assert
    Assert.Equal(30, result);
}
```

### 2. `[Theory]` & `[InlineData]` (Data-driven test)
Runs multiple times with different datasets:
```csharp
[Theory]
[InlineData(2, 3, 5)]
[InlineData(10, -5, 5)]
[InlineData(0, 0, 0)]
public void Add_VariousNumbers_ReturnsCorrectSum(int a, int b, int expected)
{
    int result = a + b;
    Assert.Equal(expected, result);
}
```

---

## 15.4 The DTO Pattern (Data Transfer Objects)

In clean enterprise development, never expose raw Database Entities directly to callers!
Use **DTOs**:
- **Request DTO:** `PersonAddRequest` (contains only the fields required to create a person).
- **Response DTO:** `PersonResponse` (sanitized fields returned to caller).

```csharp
// Entities/Person.cs (Database table representation)
public class Person
{
    public Guid PersonId { get; set; }
    public string? PersonName { get; set; }
    public string? Email { get; set; }
    public DateTime? DateOfBirth { get; set; }
    public string? Gender { get; set; }
    public Guid? CountryId { get; set; }
    public string? Address { get; set; }
    public bool ReceiveNewsLetters { get; set; }
}

// ServiceContracts/DTO/PersonAddRequest.cs
public class PersonAddRequest
{
    [Required(ErrorMessage = "Person Name cannot be blank")]
    public string? PersonName { get; set; }

    [Required]
    [EmailAddress]
    public string? Email { get; set; }

    public DateTime? DateOfBirth { get; set; }
    public string? Gender { get; set; }
    public Guid? CountryId { get; set; }
    public string? Address { get; set; }
    public bool ReceiveNewsLetters { get; set; }

    public Person ToPerson() => new Person()
    {
        PersonName = PersonName,
        Email = Email,
        DateOfBirth = DateOfBirth,
        Gender = Gender,
        CountryId = CountryId,
        Address = Address,
        ReceiveNewsLetters = ReceiveNewsLetters
    };
}
```

---

## 15.5 Test-Driven Development (TDD) Workflow

```
🔴 RED:    Write a failing unit test for functionality not yet written.
🟢 GREEN:  Write the simplest code to make the test pass.
🔵 REFACTOR: Clean up and optimize the code while keeping tests green.
```

### 💻 Code Example: Testing `AddPerson`

```csharp
public class PersonsServiceTest
{
    private readonly IPersonsService _personsService;

    public PersonsServiceTest()
    {
        _personsService = new PersonsService();
    }

    // Test 1: Null request should throw ArgumentNullException
    [Fact]
    public void AddPerson_NullRequest_ThrowsArgumentNullException()
    {
        // Arrange
        PersonAddRequest? request = null;

        // Act & Assert
        Assert.Throws<ArgumentNullException>(() =>
        {
            _personsService.AddPerson(request);
        });
    }

    // Test 2: Blank PersonName should throw ArgumentException
    [Fact]
    public void AddPerson_BlankName_ThrowsArgumentException()
    {
        // Arrange
        PersonAddRequest request = new PersonAddRequest() { PersonName = "" };

        // Act & Assert
        Assert.Throws<ArgumentException>(() =>
        {
            _personsService.AddPerson(request);
        });
    }

    // Test 3: Valid Person details should return PersonResponse with generated Guid
    [Fact]
    public void AddPerson_ValidDetails_Success()
    {
        // Arrange
        PersonAddRequest request = new PersonAddRequest()
        {
            PersonName = "Mary Smith",
            Email = "mary@example.com",
            Gender = "Female",
            DateOfBirth = DateTime.Parse("1995-04-12")
        };

        // Act
        PersonResponse response = _personsService.AddPerson(request);

        // Assert
        Assert.NotNull(response);
        Assert.NotEqual(Guid.Empty, response.PersonId);
        Assert.Equal(request.PersonName, response.PersonName);
    }
}
```

---

## 15.6 `ITestOutputHelper` (Printing Output in Tests)

`Console.WriteLine()` does not show up in the Visual Studio Test Explorer window.
Use **`ITestOutputHelper`**:

```csharp
public class SampleTest
{
    private readonly ITestOutputHelper _testOutputHelper;

    public SampleTest(ITestOutputHelper testOutputHelper)
    {
        _testOutputHelper = testOutputHelper;
    }

    [Fact]
    public void TestCalculation()
    {
        _testOutputHelper.WriteLine("Starting calculation test...");
        Assert.True(true);
    }
}
```

---

### 🎯 Interview Questions & Answers

1. **What is the AAA pattern in unit testing?**
   *Answer:* Arrange (prepare data/mocks), Act (execute target method), and Assert (verify result matches expected condition).
2. **What is the difference between `[Fact]` and `[Theory]` in xUnit?**
   *Answer:* `[Fact]` executes a single invariant test case. `[Theory]` executes a test method multiple times using parameterized data supplied by attributes like `[InlineData]`.
3. **Why use DTOs instead of passing Entities directly to Service methods?**
   *Answer:* DTOs decouple service contracts from the database schema, protect against overposting, and allow tailor-made validation for specific user operations.
