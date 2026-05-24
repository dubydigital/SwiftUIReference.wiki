# 3 SwiftUI Foundations

SwiftUI foundations explain how state, views, layout, identity, and rendering work in a declarative UI framework.

## Sample Topics

### SwiftUI Mental Model
Views are value descriptions of UI derived from state.

```swift
var body: some View { Text(title) }
```

### State Management
State ownership determines how data changes refresh the UI.

```swift
@State private var count = 0
```

### Layout System
Layout determines how views size and position themselves.

```swift
VStack { Text("A"); Text("B") }
```

### Navigation
Navigation models movement between screens.

```swift
NavigationLink("Details") { Text("Details") }
```

### Lists & Data Rendering
Collections need stable identity and efficient rendering.

```swift
ForEach(items, id: \.id) { Text($0.title) }
```

### Animations
Animations visualize changes between states.

```swift
withAnimation { isOpen.toggle() }
```

### Interoperability
SwiftUI can wrap UIKit views and controllers.

```swift
struct Wrapped: UIViewRepresentable { }
```

### Performance
Performance depends on minimizing unnecessary rendering and memory work.

```swift
LazyVStack { ForEach(items) { Text($0.name) } }
```
