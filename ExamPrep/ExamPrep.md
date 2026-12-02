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

## Classes and Inheritance

![alt text](image-11.png)

![alt text](image-12.png)



## Record VS Classes

In C#, **records** are reference types (or value types, if using `record struct`) designed primarily for representing data. Their main advantage over regular classes is that they provide several useful data-oriented features automatically, reducing boilerplate code.

## **1. Value-based equality instead of reference-based equality**

This is probably the most important difference.

With regular classes, two objects are considered equal by default only if they reference the same object in memory.

```
public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}

Person person1 = new Person { Name = "John", Age = 25 };
Person person2 = new Person { Name = "John", Age = 25 };

Console.WriteLine(person1 == person2); // False
```

Even though the objects contain identical data, they are different objects.

With records:

```
public record Person(string Name, int Age);

Person person1 = new Person("John", 25);
Person person2 = new Person("John", 25);

Console.WriteLine(person1 == person2); // True
```

Records automatically implement value-based equality. Their properties are compared rather than their references.

This is particularly useful when working with data objects, DTOs (Data Transfer Objects), and API responses.

## **2. Less boilerplate code**

Records can use a feature called *positional parameters* to automatically generate properties and a constructor.

Instead of writing:

```
public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }

    public Person(string name, int age)
    {
        Name = name;
        Age = age;
    }
}
```

You can write:

```
public record Person(string Name, int Age);
```

This automatically provides:

- A constructor accepting `Name` and `Age`.
- Public properties for both parameters.
- Value-based equality.
- A suitable `GetHashCode()` implementation.
- A `ToString()` implementation.

That's quite a lot of functionality from one line!

## **3. Immutability and&#x20;**`init`**&#x20;properties**

Records are commonly used with immutable data.

For example:

```
public record Person(string Name, int Age);
```

The generated properties have `init` setters, meaning they can be assigned during initialization but not modified afterward.

```
Person person = new Person("John", 25);

person.Name = "Mike"; // Error
```

This makes records useful when you want objects to represent data that shouldn't change unexpectedly.

However, records are not necessarily completely immutable. You can explicitly define properties with ordinary setters:

```
public record Person
{
    public string Name { get; set; }
}
```

## **4. Non-destructive modification with&#x20;**`with`

Records support the `with` expression, which allows you to create a copy of an existing record with some modified properties.

```
public record Person(string Name, int Age);

Person person1 = new Person("John", 25);

Person person2 = person1 with { Age = 30 };
```

Now:

```
Console.WriteLine(person1.Age); // 25
Console.WriteLine(person2.Age); // 30
```

`person1` remains unchanged. `person2` is a new object with a modified copy of the original data.

This is particularly useful when working with immutable objects.

## **5. Automatic readable string representation**

Records also automatically generate a `ToString()` implementation.

```
public record Person(string Name, int Age);

Person person = new Person("John", 25);

Console.WriteLine(person);
```

Output:

```
Person { Name = John, Age = 25 }
```

With a regular class, you would generally need to override `ToString()` yourself to achieve this.

## **6. Summary: Classes vs. Records**

| Feature                         | Class                     | Record                                     |
| ------------------------------- | ------------------------- | ------------------------------------------ |
| Reference type by default       | Yes                       | Yes                                        |
| Value-based equality by default | No                        | Yes                                        |
| Automatic constructor           | No (unless parameterless) | Yes, with positional syntax                |
| Automatic properties            | No                        | Yes, with positional syntax                |
| `with` expressions              | No                        | Yes                                        |
| Readable `ToString()`           | No (default is type name) | Yes                                        |
| Immutability by default         | No                        | Positional record properties are init-only |

**When should you use records?**

- **Records:** When representing data, such as API responses, DTOs, configuration objects, or other objects where the actual data matters more than object identity.
- **Classes:** When representing objects with identity, behavior, mutable state, and more complex lifecycles.

One final distinction worth knowing: C# also has `record struct`, which is a value type rather than a reference type. The ordinary `record` keyword creates a reference type, just like `class`.


## Built-in Delegates

![alt text](image-13.png)

## Event Handler arguments

Yes, they are required by the `EventHandler` delegate's signature, even if you don't actually use them in your method.

## **1. The arguments in&#x20;**`.Invoke(this, EventArgs.Empty)`

You declared the event as:

```
public event EventHandler? Elapsed;
```

The built-in `EventHandler` delegate has this signature:

```
public delegate void EventHandler(object? sender, EventArgs e);
```

Therefore, any invocation of this event must supply two arguments:

1. `sender`: An object identifying what raised the event.
2. `e`: An object containing additional information about the event.

In your example:

```
Elapsed?.Invoke(this, EventArgs.Empty);
```

- `this` refers to the current `Timer` object. It tells subscribers which object raised the event.
- `EventArgs.Empty` is a predefined empty `EventArgs` instance. It indicates that the event doesn't carry any additional information.

You could imagine another object raising the same event, in which case `sender` would identify that object instead.

## **2. The arguments in&#x20;**`(sender, e)`

Now consider the subscription:

```
t.Elapsed += (sender, e) => Console.WriteLine("Tick!");
```

This is a lambda expression that defines the method to execute when the event occurs.

The important thing is that **the lambda must match the delegate's signature**.

Since `Elapsed` uses `EventHandler`, the lambda must accept two parameters:

```
(object? sender, EventArgs e) => ...
```

The compiler can infer their types, so you don't need to explicitly declare them.

The names `sender` and `e` are not special C# keywords. You could write:

```
t.Elapsed += (myObject, eventArguments) =>
{
    Console.WriteLine("Tick!");
};
```

Or even:

```
t.Elapsed += (_, _) =>
{
    Console.WriteLine("Tick!");
};
```

The underscore indicates that you don't intend to use those parameters.


## LINQs

Deferred Execution = Lykätty suorittaminen

A method's signature in C# consists of:
- **The method name.**
- **The number, types, and order of its parameters.**

![alt text](image-14.png)

![alt text](image-15.png)