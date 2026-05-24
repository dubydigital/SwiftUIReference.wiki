# 2.6 Notifications & Communication

Communication patterns let objects and features exchange events without becoming overly coupled.

## Sample Topics

### Delegates
Delegates let one object call back to another through a protocol.

```swift
protocol LoginDelegate: AnyObject { func didLogin() }
```

### Combine
Combine models asynchronous streams of values.

```swift
let cancellable = publisher.sink { print($0) }
```

### AsyncSequence
AsyncSequence lets async streams be consumed with `for await`.

```swift
for await value in stream {
    print(value)
}
```

### NotificationCenter
NotificationCenter broadcasts named events across an app.

```swift
NotificationCenter.default.addObserver(forName: .init("didSave"), object: nil, queue: .main) { _ in }
```

### Closures
Closures are lightweight callbacks passed as values.

```swift
var onTap: (() -> Void)?
```
