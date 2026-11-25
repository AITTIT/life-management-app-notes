# Shell

In .NET MAUI, **Shell** is the application’s top-level navigation and page container.

Your `AppShell.xaml` defines the application’s navigation structure:

```xml
<Shell ...>
    <ShellContent
        Title="Add Task"
        ContentTemplate="{DataTemplate local:MainPage}"
        Route="MainPage" />
</Shell>
```

Currently, it contains one page: `MainPage`.

The startup flow is:

```text
App
  → AppShell
      → MainPage
```

`AppShell.xaml.cs` contains:

```csharp
public partial class AppShell : Shell
{
    public AppShell()
    {
        InitializeComponent();
    }
}
```

Here:

- `AppShell` is your application-specific Shell class.
- `: Shell` means it inherits from MAUI’s built-in `Shell` class.
- `InitializeComponent()` loads the structure declared in `AppShell.xaml`.

Shell becomes more useful when the application has multiple pages. For example, it can provide:

- tabs
- flyout menus
- navigation routes
- navigation between pages
- navigation history
- URI-style navigation

In this project, Shell is currently mostly a **container for the single `MainPage`**, but it establishes the navigation structure that additional pages can use later.