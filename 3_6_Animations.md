# 3.6 Animations

Animations make state changes feel smooth and understandable.

## Sample Topics

### Implicit animations
Implicit animations attach animation behavior to state changes.

```swift
Text("Hi").opacity(isVisible ? 1 : 0).animation(.easeInOut, value: isVisible)
```

### Explicit animations
Explicit animations wrap a specific state mutation.

```swift
withAnimation(.spring()) { isExpanded.toggle() }
```

### Transitions
Transitions define how views enter and leave the hierarchy.

```swift
if show { Text("Hello").transition(.slide) }
```

### Matched geometry
Matched geometry links visual movement between related views.

```swift
@Namespace var namespace
Text("Card").matchedGeometryEffect(id: "card", in: namespace)
```
