# 10.1 Debugging Journal

A debugging journal turns past bugs into reusable knowledge.

## Sample Topics

### Weird SwiftUI bugs
Unexpected behavior related to state, identity, layout, or rendering.

```swift
// Bug: @State resets when view identity changes
```

### Rendering issues
Problems where UI updates incorrectly or too often.

```swift
// Check body recalculation and unstable IDs
```

### Concurrency race conditions
Bugs caused by async work accessing shared state unsafely.

```swift
actor Store { var items: [Item] = [] }
```
