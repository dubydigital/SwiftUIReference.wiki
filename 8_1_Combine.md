# 8.1 Combine

Combine models asynchronous streams of values over time.

## Sample Topics

### Publishers
Publishers emit values or completion events.

```swift
let publisher = Just("Hello")
```

### Subscribers
Subscribers receive values from publishers.

```swift
publisher.sink { print($0) }
```

### Operators
Operators transform, filter, merge, or debounce streams.

```swift
publisher.map { $0.uppercased() }
```

### Cancellable
A cancellable controls the lifetime of a subscription.

```swift
var cancellables = Set<AnyCancellable>()
```
