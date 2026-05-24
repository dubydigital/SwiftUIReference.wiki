# 2.2 Threading & Main Thread

Threading and the main thread define where work runs and how to keep UI responsive.

## Sample Topics

### UI thread rules
UI changes should happen on the main thread to avoid glitches and race conditions.

```swift
await MainActor.run { title = "Loaded" }
```

### Background work
Expensive tasks like networking or parsing should run away from the main thread.

```swift
Task.detached {
    let result = heavyWork()
}
```

### Task scheduling
Task scheduling decides when and where asynchronous work executes.

```swift
Task(priority: .background) {
    await sync()
}
```
