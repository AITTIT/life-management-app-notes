# CommunityToolkit.Mvvm


Quite an obscure topic. Go through the material more.

https://portal.vamk.fi/mod/page/view.php?id=1061290


# Plumbing that was needed without the kit:
![alt text](images/image-9.png)


In short: CommunityToolkit.Mvvm adds no new ideas to MVVM. It removes the repetitive "plumbing" you previously wrote by hand: INotifyPropertyChanged, SetProperty, Command and ChangeCanExecute. The library uses source generators: you write a field and an attribute, and the compiler writes the property and the command for you.

![alt text](images/image-10.png)


BaseViewModel manually:
![alt text](images/image-11.png)


## 4. ObservableObject – the base class
ObservableObject implements INotifyPropertyChanged and INotifyPropertyChanging and provides a SetProperty method. It corresponds to the hand-made BaseViewModel from the MVVM lecture. It can also be used without attributes:

![alt text](images/image-12.png)

![alt text](images/image-13.png)

Created behind the scenes:
![alt text](images/image-14.png)

![alt text](images/image-15.png)

![alt text](images/image-16.png)

![alt text](images/image-17.png)

![alt text](images/image-18.png)


# using statements

`using` statements are namespace shortcuts. They do **not** install or load libraries.

This project enables implicit usings in `LifeManagementApp.csproj`:

```xml
<ImplicitUsings>enable</ImplicitUsings>
```

That automatically adds common .NET namespaces such as:

```csharp
System
System.Collections.Generic
System.Linq
System.Threading
System.Threading.Tasks
```

So this file could currently begin with only:

```csharp
using CommunityToolkit.Mvvm.ComponentModel;
```

![alt text](images/image-19.png)

# C# Attributes [ObservableProperty] etc.


These are **C# attributes**. In this example, they are provided by **CommunityToolkit.Mvvm** and are processed by source generators at compile time.

```csharp
[ObservableProperty]
[NotifyPropertyChangedFor(nameof(TitleCounter))]
private string title = "";
```

### `[ObservableProperty]`

Generates a public property for the private field:

```csharp
public string Title
{
    get => title;
    set
    {
        if (SetProperty(ref title, value))
        {
            // PropertyChanged is raised automatically
        }
    }
}
```

It also enables MVVM property-change notifications without writing the property manually.

### `[NotifyPropertyChangedFor(nameof(TitleCounter))]`

Tells the toolkit that whenever `Title` changes, it should also raise a notification for `TitleCounter`.

This is useful when `TitleCounter` is calculated from `Title`, for example:

```csharp
public string TitleCounter => $"{Title.Length}/100";
```

The UI will then update both `Title` and `TitleCounter` when the title changes.

### `nameof(TitleCounter)`

`nameof` is a built-in C# operator. It produces the string `"TitleCounter"` while still allowing the compiler to detect renames or typos.


![alt text](images/image-20.png)



# [RelayCommand]

`[RelayCommand]` is an attribute from **CommunityToolkit.Mvvm** that generates an `ICommand` property from a method.

In your code:

```csharp
[RelayCommand(CanExecute = nameof(CanAddCategory))]
private void AddCategory()
```

the toolkit generates an `AddCategoryCommand` command and uses `CanAddCategory()` to determine whether the command is enabled:

- `CanAddCategory()` returns `true` → command can run
- returns `false` → command is disabled

It is typically bound from XAML like:

```xml
<Button Text="Add" Command="{Binding AddCategoryCommand}" />
```

The source generator creates the command code at compile time, so you do not need to implement `ICommand` manually. This is used in `AddTaskViewModel.cs`.