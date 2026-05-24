# 4.3 State Architecture

State architecture defines how state is stored, mutated, observed, and shared.

## Sample Topics

### Single source of truth
One authoritative location owns a piece of state.

```swift
@State private var selectedID: UUID?
```

### Unidirectional data flow
State flows down, actions flow up, and updates happen predictably.

```swift
Button("Save") { viewModel.send(.saveTapped) }
```

### Reactive systems
Reactive systems update consumers when state or events change.

```swift
@Published var items: [Item] = []
```
