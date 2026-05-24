# 6.4 Performance Testing

Performance testing measures whether code is fast and efficient enough.

## Sample Topics

### Memory leaks
Leaks happen when memory is retained after it should be released.

```swift
weak var weakVM = viewModel
XCTAssertNil(weakVM)
```

### Launch time
Launch time measures how quickly the app becomes usable.

```swift
measure(metrics: [XCTApplicationLaunchMetric()]) { app.launch() }
```

### Scroll performance
Scroll performance depends on smooth rendering and efficient cell work.

```swift
app.tables.firstMatch.swipeUp()
```
