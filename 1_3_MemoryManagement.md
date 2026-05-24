# 1.3 Memory Management

Memory management explains how Swift keeps objects alive only as long as needed.

## Sample Topics

### ARC
Automatic Reference Counting tracks strong references to class instances and deallocates them when no longer used.

```swift
class ViewModel {
    deinit { print("released") }
}
```

### Strong / weak / unowned
`strong` keeps an object alive, `weak` does not, and `unowned` assumes the object outlives the reference.

```swift
weak var delegate: SomeDelegate?
```

### Retain cycles
A retain cycle happens when objects strongly hold each other, preventing ARC from freeing memory.

```swift
onTap = { [weak self] in
    self?.submit()
}
```

### Closure capture lists
Capture lists like `[weak self]` control how closures hold references.

```swift
Task { [weak self] in
    await self?.load()
}
```
