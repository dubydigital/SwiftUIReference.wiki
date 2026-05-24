# 7.2 App Optimization

App optimization improves user experience by reducing delays, stutters, and waste.

## Sample Topics

### Startup time
How long it takes before the app is usable.

```swift
// Defer noncritical work until after first screen
```

### Rendering
How efficiently UI updates are drawn.

```swift
EquatableView(content: RowView(item: item))
```

### Battery
How much energy the app consumes.

```swift
// Avoid tight polling loops; use system notifications
```

### Network efficiency
How effectively requests and payloads are minimized.

```swift
request.setValue("gzip", forHTTPHeaderField: "Accept-Encoding")
```
