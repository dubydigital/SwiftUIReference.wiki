# 1.4 Protocol-Oriented Programming

Protocol-oriented programming uses protocols to describe capabilities and compose behavior without inheritance-heavy designs.

## Sample Topics

### Protocols
Protocols define requirements that conforming types must implement.

```swift
protocol Drivable {
    func drive()
}
```

### Extensions
Extensions add behavior to existing types, including default protocol behavior.

```swift
extension String {
    var trimmed: String { trimmingCharacters(in: .whitespaces) }
}
```

### Associated types
Associated types let protocols describe placeholder types chosen by conforming types.

```swift
protocol Repository {
    associatedtype Item
    func load() -> [Item]
}
```

### Protocol composition
Composition combines multiple protocol requirements into one expected capability.

```swift
func configure(_ item: Nameable & Identifiable) { }
```

### Default implementations
Default implementations let conforming types get shared behavior for free.

```swift
extension Drivable {
    func drive() { print("Driving") }
}
```
