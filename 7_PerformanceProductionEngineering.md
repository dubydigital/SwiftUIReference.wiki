# 7 Performance & Production Engineering

Performance and production engineering focus on making apps fast, stable, observable, and shippable.

## Sample Topics

### Instruments
Profiling tools for measuring runtime behavior.

```swift
// Use Time Profiler to find slow functions
```

### App Optimization
Reducing startup time, rendering cost, battery use, and network waste.

```swift
LazyVStack { ForEach(items) { Row(item: $0) } }
```

### Crash Debugging
Finding and fixing causes of app crashes.

```swift
assertionFailure("Unexpected state")
```

### Release Engineering
Automating builds, signing, distribution, and deployment.

```swift
// CI runs tests before release
```
