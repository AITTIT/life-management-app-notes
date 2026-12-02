# **C# LINQ Cheat Sheet**

LINQ (Language Integrated Query) provides methods for querying, filtering, sorting, grouping and transforming collections.

Most LINQ methods use lambda expressions to define what to do with each element.

Assume we have a list of tasks:

```
List<Task> tasks = [];
```

And a `Task` class with properties `Name`, `Category`, `Done` and `Priority`.

## **1. Filtering and searching**

| Method               | What it does                                                   | Example                                         |
| -------------------- | -------------------------------------------------------------- | ----------------------------------------------- |
| `.Where()`           | Filters elements based on a condition                          | `tasks.Where(t => !t.Done)`                     |
| `.First()`           | Returns the first matching element; throws if none             | `tasks.First(t => t.Done)`                      |
| `.FirstOrDefault()`  | Returns the first match, or default if none                    | `tasks.FirstOrDefault(t => t.Done)`             |
| `.Single()`          | Returns the only matching element; throws if zero or multiple  | `tasks.Single(t => t.Name == "Study")`          |
| `.SingleOrDefault()` | Returns the only match, or default if none; throws if multiple | `tasks.SingleOrDefault(t => t.Name == "Study")` |
| `.Any()`             | Checks whether at least one element exists or matches          | `tasks.Any(t => t.Done)`                        |
| `.All()`             | Checks whether every element matches                           | `tasks.All(t => t.Priority > 0)`                |
| `.Contains()`        | Checks whether a collection contains a specific value          | `numbers.Contains(5)`                           |

**Important distinctions:**

- `First()` – at least one match is expected.
- `FirstOrDefault()` – a match is optional.
- `Single()` – exactly one match is expected.
- `Any()` – returns `bool`.
- `All()` – returns `true` even for an empty collection.

## **2. Sorting**

| Method                 | What it does                     | Example                                                            |
| ---------------------- | -------------------------------- | ------------------------------------------------------------------ |
| `.OrderBy()`           | Sorts ascending                  | `tasks.OrderBy(t => t.Priority)`                                   |
| `.OrderByDescending()` | Sorts descending                 | `tasks.OrderByDescending(t => t.Priority)`                         |
| `.ThenBy()`            | Adds a secondary ascending sort  | `tasks.OrderBy(t => t.Category).ThenBy(t => t.Priority)`           |
| `.ThenByDescending()`  | Adds a secondary descending sort | `tasks.OrderBy(t => t.Category).ThenByDescending(t => t.Priority)` |
| `.Reverse()`           | Reverses the element order       | `tasks.Reverse()`                                                  |

Example with multiple sorting criteria:

```
var sorted = tasks
    .OrderBy(t => t.Category)
    .ThenByDescending(t => t.Priority);
```

First sorts by category, then by priority within each category.

## **3. Counting and mathematical operations**

| Method              | What it does                             | Example                          |
| ------------------- | ---------------------------------------- | -------------------------------- |
| `.Count()`          | Counts elements                          | `tasks.Count()`                  |
| `.Count(condition)` | Counts matching elements                 | `tasks.Count(t => !t.Done)`      |
| `.Sum()`            | Calculates the sum                       | `tasks.Sum(t => t.Priority)`     |
| `.Average()`        | Calculates the average                   | `tasks.Average(t => t.Priority)` |
| `.Min()`            | Finds the minimum value                  | `tasks.Min(t => t.Priority)`     |
| `.Max()`            | Finds the maximum value                  | `tasks.Max(t => t.Priority)`     |
| `.MinBy()`          | Returns the element with the minimum key | `tasks.MinBy(t => t.Priority)`   |
| `.MaxBy()`          | Returns the element with the maximum key | `tasks.MaxBy(t => t.Priority)`   |

## **4. Transforming collections**

| Method            | What it does                                    | Example                              |
| ----------------- | ----------------------------------------------- | ------------------------------------ |
| `.Select()`       | Transforms each element into another form       | `tasks.Select(t => t.Name)`          |
| `.SelectMany()`   | Flattens nested collections into one collection | `groups.SelectMany(g => g.Tasks)`    |
| `.Cast<T>()`      | Casts elements to a specified type              | `objects.Cast<string>()`             |
| `.OfType<T>()`    | Selects elements of a specified type            | `objects.OfType<string>()`           |
| `.ToList()`       | Creates a `List<T>` from the results            | `tasks.Where(t => !t.Done).ToList()` |
| `.ToArray()`      | Creates an array from the results               | `tasks.ToArray()`                    |
| `.ToDictionary()` | Creates a dictionary from the results           | `tasks.ToDictionary(t => t.Name)`    |

**Particularly important:&#x20;**`.Select()`**&#x20;vs&#x20;**`.SelectMany()`

```
// Select: produces a collection of collections
var result1 = groups.Select(g => g.Tasks);

// SelectMany: combines all nested collections into one
var result2 = groups.SelectMany(g => g.Tasks);
```

## **5. Grouping and combining**

| Method          | What it does                                                | Example                                    |
| --------------- | ----------------------------------------------------------- | ------------------------------------------ |
| `.GroupBy()`    | Groups elements according to a key                          | `tasks.GroupBy(t => t.Category)`           |
| `.Distinct()`   | Removes duplicate values                                    | `tasks.Select(t => t.Category).Distinct()` |
| `.DistinctBy()` | Removes duplicates based on a property                      | `tasks.DistinctBy(t => t.Name)`            |
| `.Concat()`     | Combines two collections                                    | `list1.Concat(list2)`                      |
| `.Union()`      | Combines collections and removes duplicates                 | `list1.Union(list2)`                       |
| `.Intersect()`  | Returns elements common to both collections                 | `list1.Intersect(list2)`                   |
| `.Except()`     | Returns elements in the first collection but not the second | `list1.Except(list2)`                      |
| `.Join()`       | Combines two collections based on matching keys             | `tasks.Join(categories, ...)`              |

## **6. Other useful methods**

| Method              | What it does                                      | Example                          |
| ------------------- | ------------------------------------------------- | -------------------------------- |
| `.Take(n)`          | Takes the first `n` elements                      | `tasks.Take(5)`                  |
| `.Skip(n)`          | Skips the first `n` elements                      | `tasks.Skip(5)`                  |
| `.TakeWhile()`      | Takes elements while a condition remains true     | `numbers.TakeWhile(n => n < 10)` |
| `.SkipWhile()`      | Skips elements while a condition remains true     | `numbers.SkipWhile(n => n < 10)` |
| `.DefaultIfEmpty()` | Supplies a default element if collection is empty | `numbers.DefaultIfEmpty(0)`      |
| `.ElementAt(n)`     | Returns the element at an index                   | `tasks.ElementAt(2)`             |
| `.Append()`         | Adds an element to the end of a sequence          | `numbers.Append(10)`             |
| `.Prepend()`        | Adds an element to the beginning                  | `numbers.Prepend(0)`             |

## **7. Understanding LINQ method chaining**

LINQ methods can be chained together. Each operation works with the result of the preceding operation.

For example:

```
var result = tasks
    .Where(t => !t.Done)
    .OrderByDescending(t => t.Priority)
    .Take(5)
    .Select(t => t.Name)
    .ToList();
```

This does the following:

1. `.Where()` – filters out completed tasks.
2. `.OrderByDescending()` – sorts remaining tasks by priority, highest first.
3. `.Take(5)` – takes the five highest-priority tasks.
4. `.Select()` – extracts their names.
5. `.ToList()` – creates a new list containing those names.

## **8. Deferred execution vs immediate execution**

An important LINQ concept, particularly useful when working with collections.

| Deferred execution | Immediate execution |
| ------------------ | ------------------- |
| `.Where()`         | `.ToList()`         |
| `.Select()`        | `.ToArray()`        |
| `.OrderBy()`       | `.Count()`          |
| `.GroupBy()`       | `.Sum()`            |
| `.Take()`          | `.Average()`        |
| `.Skip()`          | `.First()`          |

- **Deferred:** The query is defined, but the operations are generally performed when the results are enumerated.
- **Immediate:** The operation executes the query and produces a result immediately.

For example:

```
var query = tasks.Where(t => !t.Done);

// Query is executed here:
List<Task> result = query.ToList();
```

## **9. The methods I'd prioritize for an exam**

High priority

If you want to memorize the most useful LINQ methods first, I'd focus on these:

| Method                | Remember it as              |
| --------------------- | --------------------------- |
| `Where()`             | Filter                      |
| `Select()`            | Transform                   |
| `GroupBy()`           | Group                       |
| `OrderBy()`           | Sort ascending              |
| `OrderByDescending()` | Sort descending             |
| `ThenBy()`            | Secondary sort              |
| `Any()`               | Does at least one exist?    |
| `All()`               | Do all match?               |
| `FirstOrDefault()`    | Get first match, or default |
| `Count()`             | Count                       |
| `Sum()`               | Add                         |
| `Average()`           | Calculate average           |
| `Max()` / `Min()`     | Find highest / lowest       |
| `ToList()`            | Materialize into a list     |

**My recommendation:** Pay particular attention to the difference between `.Where()`, `.Select()` and `.GroupBy()`. They are three fundamentally different operations: filtering elements, transforming elements, and organizing elements into groups.

Also remember that LINQ generally doesn't modify the original collection. Most LINQ methods produce a new sequence or a calculated result.