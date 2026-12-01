# Exam Preparation

## What the exam covers

- 1. C#: interfaces and inheritance (virtual/override), collections (List, Dictionary), delegates, lambdas and events, LINQ, exceptions, async/await
- 2. MVVM, XAML, Binding: MAUI app startup, XAML and layouts (Grid, Margin/Padding), events and commands, data binding and INotifyPropertyChanged, ObservableCollection, MVVM and CommunityToolkit.Mvvm
- 3. Pages and navigation: Shell and tabs, dependency injection (AddSingleton / AddTransient), Preferences
- 4. APIs, Databases, Files: JSON serialization, HttpClient and REST APIs, SQLite + EF Core


## Virtual keyword
![alt text](image.png)

- virtual tells C# that the method can be overridden in a derived class.
- override tells C# that the derived class is providing a new implementation of that virtual method.
- At runtime, C# determines which implementation to execute based on the actual object type, not the reference type.

Parent class 'virtual' -> Child class 'override'

![alt text](image-1.png)


![alt text](image-2.png)

## Delegates

In C#, a **delegate** is a type that represents a reference to a method. It allows you to store a method in a variable, pass methods as arguments to other methods, and invoke methods indirectly.

You can think of a delegate as a type-safe function pointer: it specifies what kind of method it can reference, including its parameters and return type.

Let's go through it step by step.

## **1. Defining a delegate**

You define a delegate using the `delegate` keyword.

```
delegate void MyDelegate(string message);
```

This defines a delegate type called `MyDelegate`.

It specifies that any method assigned to a variable of this type must:

- Return `void`.
- Accept one `string` parameter.

For example, we can create a method that matches this signature:

```
static void PrintMessage(string message)
{
    Console.WriteLine(message);
}
```

We can now assign that method to a delegate:

```
MyDelegate myDelegate = PrintMessage;
```

And invoke it:

```
myDelegate("Hello world!");
```

Output:

```
Hello world!
```

Notice that we are calling the method through the delegate variable rather than calling `PrintMessage()` directly.

## **2. Passing delegates as method parameters**

One of the main purposes of delegates is that you can pass methods as arguments to other methods.

For example:

```
delegate void MyDelegate(string message);

static void PrintMessage(string message)
{
    Console.WriteLine(message);
}

static void Execute(MyDelegate action)
{
    action("Hello from Execute!");
}
```

We can now call:

```
Execute(PrintMessage);
```

Output:

```
Hello from Execute!
```

What happens here?

1. We pass `PrintMessage` as an argument to `Execute()`.
2. The `Execute()` method receives it through its `MyDelegate` parameter.
3. `Execute()` invokes the method through `action`.

This is particularly useful when you want to make methods configurable regarding what actions they perform.

## **3. Built-in delegates: Action and Func**

You don't always need to define your own delegate types.

C# provides several built-in generic delegate types. The two most commonly used are `Action` and `Func`.

**Action**

Represents a method that returns `void`.

For example:

```
Action<string> printMessage = message =>
{
    Console.WriteLine(message);
};

printMessage("Hello!");
```

This is essentially equivalent to our earlier `MyDelegate` example.

**Func**

Represents a method that returns a value.

For example:

```
Func<int, int, int> add = (a, b) =>
{
    return a + b;
};

int result = add(5, 3);

Console.WriteLine(result);
```

Output:

```
8
```

The generic types specify the parameter types and return type. The last type is always the return type.

| Delegate           | Purpose                             |
| ------------------ | ----------------------------------- |
| `Action`           | No parameters, returns void         |
| `Action<T>`        | Accepts parameters, returns void    |
| `Func<TResult>`    | No parameters, returns TResult      |
| `Func<T, TResult>` | Accepts parameters, returns TResult |
| `Predicate<T>`     | Accepts T, returns bool             |

## **4. Delegates and events**

Delegates are also the foundation of the C# event system.

For example, imagine a button in a MAUI application:

```
public class MyButton
{
    public event Action Clicked;

    public void Click()
    {
        Clicked?.Invoke();
    }
}
```

Another class can subscribe to the event:

```
MyButton button = new MyButton();

button.Clicked += () =>
{
    Console.WriteLine("Button was clicked!");
};
```

Whenever `Click()` is called, the subscribed method gets executed.

Here:

- `event` restricts how other classes can interact with the delegate.
- `+=` subscribes a method to the event.
- `Invoke()` executes the subscribed methods.
- `?.` ensures that the event is only invoked if there are subscribers.

This is particularly useful in GUI applications, where you want one component to notify other parts of the application when something happens.

## **5. Summary**

The important concepts to understand are:

- **Delegate:** A type-safe reference to a method.
- **delegate keyword:** Used to define your own delegate types.
- **Action:** A built-in delegate for methods returning `void`.
- **Func:** A built-in delegate for methods returning a value.
- **Events:** A mechanism built on delegates that allows objects to notify subscribers when something happens.

The central idea is that delegates allow you to treat methods almost like variables: you can assign them, pass them to other methods, and execute them later.

This is a fundamental concept in C#, particularly when working with events, callbacks, asynchronous programming, and LINQ.

## Lecture 1
![alt text](image-3.png)

![alt text](image-4.png)

![alt text](image-5.png)

![alt text](image-6.png)

![alt text](image-7.png)

![alt text](image-8.png)

![alt text](image-9.png)

![alt text](image-10.png)