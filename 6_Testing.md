# 6 Testing

Testing gives confidence that app behavior stays correct as code changes.

## Sample Topics

### Unit Testing
Tests small pieces of logic in isolation.

```swift
XCTAssertEqual(calculator.add(1, 1), 2)
```

### UI Testing
Automates user flows through the app interface.

```swift
XCUIApplication().buttons["Login"].tap()
```

### Snapshot Testing
Detects unintended visual changes.

```swift
// assertSnapshot(matching: view, as: .image)
```

### Performance Testing
Measures speed, memory, launch time, and scrolling behavior.

```swift
measure { _ = expensiveWork() }
```
