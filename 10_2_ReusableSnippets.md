# 10.2 Reusable Snippets

Reusable snippets save small patterns that you use often.

## Sample Topics

### Networking templates
Starter code for requests, clients, and decoding.

```swift
func get<T: Decodable>(_ url: URL) async throws -> T { try JSONDecoder().decode(T.self, from: Data()) }
```

### Async utilities
Small helpers for tasks, cancellation, retries, or timeouts.

```swift
try Task.checkCancellation()
```

### View modifiers
Reusable SwiftUI styling or behavior.

```swift
extension View { func cardStyle() -> some View { padding().background(.thinMaterial) } }
```
