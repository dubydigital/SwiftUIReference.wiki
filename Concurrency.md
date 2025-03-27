# withCheckedContinuation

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

⚙️ How it works:
withCheckedContinuation gives you a Continuation object.
You call .resume(returning:) or .resume(throwing:) on that object when your legacy async work finishes.
The Swift runtime checks that the continuation is resumed exactly once.
🔐 That’s why it’s called “checked” — Swift will crash in debug builds if you forget to resume it (helps catch bugs early).

🧠 Why use it?
Suppose you have this legacy code:

swift
Copy
Edit
func loadData(completion: @escaping (String?, Error?) -> Void)
You can modernize it like:

swift
Copy
Edit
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