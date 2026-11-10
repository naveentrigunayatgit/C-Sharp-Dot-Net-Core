# 1️⃣6️⃣ CRUD Operations (UI)

---

## 16.1 Overview of CRUD Operations

### 🧒 Simple Explanation
**CRUD** represents the four fundamental operations of any database application:
- **C**reate: Add a new record (e.g. Add a Person).
- **R**ead: View records (e.g. List all persons, Search, Filter, Sort).
- **U**pdate: Edit existing details (e.g. Change address).
- **D**elete: Remove a record permanently.

---

## 16.2 Controller Attribute Routing: `[controller]` & `[action]` Tokens

Instead of hardcoding route strings, use built-in tokens:
- `[controller]` replaces itself with the current controller's name (without "Controller").
- `[action]` replaces itself with the action method's name.

```csharp
[Route("[controller]")] // Base route: /persons
public class PersonsController : Controller
{
    private readonly IPersonsService _personsService;

    public PersonsController(IPersonsService personsService)
    {
        _personsService = personsService;
    }

    [Route("[action]")] // Route: /persons/index
    [Route("/")]        // Also root: /
    public IActionResult Index(string searchBy, string? searchString, string sortBy = nameof(PersonResponse.PersonName), SortOrderOptions sortOrder = SortOrderOptions.ASC)
    {
        // 1. Searching
        List<PersonResponse> persons = _personsService.GetFilteredPersons(searchBy, searchString);

        // 2. Sorting
        List<PersonResponse> sortedPersons = _personsService.GetSortedPersons(persons, sortBy, sortOrder);

        ViewBag.SearchBy = searchBy;
        ViewBag.SearchString = searchString;
        ViewBag.SortBy = sortBy;
        ViewBag.SortOrder = sortOrder.ToString();

        return View(sortedPersons);
    }
}
```

---

## 16.3 Implementing Search & Dynamic Filtering

### 🧒 How it Works
The user selects a field from a dropdown (e.g. `PersonName`, `Email`, `Country`) and types a search phrase.
The controller filters the in-memory or database records using LINQ:

```csharp
public List<PersonResponse> GetFilteredPersons(string searchBy, string? searchString)
{
    if (string.IsNullOrEmpty(searchString))
        return GetAllPersons();

    List<Person> allPersons = _persons;

    return searchBy switch
    {
        nameof(PersonResponse.PersonName) =>
            allPersons.Where(temp => temp.PersonName != null &&
                temp.PersonName.Contains(searchString, StringComparison.OrdinalIgnoreCase))
                .Select(temp => temp.ToPersonResponse()).ToList(),

        nameof(PersonResponse.Email) =>
            allPersons.Where(temp => temp.Email != null &&
                temp.Email.Contains(searchString, StringComparison.OrdinalIgnoreCase))
                .Select(temp => temp.ToPersonResponse()).ToList(),

        _ => allPersons.Select(temp => temp.ToPersonResponse()).ToList()
    };
}
```

---

## 16.4 Implementing Table Column Sorting

When a user clicks on the **"Person Name"** table header:
- If currently sorted ASC ➡️ Sort DESC.
- If sorted DESC ➡️ Sort ASC.

```html
<!-- Table Header in Index.cshtml -->
<th>
    <a href="~/persons/index?searchBy=@ViewBag.SearchBy&searchString=@ViewBag.SearchString&sortBy=@nameof(PersonResponse.PersonName)&sortOrder=@(ViewBag.SortBy == nameof(PersonResponse.PersonName) && ViewBag.SortOrder == "ASC" ? "DESC" : "ASC")">
        Person Name
    </a>
</th>
```

---

### 🎯 Interview Questions & Answers

1. **What does the token `[Route("[controller]/[action]")]` do?**
   *Answer:* It dynamically derives the route template from the class and method names. For `PersonsController.Create()`, the URL template becomes `persons/create`.
2. **How do you preserve search criteria when changing pages or sorting?**
   *Answer:* Pass the existing `searchBy` and `searchString` values as query string parameters in the sort column links.
