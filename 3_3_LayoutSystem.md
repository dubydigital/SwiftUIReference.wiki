# 3.3 Layout System

The layout system controls how SwiftUI views negotiate size and position.

## Sample Topics

### VStack / HStack / ZStack
Stack containers arrange children vertically, horizontally, or layered.

```swift
HStack { Image(systemName: "star"); Text("Favorite") }
```

### Spacer
Spacer consumes available flexible space.

```swift
HStack { Text("Left"); Spacer(); Text("Right") }
```

### Frames
Frames constrain or propose sizes for a view.

```swift
Text("Card").frame(width: 120, height: 80)
```

### Alignment
Alignment controls how views line up inside containers.

```swift
VStack(alignment: .leading) { Text("Title"); Text("Subtitle") }
```

### GeometryReader
GeometryReader reads container size and coordinate information.

```swift
GeometryReader { proxy in Text("\(proxy.size.width)") }
```

### Preference keys
Preference keys pass layout information up the view tree.

```swift
// Child writes a preference; parent reads it with onPreferenceChange
```

### Custom layouts
Custom layouts define reusable layout behavior.

```swift
struct FlowLayout: Layout { }
```
