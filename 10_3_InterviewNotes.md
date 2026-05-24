# 10.3 Interview Notes

Interview notes help explain concepts clearly under pressure.

## Sample Topics

### ARC questions
Memory management topics like weak references and retain cycles.

```swift
onComplete = { [weak self] in self?.finish() }
```

### Concurrency questions
Async/await, actors, tasks, and main thread safety.

```swift
@MainActor final class ViewModel: ObservableObject {}
```

### Architecture tradeoffs
Why one architecture pattern may fit better than another.

```swift
// MVVM: simple; TCA: more structure for complex state
```
