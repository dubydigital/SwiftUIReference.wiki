# 6.1 Unit Testing

Unit testing verifies isolated logic without needing the full app to run.

## Sample Topics

### XCTest
Apple's standard testing framework.

```swift
func testExample() { XCTAssertTrue(true) }
```

### Mocking
Replaces real dependencies with predictable test versions.

```swift
let api = MockAPIClient(result: .success(user))
```

### Dependency injection
Makes it possible to inject mocks into the code being tested.

```swift
let vm = ViewModel(api: MockAPIClient())
```
