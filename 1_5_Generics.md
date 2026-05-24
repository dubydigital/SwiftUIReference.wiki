# 1.5 Generics

Generics let you write flexible code that keeps strong compile-time type safety.

## Sample Topics

### Generic functions
Functions can use placeholder types like `T` to work with many input types.

```swift
func first<T>(_ items: [T]) -> T? {
    items.first
}
```

### Generic types
Structs, classes, and enums can store or operate on generic placeholder types.

```swift
struct Box<Value> {
    let value: Value
}
```

### Constraints
Constraints restrict generic types to types that meet certain requirements.

```swift
func printID<T: Identifiable>(_ value: T) {
    print(value.id)
}
```

### `where` clauses
`where` clauses express more specific rules for generic relationships.

```swift
func compare<T>(_ a: T, _ b: T) where T: Equatable {
    print(a == b)
}
```
