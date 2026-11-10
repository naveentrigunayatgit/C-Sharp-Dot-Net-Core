# 1️⃣9️⃣ Advanced Unit Testing: Moq & Repository Pattern

---

## 19.1 The Repository Pattern

### 🧒 Simple Explanation
If your Service layer directly calls `_context.Persons.Add(person)` and `_context.SaveChangesAsync()`, your business logic is **tightly coupled to Entity Framework Core**!
If you want to test the Service in a unit test, you'd need a real running SQL database! 🐢

The **Repository Pattern** creates an abstraction layer between business logic and database access:
- **Repository:** Responsible *only* for raw database queries (`GetById`, `Add`, `Delete`).
- **Service:** Contains business rules, validations, calculations, and calls the Repository.
- Now, when testing the Service, you can swap the real database repository with a **Fake / Mock Repository** in memory! ⚡

```mermaid
flowchart LR
    C["🎮 Controller"] --> S["🧠 Service Layer (Business Logic)"]
    S --> R["📦 Repository Interface (IPersonsRepository)"]
    R --> EF["🗄️ SQL Database (EF Core DbContext)"]
    R -.-> Mock["🧪 Mock Repository (In-Memory for Tests)"]
```

---

## 19.2 Mocking with Moq 🎭

### 🧒 Simple Explanation
In a Unit Test, you only want to test the **Service logic** (e.g. "Does `AddPerson` validate duplicate emails?").
You don't want to insert a row into a real SQL server.
**Moq** creates an imposter/fake object in memory that pretends to be the repository!
You configure it using `.Setup()`: *"When someone calls `GetPersonById(10)`, pretend you found James and return him!"*

### 💻 Code

```csharp
using Moq;
using Xunit;
using FluentAssertions;

public class PersonsServiceTest
{
    private readonly IPersonsService _personsService;
    private readonly Mock<IPersonsRepository> _personsRepositoryMock;

    public PersonsServiceTest()
    {
        // 1. Create Mock of IPersonsRepository
        _personsRepositoryMock = new Mock<IPersonsRepository>();

        // 2. Inject Mock.Object into Service
        _personsService = new PersonsService(_personsRepositoryMock.Object);
    }

    [Fact]
    public async Task GetPersonById_ValidId_ReturnsPersonResponse()
    {
        // Arrange
        Guid personId = Guid.NewGuid();
        Person dummyPerson = new Person()
        {
            PersonId = personId,
            PersonName = "John Doe",
            Email = "john@example.com"
        };

        // Tell the mock what to return when GetPersonByIdAsync is called:
        _personsRepositoryMock
            .Setup(repo => repo.GetPersonByIdAsync(It.IsAny<Guid>()))
            .ReturnsAsync(dummyPerson);

        // Act
        PersonResponse? result = await _personsService.GetPersonByIdAsync(personId);

        // Assert (using FluentAssertions)
        result.Should().NotBeNull();
        result!.PersonId.Should().Be(personId);
        result.PersonName.Should().Be("John Doe");
    }
}
```

---

## 19.3 AutoFixture (Automatic Test Data Generation) 🪄

Tired of typing `new Person() { Name = "...", Email = "...", Address = "..." }` for 20 tests?
**AutoFixture** generates rich anonymous test objects automatically with realistic random data:

```csharp
using AutoFixture;

[Fact]
public void TestWithAutoFixture()
{
    // Arrange
    Fixture fixture = new Fixture();

    // AutoFixture fills all properties with random test values!
    Person person = fixture.Create<Person>();
    List<Person> personList = fixture.CreateMany<Person>(5).ToList();

    person.PersonName.Should().NotBeNullOrEmpty();
}
```

---

## 19.4 Fluent Assertions (Human-Readable Tests)

Instead of the robotic `Assert.Equal(expected, actual)`, **Fluent Assertions** reads like English:

```csharp
// Standard xUnit:
Assert.Equal(expected, actual);
Assert.NotNull(person);

// Fluent Assertions ⭐:
actual.Should().Be(expected);
person.Should().NotBeNull();
person.Age.Should().BeInRange(18, 65);
person.Email.Should().EndWith("@example.com");
personsList.Should().HaveCount(10);
```

---

## 19.5 Integration Testing with `WebApplicationFactory`

### 🧒 Unit Test vs Integration Test
- **Unit Test:** Tests one method in isolation with mocked dependencies.
- **Integration Test:** Boots up the **entire ASP.NET Core pipeline** in-memory (Routing, Middlewares, Controllers, Model Binding) and sends real HTTP requests!

```csharp
using Microsoft.AspNetCore.Mvc.Testing;

public class PersonsControllerIntegrationTest : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public PersonsControllerIntegrationTest(WebApplicationFactory<Program> factory)
    {
        // Spawns in-memory test server & client
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task Get_Index_ReturnsSuccessAndHtml()
    {
        // Act: Sends real GET request through the entire ASP.NET Core pipeline!
        HttpResponseMessage response = await _client.GetAsync("/persons/index");

        // Assert
        response.EnsureSuccessStatusCode(); // HTTP 200
        string responseBody = await response.Content.ReadAsStringAsync();
        responseBody.Should().Contain("Persons List");
    }
}
```

---

### 🎯 Interview Questions & Answers

1. **What is the Repository Pattern?**
   *Answer:* A design pattern that encapsulates data-access logic and exposes collection-like interfaces, decoupling business services from underlying ORMs or database schemas.
2. **What is Moq?**
   *Answer:* A mocking library for .NET used in unit tests to simulate the behavior of dependent interfaces (e.g. Repositories) without hitting real external systems.
3. **What is the difference between Unit Tests and Integration Tests?**
   *Answer:* Unit tests test individual classes in isolation by mocking all external dependencies. Integration tests test multiple integrated components (including the HTTP pipeline and database) working together.
