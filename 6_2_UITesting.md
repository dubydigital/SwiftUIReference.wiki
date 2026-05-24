# 6.2 UI Testing

UI testing validates app flows by interacting with the app like a user.

## Sample Topics

### XCUITest
Apple's framework for launching and controlling the app in tests.

```swift
let app = XCUIApplication(); app.launch()
```

### Accessibility identifiers
Stable identifiers that make UI elements easier to find in tests.

```swift
Button("Save") {}.accessibilityIdentifier("saveButton")
```
