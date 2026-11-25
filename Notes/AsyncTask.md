# Task

A C# `Task` represents an **asynchronous operation**, not necessarily a payload.

Your promise analogy is good:

- `Task<T>` is a promise that will eventually produce a value of type `T`.
- `Task` is a promise that will eventually complete, but produces no value.

Examples:

```csharp
Task<List<TodoItem>> tasks = repository.GetAllAsync();
```

This represents an operation that will eventually produce a list.

```csharp
Task save = repository.AddAsync(item);
```

This represents an operation that will eventually finish saving, with no result.

`Task.Delay` uses the same abstraction:

```csharp
await Task.Delay(1000);
```

It creates a task that completes after one second. It does not represent a payload; its completion is the only thing that matters.

A task can be:

- running
- waiting
- completed successfully
- faulted with an exception
- canceled

So `Task` is best understood as a **trackable representation of work that may finish later**. `Task<T>` is that same representation plus a future result. `Task.Delay` is simply an asynchronous operation whose completion is scheduled for a future time.


![alt text](image-10.png)