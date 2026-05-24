# 6.3 Snapshot Testing

Snapshot testing compares rendered UI to a known reference output.

## Sample Topics

### Visual regression testing
Catches accidental UI changes caused by code updates.

```swift
// assertSnapshot(matching: ProfileView(), as: .image)
```
