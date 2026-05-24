# 3.8 Performance

SwiftUI performance focuses on reducing expensive rendering, memory pressure, and unnecessary updates.

## Sample Topics

### Rendering costs
Rendering costs come from complex view trees, images, effects, and frequent updates.

```swift
Text(title) // keep body cheap
```

### Body recalculation
Body recalculation is normal, but expensive work should not live directly in `body`.

```swift
let formattedDate = formatter.string(from: date) // compute outside body when expensive
```

### Instruments
Instruments helps measure real performance instead of guessing.

```swift
// Profile with Time Profiler before optimizing
```

### Memory usage
Memory usage matters for images, lists, caches, and retained objects.

```swift
Image(uiImage: image).resizable()
```

### Lazy loading
Lazy loading delays work until views or data are actually needed.

```swift
LazyHGrid(rows: rows) { ForEach(items) { Text($0.name) } }
```
