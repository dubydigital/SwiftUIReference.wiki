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
---
# withCheckedContinuation

⚙️ How it works:
withCheckedContinuation gives you a Continuation object.
You call .resume(returning:) or .resume(throwing:) on that object when your legacy async work finishes.
The Swift runtime checks that the continuation is resumed exactly once.
🔐 That’s why it’s called “checked” — Swift will crash in debug builds if you forget to resume it (helps catch bugs early).

🧠 Why use it?
Suppose you have this legacy code:
```
func fetchData() async throws -> String {
    return try await withCheckedContinuation { continuation in
        legacyFetchData { result, error in
            if let result = result {
                continuation.resume(returning: result)
            } else if let error = error {
                continuation.resume(throwing: error)
            }
        }
    }
}
 
func loadData(completion: @escaping (String?, Error?) -> Void)

//You can modernize it like:

func loadData() async throws -> String {
    try await withCheckedContinuation { continuation in
        legacyLoadData { result, error in
            if let result = result {
                continuation.resume(returning: result)
            } else {
                continuation.resume(throwing: error ?? MyError.unknown)
            }
        }
    }
}
```

🆚 withUnsafeContinuation
There’s also withUnsafeContinuation, which doesn’t check for double/missing resumes—you use it if you need performance and are certain your logic is airtight.

Want a live example using something like AVCapturePhotoCaptureDelegate, URLSession, or UIKit animation?