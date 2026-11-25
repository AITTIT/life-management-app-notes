# Events

This line subscribes to the collection’s `CollectionChanged` event:

```csharp
store.Items.CollectionChanged += (sender, e) => UpdateSummary();
```

Breakdown:

- `store.Items.CollectionChanged`: fires when items are added, removed, or replaced.
- `+=`: subscribes an event handler.
- `(sender, e) => UpdateSummary()`: a lambda function that runs when the event occurs.
- `UpdateSummary()`: recalculates the summary whenever the collection changes.

It is roughly equivalent to:

```csharp
store.Items.CollectionChanged += OnItemsChanged;

void OnItemsChanged(object? sender, NotifyCollectionChangedEventArgs e)
{
    UpdateSummary();
}
```

So, for example, adding or deleting a todo item automatically triggers `UpdateSummary()`.


They are the parameters required by the `CollectionChanged` event’s handler signature:

```csharp
(sender, e) => UpdateSummary()
```

- `sender`: the object that raised the event, usually `store.Items`.
- `e`: a `NotifyCollectionChangedEventArgs` object describing the change, such as whether an item was added, removed, or replaced.

They are unused here because `UpdateSummary()` recalculates everything without needing change details. The parameters still need to be accepted because the event expects a handler with that signature.

You could make the unused intent clearer with discards:

```csharp
store.Items.CollectionChanged += (_, _) => UpdateSummary();
```