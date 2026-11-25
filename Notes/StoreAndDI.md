# Store and Dependency Injection

TodoStore
ObservableCollection\<TodoItem>
the ONE list of the app

![alt text](images/image-21.png)


## Dependency Injection

![alt text](images/image-22.png)


Passing the `viewModel` into `AddTaskPage` uses **dependency injection**:

```csharp
public AddTaskPage(AddTaskViewModel viewModel)
{
    InitializeComponent();
    BindingContext = viewModel;
}
```

The page does not create its own dependencies. The DI container creates `AddTaskViewModel`, including its required `TodoStore`, and supplies it to the page.

Previously, if the constructor did something like:

```csharp
BindingContext = new AddTaskViewModel(...);
```

then the page was responsible for:

- Creating the view model
- Knowing which dependencies it requires
- Managing its lifetime

The injected approach provides:

- Better separation of responsibilities
- Easier unit testing, since a test view model can be passed in
- Shared dependencies such as `TodoStore`
- Centralized lifetime/configuration through DI
- Less coupling between the view and view model

The trade-off is that `AddTaskPage` must be created by the MAUI DI system. In this project, Shell resolves the page from `ContentTemplate`, so the constructor parameter can be supplied automatically—provided `AddTaskViewModel` and `TodoStore` are registered in `MauiProgram.cs`.

The page is now a consumer of the view model rather than its creator.


| Registration | Meaning |
| ----------- | ----------- |
| AddSingleton | one object for the whole app |
| AddTransient | a new object every time it is asked for |

Singleton => Koko ohjelma käyttää samaa objektia


This is dependency injection (DI). When Shell opens AddTaskPage, it sees that the constructor needs an AddTaskViewModel, whose constructor in turn needs a TodoStore. The app builds the chain itself from the registrations. AddSingleton = the same object for the whole app, AddTransient = a new object every time. DI is covered in more detail in the architecture lecture. For now it is enough to know why neither page writes new TodoStore().


![alt text](image.png)

![alt text](image-1.png)



![alt text](image-2.png)