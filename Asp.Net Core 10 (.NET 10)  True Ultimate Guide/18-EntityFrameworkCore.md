# 1️⃣8️⃣ Entity Framework Core (EF Core)

---

## 18.1 What is EF Core & ORM?

### 🧒 Simple Explanation
In old days, to read or write database data in C#, developers had to write raw ADO.NET SQL queries manually:
`"SELECT * FROM Persons WHERE Id = " + id`
This was prone to typos, SQL injection attacks, and required manually mapping every table column into C# objects line by line! 😫

**Entity Framework Core (EF Core)** is an **ORM (Object-Relational Mapper)**:
- C# Classes map to **Database Tables**!
- Class Properties map to **Columns**!
- Class Objects map to **Rows**!
- You write natural C# LINQ queries, and EF Core translates them into high-performance SQL behind the scenes! 🚀

```mermaid
flowchart LR
    App["💻 C# Application<br/>_context.Persons.Where(p => p.Age > 20)"]
    EF["⚡ EF Core Engine<br/>Translates to SQL"]
    DB[("🗄️ SQL Server Database<br/>SELECT * FROM Persons WHERE Age > 20")]
    App --> EF --> DB
```

---

## 18.2 DbContext & DbSet

### 1. `DbContext`
The heart of EF Core. It manages database connections, change tracking, caching, and transactions.

### 2. `DbSet<TEntity>`
Represents a specific database table in C#.

```csharp
// Data/ApplicationDbContext.cs
using Microsoft.EntityFrameworkCore;

public class ApplicationDbContext : DbContext
{
    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options) : base(options)
    {
    }

    public DbSet<Country> Countries { get; set; }
    public DbSet<Person> Persons { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        base.OnModelCreating(modelBuilder);

        // Seed Initial Data:
        modelBuilder.Entity<Country>().HasData(
            new Country() { CountryId = Guid.NewGuid(), CountryName = "United States" },
            new Country() { CountryId = Guid.NewGuid(), CountryName = "Canada" }
        );
    }
}
```

---

## 18.3 Connection String & Service Registration

```json
// appsettings.json
{
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Database=PersonsDatabase;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
```

```csharp
// Program.cs
builder.Services.AddDbContext<ApplicationDbContext>(options =>
{
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection"));
});
```

---

## 18.4 EF Core Migrations

### 🧒 Simple Explanation
As your application evolves, you add new properties or tables to your C# models.
**Migrations** keep your SQL Database schema in sync with your C# classes without losing existing data!

| Package Manager Console (PMC) | .NET CLI Command | What it does |
|------------------------------|------------------|--------------|
| `Add-Migration InitialCreate` | `dotnet ef migrations add InitialCreate` | Scans models and creates a migration C# file. |
| `Update-Database` | `dotnet ef database update` | Executes the SQL commands against the database. |
| `Remove-Migration` | `dotnet ef migrations remove` | Deletes the last migration if not yet applied. |

---

## 18.5 Async CRUD Operations in EF Core

Always use **Async** methods to prevent blocking the server thread pool:

```csharp
// CREATE
public async Task<Person> AddPersonAsync(Person person)
{
    _context.Persons.Add(person);
    await _context.SaveChangesAsync();
    return person;
}

// READ (Querying with LINQ)
public async Task<List<Person>> GetAllPersonsAsync()
{
    // Include performs an SQL JOIN with Countries table:
    return await _context.Persons.Include(p => p.Country).ToListAsync();
}

// READ BY ID
public async Task<Person?> GetPersonByIdAsync(Guid personId)
{
    return await _context.Persons.FirstOrDefaultAsync(p => p.PersonId == personId);
}

// UPDATE
public async Task<Person> UpdatePersonAsync(Person person)
{
    Person? existing = await _context.Persons.FindAsync(person.PersonId);
    if (existing != null)
    {
        existing.PersonName = person.PersonName;
        existing.Email = person.Email;
        await _context.SaveChangesAsync();
    }
    return existing!;
}

// DELETE
public async Task<bool> DeletePersonAsync(Guid personId)
{
    Person? person = await _context.Persons.FindAsync(personId);
    if (person == null) return false;

    _context.Persons.Remove(person);
    await _context.SaveChangesAsync();
    return true;
}
```

---

## 18.6 Fluent API vs Data Annotations

While Data Annotations (like `[Key]`, `[MaxLength(50)]`) are placed directly on model classes, **Fluent API** is configured in `OnModelCreating` to keep entity models clean:

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Person>(entity =>
    {
        entity.ToTable("tbl_Persons");
        entity.HasKey(p => p.PersonId);
        entity.Property(p => p.PersonName)
              .HasColumnName("Full_Name")
              .HasMaxLength(60)
              .IsRequired();

        // One-to-many relationship:
        entity.HasOne(p => p.Country)
              .WithMany()
              .HasForeignKey(p => p.CountryId)
              .OnDelete(DeleteBehavior.Restrict);
    });
}
```

---

## 18.7 File Generation & Upload (PDF, CSV, Excel)

### 1. CSV Generation (`CsvHelper`)
```csharp
[Route("persons-csv")]
public async Task<IActionResult> PersonsCSV()
{
    MemoryStream memoryStream = await _personsService.GetPersonsCSVAsync();
    return File(memoryStream, "text/csv", "persons.csv");
}
```

### 2. Excel Generation (`EPPlus`)
```csharp
[Route("persons-excel")]
public async Task<IActionResult> PersonsExcel()
{
    MemoryStream memoryStream = await _personsService.GetPersonsExcelAsync();
    return File(memoryStream, "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet", "persons.xlsx");
}
```

---

### 🎯 Interview Questions & Answers

1. **What is Entity Framework Core?**
   *Answer:* A lightweight, extensible, open-source, and cross-platform Object-Relational Mapper (ORM) for .NET.
2. **What is the difference between `Add()` and `SaveChangesAsync()`?**
   *Answer:* `Add()` begins tracking the new entity in memory (`EntityState.Added`). `SaveChangesAsync()` sends the actual `INSERT` SQL statement to the database.
3. **What is the purpose of `.Include()` in EF Core queries?**
   *Answer:* It enables **Eager Loading**, generating an SQL `LEFT JOIN` to load related navigation properties along with the main entity.
4. **Why use Fluent API over Data Annotations?**
   *Answer:* Fluent API provides superior configuration power (e.g. composite keys, complex relationship behaviors, table-splitting) and keeps entity classes free of database-specific attributes.
