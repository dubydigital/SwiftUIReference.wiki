# 1.8 Swift Type System

The Swift type system shapes how values, protocols, generics, and opaque return types interact.

## Sample Topics

### Existentials
Existentials store a value as a protocol type when the concrete type can vary.

```swift
let service: any APIService = LiveAPIService()
```

### Opaque types (`some`)
`some` hides the concrete return type while preserving compiler knowledge.

```swift
func makeView() -> some View {
    Text("Hello")
}
```

### `any`
`any` explicitly marks an existential protocol value.

```swift
let shape: any Shape = Circle()
```

### Type erasure
Type erasure hides complex concrete generic types behind a simpler wrapper.

```swift
let publisher = Just("Hi").eraseToAnyPublisher()
```

### Result builders
Result builders create DSL-style syntax, such as SwiftUI's `ViewBuilder`.

```swift
@ViewBuilder
func content() -> some View {
    Text("One")
    Text("Two")
}
```
