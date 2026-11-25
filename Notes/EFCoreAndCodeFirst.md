# EF Core and Code First

![alt text](image-9.png)

- The C# classes are the truth → EF creates the tables. (Database First: an existing database → EF generates classes.)



## Dependency Inversion and relationship to Dependency Injection

**Dependency Inversion** is a design principle saying:

1. High-level code should not depend directly on low-level implementation details.
2. Both should depend on abstractions, such as interfaces.

For example, instead of:

```csharp
TodoService service = new TodoService(new SqliteTodoRepository());
```

`TodoService` can depend on an interface:

```csharp
public TodoService(ITodoRepository repository)
{
    _repository = repository;
}
```

The service depends on `ITodoRepository`, not specifically on SQLite.

**Dependency injection** is the technique used to provide that dependency from outside the class:

```csharp
builder.Services.AddSingleton<ITodoRepository, SqliteTodoRepository>();
```

The dependency-injection system later creates `TodoService` and supplies a `SqliteTodoRepository` where `ITodoRepository` is required.

So:

- **Dependency inversion** = the architectural principle.
- **Dependency injection** = a practical way to implement that principle.

In your code, `AppDbContext` receives its configuration through its constructor:

```csharp
public AppDbContext(DbContextOptions<AppDbContext> options)
    : base(options)
```

The context does not create its own options. The application configures and supplies them, which is dependency injection.




## DbContext and closing the connection/discarding context

Yes—this is normal and generally recommended, not specific to SQLite.

The usual pattern is:

1. Create a `DbContext` for one unit of work.
2. Query or modify data.
3. Save changes if needed.
4. Dispose the context.

In a backend application, disposing the `DbContext` usually does **not** mean physically creating and closing a database connection every time. With databases such as SQL Server or PostgreSQL, connections are typically **pooled**:

- The context obtains a connection from the pool.
- It uses it for the operation.
- Disposal returns the connection to the pool.
- Another request can reuse it.

So the backend generally maintains a **pool of reusable connections**, rather than one permanent connection.

Keeping a `DbContext` alive indefinitely is usually discouraged because it can:

- Accumulate tracked entities and consume memory.
- Use stale entity state.
- Cause concurrency/thread-safety problems.
- Hold transactions or database resources longer than necessary.

For this application, `IDbContextFactory<AppDbContext>` creates a short-lived context for each repository operation in `EfTodoRepository.cs`. That is appropriate for a local SQLite database as well. With SQLite, there is no remote connection pool in the same sense, but disposing promptly still releases locks and resources.

