# 1.1 Syntax & Basics

Syntax and basics cover the everyday rules and building blocks used to write readable Swift code.

## Sample Topics

### Variables (`var`, `let`)
`let` creates constants and `var` creates mutable values. Prefer `let` until a value actually needs to change.

```swift
let maxCount = 10
var currentCount = 0
```

### Types
Types describe what kind of value something is, such as `String`, `Int`, `Bool`, or a custom model.

```swift
let title: String = "Home"
let count: Int = 3
```

### Type inference
Swift can often infer a type from the assigned value, reducing unnecessary type annotations.

```swift
let username = "mark" // inferred as String
```

### Operators
Operators perform assignment, arithmetic, comparison, logical checks, and nil coalescing.

```swift
let total = 10 + 5
let isPassing = total >= 15
```

### Control flow
Control flow includes `if`, `switch`, `for`, `while`, and early exits like `guard`.

```swift
for number in 1...3 {
    print(number)
}
```

### Functions
Functions group reusable behavior and can accept parameters, return values, and throw errors.

```swift
func greet(_ name: String) -> String {
    "Hello, \(name)"
}
```

### Closures
Closures are inline blocks of behavior often passed into APIs like `map`, `Button`, or async callbacks.

```swift
let squared = [1, 2, 3].map { $0 * $0 }
```

### Optionals
Optionals represent values that may or may not exist and must be safely unwrapped.

```swift
let name: String? = "Mark"
if let name { print(name) }
```

### Error handling
Swift uses `throw`, `try`, `catch`, and `Result` to model operations that can fail.

```swift
do {
    try save()
} catch {
    print(error)
}
```
