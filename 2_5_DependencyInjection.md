# 2.5 Dependency Injection

Dependency injection makes code easier to test and change by passing dependencies from the outside.

## Sample Topics

### Constructor injection
Dependencies are provided through initializers, making requirements explicit.

```swift
init(api: APIClient) { self.api = api }
```

### Environment injection
Dependencies are provided through SwiftUI environment or shared context.

```swift
@Environment(\.dismiss) private var dismiss
```

### Service containers
Containers centralize dependency creation and lookup.

```swift
let api = container.resolve(APIClient.self)
```
