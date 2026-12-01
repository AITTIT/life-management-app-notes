# Notes on the LifeManagementApp

**MauiProgram** is the app’s shared startup and configuration method, but it isn’t the OS-level entry point. The platform-specific startup code calls it.


Definition of MVVM.

What are EF core database contexts?

What is a CollectionView? The XAML element that supports adding several dynamic items inside it, also has the CollectionView.ItemTemplate, that specifies how the dynamic "rows" should be displayed.

What are the Repositories?
How about Stores?

-	Start going through what happens when pressing buttons.
-	What is the purpose of each file?
-	Get it to run on laptop
- Go through tests
- How to run without debugging?


Are the JsonIgnores any use anymore in the TodoItem model?


![alt text](image-11.png)
Go through the structure directories, what is under each entry.


Go through Class diagram.
Class Diagram. What does it mean that Pages/views are connected by BindingContext?

Page = view


## Models

Yes—**`TodoItem` is a database entity**, but “model” is a broader term: it just means a type that represents some data the app uses. Not every model is stored in the database.

In this app:

- **Database entities:** `TodoItem.cs` and `Category.cs`. `AppDbContext` exposes both as EF Core tables. `TodoItem.CategoryId` is the foreign-key column; `Category` and `Category.Todos` are navigation properties for the relationship, not columns themselves.
- **Weather data used by the app:** `WeatherInfo.cs` holds the weather values the app needs and includes a kite-weather check. It isn’t a database entity.
- **Weather API response shapes:** `OpenMeteoResponse.cs` and `OpenMeteoCurrent.cs` map the API’s JSON structure so the app can read it. They’re transport/deserialization models.
- **Weather cache value:** `LatestWeather.cs` combines a reading with its city and fetch time. It’s serialized to JSON in device Preferences for offline use—not stored in the database.
- **City choice:** `City.cs` represents a city and its coordinates, used to request weather.

So your understanding is right for `TodoItem` and `Category`; the other models represent API data, app-level values, or cached data.




What does this mean?
"All bindings are compiled (x:DataType);"

What do these do
[ObservableProperty]
[RelayCommand]


# DI's not hand-fed to constructors except in tests

Right—there’s no handwritten call like `new HomeViewModel(store, weatherService, preferences)` in the app’s production code. The registrations in `MauiProgram.cs` tell .NET MAUI’s dependency-injection container how to create each type; they’re instructions, not the actual construction.

When Shell creates `HomePage`—it’s listed in `AppShell.xaml`—the container supplies its `HomeViewModel`. It then resolves that view model’s constructor parameters too: `TodoStore`, `LatestWeatherService`, and `IPreferences`. That recursive resolving is the “behind the scenes” part.

Tests may construct objects themselves, but the app relies on MAUI and the DI container to wire them together at runtime.


## MauiProgram.cs

MauiApp.CreateBuilder() creates a builder. Its Services collection is where dependency-injection registrations go.



## GlobalXmlns.cs
Might be an unused file. Why was it created? Test if time.

## App.xaml
In short, this file sets up application-wide XAML resources. It doesn’t create the window or choose the theme; that behavior is in App.xaml.cs.

"Yes—`x:Class` connects a XAML file to its **code-behind class**. In `AppShell.xaml`, `x:Class="LifeManagementApp.AppShell"` names the class implemented in `AppShell.xaml.cs`. The class is `partial`, allowing the XAML compiler to generate part of it; `InitializeComponent()` loads the XAML.

“Connects” is more accurate than “binds” here: this isn’t data binding like `{Binding Title}`. It associates the XAML UI definition with its C# class."

All code-behind classes are partial because they connect to the XAML.

## App.xaml.cs

![alt text](image-12.png)


## AppShell.xaml
- <Shell starts the root MAUI Shell element. Shell provides the app’s navigation structure.
- x:Class="LifeManagementApp.AppShell" connects this XAML to the AppShell C# class in the code-behind
 
```
xmlns:views="clr-namespace:LifeManagementApp.Views"
```
- xmlns:views maps the views prefix to the LifeManagementApp.Views C# namespace, so the file can refer to page types there

Search for `GoToAsync|Routing\.RegisterRoute|Route="|HomePage|TodoListPage|AddTaskPage|Se...`

Read , lines 1 to 20
Completed with input: {
  "path": "C:\\Coding_projects\\ClientSideProgramming\\LifeManagementApp\\LifeManagementApp\\AppShell.xaml",
  "view_range": [
    1,
    20
  ]
}

`Title` and `Route` serve different purposes:

- **`Title="Home"`** is the user-facing tab label.
- **`Route="HomePage"`** is Shell’s identifier for this destination. Code can use it for navigation, for example `Shell.Current.GoToAsync("//HomePage")`. I searched the app and didn’t find an explicit `GoToAsync` call, so currently you reach this tab by tapping it; Shell still uses the route internally to identify the destination.

`ContentTemplate="{DataTemplate views:HomePage}"` tells Shell **what page to show** for this tab:

- `views:HomePage` refers to the `HomePage` type in the `LifeManagementApp.Views` namespace.
- `DataTemplate` wraps that page type in a template, so Shell can create the page when it needs to display the tab.

Here, `DataTemplate` is a **page template**, not a template for an item in a list. The `Route` identifies the destination; the `ContentTemplate` supplies its page. This pattern appears in `AppShell.xaml`.


## HomePage.xaml

- ContentPage.Title="Home" is the title of the active page. In a Shell app, it’s typically shown in the navigation bar at the top; it isn’t text inside the page content.

Sets this:

![alt text](image-13.png)



## Example Questioning

#	Who	What happens
- 1	Teacher	Show how the program runs when the user presses the weather Refresh button.
- 2	Student	Opens the ViewModel and shows the function where execution starts, e.g. RefreshWeatherAsync().
- 3	Teacher	How does the program know that execution starts in this function?
- 4	Student	Shows the button's Command binding in the XAML page, e.g. Command="{Binding RefreshWeatherCommand}", and explains that pressing the button runs the ViewModel's command.
- 5	Teacher	The binding says RefreshWeatherCommand, but the function is called RefreshWeatherAsync. How does the binding find the function?
- 6	Student	Explains that the function has the [RelayCommand] attribute from the CommunityToolkit.Mvvm library. The library generates a RefreshWeatherCommand property from it (Async is dropped from the end and Command is added), and the binding refers to that property.
- 7	Student	Goes through the function line by line and tells what each line does. The teacher may ask follow-up questions on any line.
- 8	Student	When a line calls a function in your own service (e.g. _weatherService.GetWeatherAsync(...)), the student shows where that function is and goes through it line by line too. You do not need to show the implementation of framework functions (e.g. HttpClient.GetAsync, EF Core's SaveChangesAsync). It is enough to tell what the call does.
- 9	Student	Returns to the ViewModel and continues until the last line of the refresh function has been explained and the teacher's questions have been answered.

Create a similar flow of what happens when pressing save, or other buttons.

Continue with HomePage.xaml


![alt text](image-14.png)

![alt text](image-15.png)

![alt text](image-16.png)