# 3.5 Lists & Data Rendering

Lists and data rendering display dynamic collections efficiently and correctly.

## Sample Topics

### ForEach
ForEach creates views from a collection of identifiable data.

```swift
ForEach(tasks) { task in Text(task.title) }
```

### Lazy stacks
Lazy containers create views only as needed while scrolling.

```swift
ScrollView { LazyVStack { ForEach(items) { Text($0.name) } } }
```

### Diffing
Diffing compares old and new data to update the UI efficiently.

```swift
ForEach(users, id: \.id) { UserRow(user: $0) }
```

### Performance
Large collections need stable identity and lazy rendering.

```swift
List(items) { ItemRow(item: $0) }
```

### Cell identity
Cell identity prevents incorrect reuse, animation glitches, and state loss.

```swift
struct Item: Identifiable { let id: UUID }
```
