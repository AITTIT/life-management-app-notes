# ObservableCollection

The main advantage of `ObservableCollection<T>` is that it notifies the UI when the collection changes.

```csharp
public ObservableCollection<TaskItem> Tasks { get; } = new();

Tasks.Add(item);    // raises a collection-changed event
Tasks.Remove(item); // raises another event
```

A bound UI can subscribe to those events and automatically add or remove rows. A normal `List<TaskItem>` does not notify the UI, so you would need to refresh or reassign the list manually.

Important distinction:

- `ObservableCollection` notifies when items are added, removed, or moved.
- It does **not** notify when a property inside an item changes.
- `TaskItem` should implement `INotifyPropertyChanged` if its properties can change while displayed.

Your `AddTaskForm.cs` uses `INotifyPropertyChanged` for this second kind of notification: it tells the UI when properties such as `Title`, `Notes`, or `Result` change.

**UI only knows what it is told – by PropertyChanged or CollectionChanged.**