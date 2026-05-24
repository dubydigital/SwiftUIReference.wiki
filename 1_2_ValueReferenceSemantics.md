# 1.2 Value vs Reference Semantics

Value and reference semantics explain how data behaves when assigned, passed around, copied, or mutated.

## Sample Topics

### Structs
Structs are value types, meaning each copy usually owns its own independent data.

```swift
struct Profile { var name: String }
```

### Classes
Classes are reference types, meaning multiple variables can point to the same instance.

```swift
class Session { var token = "" }
```

### Copy behavior
Value types copy the value, while reference types copy the reference to the same object.

```swift
var a = Profile(name: "A")
var b = a
b.name = "B"
```

### Mutability
Mutability controls whether a value can change; structs often make mutation explicit and safer.

```swift
var profile = Profile(name: "Mark")
profile.name = "Alex"
```

### Identity vs equality
Equality asks whether values are the same; identity asks whether references point to the same object.

```swift
let sameObject = sessionA === sessionB
```
