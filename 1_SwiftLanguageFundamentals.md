# 1 Swift Language Fundamentals

Swift language fundamentals are the long-term foundation for understanding every iOS framework, architecture pattern, and debugging problem.

## Sample Topics

### Syntax & Basics
Core grammar of Swift: variables, constants, functions, control flow, optionals, closures, and error handling.

```swift
let name = "Swift"
print("Hello, \(name)")
```

### Value vs Reference Semantics
How Swift decides whether data is copied as a value or shared through object identity.

```swift
struct User { var name: String }
let user = User(name: "Mark")
```

### Memory Management
How ARC keeps class instances alive and why retain cycles can leak memory.

```swift
class Owner {
    weak var delegate: AnyObject?
}
```

### Protocol-Oriented Programming
A Swift style that models behavior with protocols and shared default implementations.

```swift
protocol Nameable { var name: String { get } }
```

### Generics
A way to write reusable, type-safe code that works with many concrete types.

```swift
func echo<T>(_ value: T) -> T { value }
```

### Functional Concepts
Collection transformations like map, compactMap, flatMap, and reduce.

```swift
let doubled = [1, 2, 3].map { $0 * 2 }
```

### Concurrency
Modern async programming with async/await, tasks, actors, cancellation, and MainActor.

```swift
Task {
    await loadData()
}
```

### Swift Type System
Concepts like some, any, existentials, type erasure, and result builders.

```swift
func title() -> some View {
    Text("Hello")
}
```
