# XAML elements

```xml
<ContentPage
    xmlns:local="clr-namespace:LifeManagementApp"
    x:DataType="local:AddTaskForm">
```

- `<ContentPage>` is an **element**. In .NET MAUI, it represents a XAML object/control: a page that can contain one main content element.
- `xmlns:local` and `x:DataType` are **attributes** on that element.
- `xmlns` means **XML namespace**.
- `local` is the prefix being defined.
- `x:DataType` is an attached XAML directive/property from the XAML language namespace.
- `x` is another namespace prefix, declared earlier:

```xml
xmlns:x="http://schemas.microsoft.com/winfx/2009/xaml"
```

The opening element ends at `>`:

```xml
<ContentPage ...>
```

The corresponding closing element is:

```xml
</ContentPage>
```

Inside it are child elements, such as:

```xml
<Grid>
    <Label />
    <Button />
</Grid>
```

In this file, `ContentPage` is both an XML/XAML element and a .NET MAUI `ContentPage` class instance created by the XAML loader.


The binding Looks like a string but is not

![alt text](images/image.png)


`ReturnCommand` is a command that runs when the user presses the **Return/Enter key** on the keyboard while the `Entry` is focused.

```xml
<Entry
    Text="{Binding Title}"
    ReturnCommand="{Binding SaveCommand}" />
```

This means:

1. The user enters a title.
2. They press Return.
3. MAUI executes `AddTaskForm.SaveCommand`.
4. The command’s `CanSave` method determines whether execution is allowed.
5. If allowed, `Save()` runs.

In `AddTaskForm.cs`:

```csharp
SaveCommand = new Command(Save, CanSave);
```

So `ReturnCommand` is effectively the keyboard equivalent of assigning the same command to the Save button:

```xml
<Button Command="{Binding SaveCommand}" />
```

It requires the page’s `BindingContext` to be an `AddTaskForm` instance. `ReturnCommandParameter` could optionally provide an argument to the command, but it is not needed here.
