# 1 2 Value Vs Reference Semantics

Value vs reference semantics explains the difference between copying data and sharing object identity.

## Tiny Example

```swift
struct User { var name: String }
let user = User(name: "Sam")
```
