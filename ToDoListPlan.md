# LifeManagementApp


### Things to do
- Tee vikat taskit. 
- Kysy AI mitä ominaisuuksia puuttuu atm.


- What happens if there are more tasks than fit in view, does it become scrollable? TEST
- Hard to see any borders of elements in light mode, is it some setting that is causing this?
- Remove the SortOrder setting from settings and leave it only on the todolist page.


## Extra features
- Caching the latest weather for offline use
- A settings page for location and wind limit
    - Vois olla muutama isompi kaupunki ja sitte location.

Should the Result text on addtask page show only for let's say 3 seconds?



**Set one sort to be on always. When a sort is on, the button should stay down/grayed out, to imply that filter is being ran. Search functionality to tasks? Should it be so that a prio of 1, is higher than 2, I think so, so by priority sort should go ascending**


Where should a component like BoolToColorConverter go, or should I use some communitoolkit thing to do the same thing?



The color of the chosen sort button, is not intuitive being grayed out.

The "notes" information is not displayed anywhere. Next thing to do.

Sama turkoosi väri nappeihin dark modeenki

## Kysy Matilta
- Saako pipelinesta lisäpisteen?
- Millanen olis projon "small code change"?
- Kysy tentistä, millasia asioita, mitä käyty luentomatskuissa?
- "categories and filtering" Mikä tää lisätask on, elaborate





**What is the repository pattern?**

## Approach
Finish tasks first, then look at the criterion, what needs to be possibly changed/looked at.

## Recommended structure
```
LifeManagementApp/
├── Models/        TodoItem.cs, WeatherInfo.cs
├── ViewModels/    HomeViewModel.cs, TodoListViewModel.cs, AddTodoViewModel.cs
├── Views/         HomePage.xaml, TodoListPage.xaml, AddTodoPage.xaml
├── Services/      IWeatherService.cs, OpenMeteoWeatherService.cs, ITodoRepository.cs, TodoRepository.cs
├── Data/          AppDbContext.cs
├── AppShell.xaml  (navigation)
├── MauiProgram.cs (DI registrations)
└── README.md      (project plan, see the P7 template)
```

"In C# and EF Core, a **Repository** is an application design pattern that encapsulates data-access logic."

## Criteria
![alt text](images/image.png)

## Example Questions in the Presentation
![alt text](images/image-1.png)

## Checklist 

**☐ The app builds and runs from a clean clone (Windows or Android)**

**☐ Home page: top 3, weather, kitesurf alert (test the limit too, e.g. by temporarily changing it)**

**☐ To-do page: list, two sort orders, adding**

**☐ README is up to date, and the repo has no secrets and no bin/ or obj/ folders**

**☐ The README has an "AI use" section NEW**

**☐ You can explain the code of every criterion 1–7: what it does and why. Try making a small change to it without AI. NEW**

**☐ The teacher is added as a collaborator, and the link is submitted in Moodle**


## Some extra to remember
- Set fields to have max character value if they have such a limit.


## Optional tasks of in-class tasks

### In-class task 6

- Async save: make Save asynchronous: an IsBusy property, await Task.Delay(800) before the result, Save disabled while IsBusy, and "\<ActivityIndicator IsRunning="{Binding IsBusy}" />" on the page. Remember try/finally (lecture slide 11).

### In-class task 7
- Bring the colour back: add [ObservableProperty] private bool lastSaveOk; and show the result line in green or red with a DataTrigger or CommunityToolkit.Maui's BoolToObjectConverter (guide section 12). The ViewModel must still not use Colors.
- Async save: change Save to private async Task SaveAsync() with await Task.Delay(1500). Add <ActivityIndicator IsRunning="{Binding SaveCommand.IsRunning}" /> to the page. What happens to the Save button while saving? Does the command name change?
- React to a change: write partial void OnCategoryChanged(string value) that sets the priority to 4 when the category is Work.
- Validation: change the base class to ObservableValidator and replace the CanSave condition with the attributes [Required] and [MaxLength(40)] (guide section 9).


### In-class task 8

- Sorting: add the buttons By priority (priority descending, then due date ascending) and By due date to the Todo list page. Hint: var sorted = Items.OrderByDescending(i => i.Priority).ThenBy(i => i.DueDate).ToList(); and then Items.Move(oldIndex, newIndex) for each item. Why is ToList() needed?
- Open tasks in the heading: 3 tasks · 2 open. Ticking a box does not raise CollectionChanged, so subscribe to each row's PropertyChanged (new rows are in e.NewItems).
- Go to the list after saving: change Save into private async Task SaveAsync() and add await Shell.Current.GoToAsync("//TodoListPage"); at the end. Think: should a ViewModel know about Shell?
- Swipe to delete: wrap the row in a SwipeView and add a SwipeItem that uses the same DeleteCommand.
- Project Home preview: a third tab that shows the 3 most important unfinished tasks (priority descending → due date ascending).


### In-class task 9
- First-run hint: show the text You are using the default settings. at the top of the settings page only if the theme has never been saved (preferences.ContainsKey(SettingsKeys.Theme)). Where in the constructor must the check be done, and why?
- Reset with Remove: try a Reset that calls preferences.Remove(…) for every key and then reads the values again. Check with ContainsKey whether the keys are gone. Explain in the commit message why they are not.
- SecureStorage: add a field API key (demo) (IsPassword="True") to the settings page and a command that saves the value with await secureStorage.SetAsync(…). Register AddSingleton<ISecureStorage>(SecureStorage.Default), use try/catch and show only Saved ✓, never the value itself.
- Testability: write FakePreferences : IPreferences that stores the values in a Dictionary<string, object?>. In the commit message, describe how you would use it to test that AddTaskViewModel uses the saved default category. What would have to change so that SettingsViewModel could also be tested without a MAUI app? (hint: IThemeService)
- Theme-aware colours: find the hard-coded colours on the Add task and Todo list pages and replace them with AppThemeBinding, e.g. TextColor="{AppThemeBinding Light=#6B6480, Dark=#B9B2CC}". Check both themes.
- Sort order in the heading: show the order in use in the Todo list heading, e.g. 3 tasks · by due date.


### In-class task 10
- Safe write: first write to todos.json.tmp, then replace the real file with File.Move(tmp, filePath, true). If the app crashes in the middle of writing, the old file stays intact. Why is a move safer than writing directly?
- Fix the lost update: add private readonly SemaphoreSlim gate = new(1, 1); to the repository and surround every read–change–write sequence with await gate.WaitAsync(); … finally { gate.Release(); }. Repeat part 4.2: now both ticks survive. Why does the fix work only because the repository is registered as a singleton?
- The power of the interface: write InMemoryTodoRepository, which implements ITodoRepository with a plain List<TodoItem>, and change the DI line. The app works as in task 8 – it forgets everything on restart – and nothing else needs to be touched. A repository like this also lets you test the ViewModels without files.
- Load exactly once: replace bool isLoaded with a field private Task? loadTask; and write public Task LoadAsync() => loadTask ??= LoadCoreAsync();. Why is this safer if two pages call LoadAsync at almost the same time?
- Tell the user: when the file is broken (part 4.1), show a message on the Todo list page saying that the old tasks are kept in the .broken file. In which layer is the information born, and how does it travel to the page?
- Clear done: add a button to the Todo list page that deletes every ticked task. How many times is the file written if five tasks are ticked? What does that tell about JSON's limit 1?


### In-class task 12

- A query: add a method GetOpenAsync() to the repository (and the interface) that returns only the open tasks ordered by due date (Where + OrderBy). Check in the SQL log that the filtering happens in the database (WHERE NOT "t"."IsDone"), not in C#. Compare with JSON's limit 2. What would JsonTodoRepository have to do to implement the same method?
- Clear done in one statement: add DeleteDoneAsync(), which uses db.Todos.Where(t => t.IsDone).ExecuteDeleteAsync(). Check in the log that one DELETE goes to the database. Why does the store's Items list have to be updated separately?
- Import JSON once (path A): if the database is empty at start-up and todos.json exists, read the tasks from the file and add them to the database. Set Id = 0 before adding. Why? (Task 12 does this in a more general way.)
- Migrations: replace EnsureCreated with migrations following the guide page Guide: EF Core + SQLite (Code First + migrations) and add CreatedAt as a migration so that the data is kept. Note: the guide moves the database code into a class library of its own (dotnet ef does not work directly with a MAUI project) and calls the repository TodoRepository. Adapt the names to this task.

### Implement CommunityToolkit.Maui

The two most useful features: ready-made converters (no need for your own IValueConverter class) and EventToCommandBehavior, which connects any event to a command, so the code-behind stays empty:


## Formatting

1. **C# Dev Kit / Visual Studio formatter**
   - `Format Document` / `Format Selection`
   - Enable format-on-save in VS Code:
     ```json
     "[csharp]": {
       "editor.formatOnSave": true
     }
     ```

2. **`.editorconfig`**
   - Stores indentation, braces, naming, whitespace, and compiler-style preferences.
   - Your project currently has no repository-level `.editorconfig`.
   - Example:
     ```ini
     root = true

     [*.cs]
     indent_style = space
     indent_size = 4
     dotnet_sort_system_directives_first = true
     csharp_new_line_before_members_in_chained_constructs = true

     [*.xaml]
     indent_style = space
     indent_size = 4
     ```

3. **`dotnet format`**
   - Runs formatting and analyzers from the command line:
     ```powershell
     dotnet format LifeManagementApp.sln
     ```
   - Useful in CI to ensure formatting is consistent.

4. **Analyzers**
   - Built-in Roslyn analyzers catch many code-quality issues.
   - Optional packages include **StyleCop.Analyzers**, **Roslynator.Analyzers**, or **SonarAnalyzer.CSharp**.

### Line-length limits


### VS Code options

#### C#

Use **CSharpier**. It is an opinionated formatter that automatically breaks long C# expressions and argument lists.

```powershell
dotnet tool install -g csharpier
dotnet csharpier .
```

You can configure the line length in `.editorconfig`:

```ini
[*.cs]
csharpier_max_line_length = 100
```

#### XAML

Install the **XAML Styler** VS Code extension. It can split attributes across lines based on configured limits, such as maximum attribute characters or attributes per line.

This is particularly relevant to `MainPage.xaml`, where elements currently have many attributes on one line.

### Practical recommendation

For VS Code:

- **CSharpier** for `.cs`
- **XAML Styler** for `.xaml`
- Format on save for both

The standard C# Dev Kit formatter and `dotnet format` are useful for conventional formatting and analyzers, but they are not the best tools for aggressive line wrapping.




## The use of AI

- Issue Specs, writing the readme. A few commits





# Build the project:

`-f` stands for **framework**. It specifies which target framework to build.

Example:

```powershell
dotnet build .\LifeManagementApp.csproj -f net9.0-windows10.0.19041.0
```

This builds only the Windows target instead of all configured platforms.