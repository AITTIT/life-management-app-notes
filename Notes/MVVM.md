# MVVM

MVVM is the rule for where each piece goes. It is not a library – it is an agreement about responsibilities.

![alt text](images/image-1.png)

![alt text](images/image-2.png)

![alt text](images/image-3.png)

![alt text](images/image-4.png)

![alt text](images/image-5.png)

![alt text](images/image-6.png)

![alt text](images/image-7.png)

## The roles of View, ViewModel and Model

Yes—the **Model is often broader than just data classes**, but “Model” can mean different things depending on the architecture.

## Typical MVVM boundaries

```text
View  →  ViewModel  →  Model/application services  →  Data/infrastructure
(XAML)   (UI state)     (business rules/use cases)    (HTTP, database)
```

### View

The UI:

- XAML pages and controls
- Layout, styling, animations
- Visual event handling
- Focus and other UI-only behavior

It should not contain business rules or HTTP calls.

In your project, `MainPage.xaml.cs` is part of the View. Its `TitleEntry.Focus()` call is appropriately UI-specific.

### ViewModel

The ViewModel adapts application behavior for binding:

- Bindable properties
- Commands
- UI state such as `IsBusy`, validation messages, and selected values
- Calls to application/domain services
- Converts domain results into display-friendly values

Your `AddTaskForm.cs` is effectively a **ViewModel**, despite its name. `Title`, `Category`, `DueDate`, `SaveCommand`, `ClearCommand`, and `TitleCounter` are all presentation-facing state and behavior.

A name such as `AddTaskViewModel` would make its role clearer.

### Model

The Model usually contains the application’s actual meaning and rules:

- Domain entities, for example `TaskItem`
- Value objects, for example `Priority` or `DueDate`
- Business rules and calculations
- Domain services when a rule does not naturally belong to one entity
- Application/use-case services that coordinate operations

For example:

```csharp
public sealed class TaskItem
{
    public string Title { get; init; } = "";
    public DateTime DueDate { get; init; }
    public int Priority { get; init; }
}
```

The rule “a task title cannot exceed 40 characters” could live in the domain model or a validation service, rather than only in the ViewModel, if that rule must also apply to other clients such as an API or background job.

## Where HTTP services belong

HTTP communication is generally **data/infrastructure**, not the View itself:

```csharp
public interface ITaskService
{
    Task SaveAsync(TaskItem task);
}
```

The implementation might use `HttpClient`:

```csharp
public sealed class TaskApiService : ITaskService
{
    private readonly HttpClient _httpClient;

    public TaskApiService(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }

    public async Task SaveAsync(TaskItem task)
    {
        // Serialize and POST task to the server
    }
}
```

The ViewModel depends on the abstraction:

```csharp
private readonly ITaskService _taskService;

public async Task SaveAsync()
{
    var task = new TaskItem
    {
        Title = Title.Trim(),
        Category = Category,
        DueDate = DueDate,
        Priority = (int)Priority,
        Reminder = Reminder
    };

    await _taskService.SaveAsync(task);
}
```

So:

- `TaskItem` → domain model
- `ITaskService` → application boundary/abstraction
- `TaskApiService` and `HttpClient` → infrastructure/data access
- `AddTaskViewModel` → presentation logic
- `MainPage.xaml` → View

Your current `Save()` only builds a display string in `Result`; it does not yet persist anything. That is fine for a prototype, but real saving should normally go through an injected service rather than directly from the page.



## Services VS Model

Not exactly. **Services are usually not a fourth MVVM layer**, but they are often supporting components used by the Model/ViewModel side.

A useful distinction is:

```text
View
  ↓
ViewModel
  ↓
Application/domain services
  ↓
Infrastructure services: HTTP, database, files
```

## In the example structure

```text
Models/       Domain data and business concepts
Services/     Operations and external communication
ViewModels/   UI state and commands
Views/        UI
```

`Services/` is outside the **presentation part** of MVVM, but that does not mean it is unrelated to the Model. In a broad definition of “Model,” services can be considered part of the Model layer. In a layered architecture, however, they are often separated into:

- **Domain/application layer**: business rules and use cases
- **Infrastructure layer**: HTTP clients, database access, file storage

For example:

```text
TaskItem.cs              → domain model
ITaskService.cs          → application-facing abstraction
TaskApiService.cs        → infrastructure implementation using HttpClient
TaskListViewModel.cs     → presentation logic
TaskListPage.xaml        → View
```

The ViewModel should use a service through an interface:

```csharp
public TaskListViewModel(ITaskService taskService)
{
    _taskService = taskService;
}
```

It should not know URL paths, JSON serialization, SQL, or database details.

In your `MainPage.xaml`, the bindings such as `Title`, `DueDate`, and `SaveCommand` connect the View to `AddTaskForm`, which is acting as the ViewModel. If saving later uses an API, the ViewModel should call something like `ITaskService.SaveAsync(...)`; the HTTP implementation belongs in `Services/`.

So the short answer is:

> Services are not normally one of the three MVVM roles, but they support the Model/application side. HTTP and database services are usually treated as infrastructure, with the ViewModel depending on abstractions rather than implementations.

Folder names are conventions, not strict architectural boundaries.


### Summary
![alt text](images/image-8.png)