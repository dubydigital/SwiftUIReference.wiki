# 1.7 Concurrency

Concurrency covers how Swift performs asynchronous work safely without blocking the main thread.

## Sample Topics

### `async/await`
A structured way to write asynchronous code that reads like synchronous code.

```swift
let user = try await api.fetchUser()
```

### Tasks
Tasks create units of asynchronous work that can run concurrently.

```swift
Task {
    await refresh()
}
```

### Actors
Actors protect mutable shared state from data races.

```swift
actor Counter {
    var value = 0
    func increment() { value += 1 }
}
```

### `MainActor`
MainActor ensures UI-related code runs on the main thread.

```swift
@MainActor
func updateTitle() {
    title = "Done"
}
```

### Structured concurrency
Structured concurrency ties child tasks to parent tasks for safer lifetimes.

```swift
async let user = api.fetchUser()
async let posts = api.fetchPosts()
```

### Cancellation
Cancellation lets async work stop when results are no longer needed.

```swift
try Task.checkCancellation()
```
