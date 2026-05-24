# 3.1 SwiftUI Mental Model

The SwiftUI mental model is that UI is a function of state.

## Sample Topics

### Declarative UI
You describe what the UI should look like, not every step to mutate it.

```swift
Text(isLoggedIn ? "Welcome" : "Sign In")
```

### State drives rendering
When state changes, SwiftUI recalculates affected view bodies.

```swift
@State private var count = 0
```

### Diffing
SwiftUI compares view descriptions to update only what is needed.

```swift
ForEach(users, id: \.id) { UserRow(user: $0) }
```

### Identity
Identity helps SwiftUI know whether a view is the same view over time.

```swift
Text(user.name).id(user.id)
```

### View lifecycle
SwiftUI view structs are recreated often, while state is stored separately by identity.

```swift
.onAppear { load() }
```
