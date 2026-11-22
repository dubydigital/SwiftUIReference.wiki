# Combine/ Publisher/ .sink


### Example with PassThrough
```swift
import Combine
import Foundation

// ViewModel simulating a button tap event
class ViewModel {
    // Create a PassthroughSubject that emits Strings and never fails
    var buttonTapSubject = PassthroughSubject<String, Never>()
    
    func buttonTapped() {
        // Emit a new value when the button is tapped
        buttonTapSubject.send("Button was tapped!")
    }
}

// Create an instance of the ViewModel
let viewModel = ViewModel()

// Create a subscriber to listen for the button tap events
let cancellable = viewModel.buttonTapSubject
    .sink { value in
        print("Received value: \(value)")
    }

// Simulate button tap
viewModel.buttonTapped()
viewModel.buttonTapped()

// Output:
// Received value: Button was tapped!
// Received value: Button was tapped!

```

💡 Key Points
- PassthroughSubject<Output, Failure> is great for broadcasting values to multiple subscribers.
- You manually call .send() to emit events.
- Use .sink(receiveValue:) or .sink(receiveCompletion:receiveValue:) to observe values.

### Example With Cancellable
```swift
import Combine
import Foundation

class ViewModel {
    var buttonTapSubject = PassthroughSubject<String, Never>()
    
    func buttonTapped() {
        buttonTapSubject.send("Button was tapped!")
    }
}

// Hold onto the cancellable
var cancellable: AnyCancellable?

let viewModel = ViewModel()

// Subscribe and store the cancellable
cancellable = viewModel.buttonTapSubject
    .sink { value in
        print("Received value: \(value)")
    }

// Simulate some taps
viewModel.buttonTapped()
viewModel.buttonTapped()

// Stop receiving values
cancellable?.cancel()

// This won't print anything because the subscription was canceled
viewModel.buttonTapped()

```

> Tip: You can store many Cancellables in a Set<AnyCancellable>:
```swift
var cancellables = Set<AnyCancellable>()

viewModel.buttonTapSubject
    .sink { value in
        print(value)
    }
    .store(in: &cancellables)

```

--- 
### ScanEvent.swift
```swift
public enum ScanEvent {
    case started
    case stopped
    case objectDetected(ScanResult)
    case error(String)
}
```

### ScanEventManager
```swift
import Combine
public class ScanEventManager {
    public static let shared = ScanEventManager()
    public let eventPublisher = PassthroughSubject<ScanEvent, Never>()
    private init() {} // Singleton pattern
    public func send(_ event: ScanEvent) {
        eventPublisher.send(event)
    }
}
```

### How to use it internally: 
```swift
if let box = box, let image = image {
    self.boundingBox = box
    let result = ScanResult(image: image, timestamp: Date())
    self.scannedResults.append(result)
    self.scannedCount += 1

    // Notify listeners
    ScanEventManager.shared.send(.objectDetected(result))
}
```



### Subscribe
```swift
import ObjectScanner
import Combine

struct ContentView: View {
    @State private var scannedObjects: [ScanResult] = []
    @State private var cancellable: AnyCancellable?

    var body: some View {
        ScanView()
            .onAppear {
                cancellable = ScanEventManager.shared.eventPublisher.sink { event in
                    switch event {
                    case .objectDetected(let result):
                        scannedObjects.append(result)
                    case .started:
                        print("Scanning started")
                    case .stopped:
                        print("Scanning stopped")
                    case .error(let message):
                        print("Scan error: \(message)")
                    }
                }
            }
    }
}
```

### Sample
```swift

// Sample 
@State private var cancellables = Set<AnyCancellable>()

ScanEventManager.shared.eventPublisher
    .sink { event in
        // do something with event
    }
    .store(in: &cancellables)

```

======

# Combine / Publisher / `sink` Notes

These notes are about **Combine**, Apple's reactive programming framework, and specifically how to use **Publishers**, **Subscribers**, `PassthroughSubject`, `sink`, and `AnyCancellable` to communicate between different parts of an app.

A common interview question is:

> "How do you communicate events from one object to another without delegates or NotificationCenter?"

One answer is **Combine**.

---

# Main Concepts

## Publisher

A **Publisher** produces values over time.

Examples:

- `PassthroughSubject`
- `CurrentValueSubject`
- `@Published`
- URLSession publishers

Think of it as:

```swift
Publisher ---> emits values
```

---

## Subscriber

A subscriber listens for values produced by a publisher.

The most common subscriber is:

```swift
.sink { value in
    print(value)
}
```

Think of it as:

```swift
Publisher ---> Subscriber
```

---

## sink

`sink` subscribes to a publisher.

Whenever a new value is emitted, the closure executes.

Example:

```swift
publisher
    .sink { value in
        print(value)
    }
```

Output:

```
Publisher sends value
        ↓
sink receives value
        ↓
closure executes
```

---

## PassthroughSubject

A `PassthroughSubject` is a publisher that **does not store values**.

You manually send events using:

```swift
subject.send(value)
```

Example:

```swift
let subject = PassthroughSubject<String, Never>()

subject.send("Hello")
```

It behaves similarly to an event bus.

```swift
send()
   ↓
Publisher
   ↓
Subscribers receive event
```

Great for:

- Button taps
- Network completion
- Scanner events
- Camera events
- Login events

---

## AnyCancellable

When you subscribe using `sink`, Combine returns an `AnyCancellable`.

```swift
let cancellable = publisher
    .sink { value in
        print(value)
    }
```

If you don't keep a reference to it:
```swift
subscription is immediately destroyed
```

which means:

```
No more events are received.
```

---

## Cancel

You can stop listening.

```swift
cancellable.cancel()
```

After cancellation:

```
Publisher
   ↓
No subscribers
```

---

## Store Multiple Subscriptions

Most apps have multiple subscriptions.

Instead of:

```swift
var cancellable1
var cancellable2
var cancellable3
```

store them in a Set.

```swift
private var cancellables = Set<AnyCancellable>()
```

Then:

```swift
publisher
    .sink { value in
        print(value)
    }
    .store(in: &cancellables)
```

Swift automatically keeps the subscriptions alive.

---

# Your ScanEvent Example

This is a classic **event-driven architecture**.

```
Scanner
    │
    ▼
ScanEventManager
    │
PassthroughSubject
    │
Publisher
    │
Subscribers
```

The scanner doesn't know who is listening.

It simply broadcasts:

```swift
ScanEventManager.shared.send(.objectDetected(result))
```

Any screen can subscribe.

```
ContentView

↓

ScanEventManager.shared.eventPublisher

↓

sink

↓

switch event
```

This creates **loose coupling**.

The scanner never references:

- ContentView
- ViewModel
- UIKit
- SwiftUI

It only publishes events.

---

# Why use an enum?

Instead of publishing strings:

```swift
subject.send("Detected")
```

you publish strongly typed events.

```swift
enum ScanEvent {

    case started

    case stopped

    case objectDetected(ScanResult)

    case error(String)

}
```

Advantages:

- Type-safe
- Easy switch statements
- Compiler catches mistakes
- Easier to extend

---

# Flow of Your Example

```
User scans object

↓

Scanner creates ScanResult

↓

ScanEventManager.send(.objectDetected(result))

↓

PassthroughSubject publishes event

↓

sink receives event

↓

ContentView updates UI
```

---

# Why Combine instead of Delegates?

Delegates

```
Scanner

↓

Delegate

↓

One listener
```

Combine

```
Scanner

↓

Publisher

↓

Listener A

↓

Listener B

↓

Listener C
```

Combine allows multiple subscribers without modifying the publisher.

---

# Common Interview Questions

### What is Combine?

Apple's reactive programming framework for handling asynchronous streams of values over time.

---

### What is a Publisher?

An object that emits values over time.

---

### What is a Subscriber?

An object that listens for values emitted by a Publisher.

---

### What does `sink` do?

It subscribes to a Publisher and executes a closure whenever a new value is emitted.

---

### What is `PassthroughSubject`?

A Publisher that broadcasts values to current subscribers and does **not** retain previously sent values.

---

### What is `CurrentValueSubject`?

A Publisher that stores the most recent value and immediately delivers it to new subscribers.

Example:

```swift
let subject = CurrentValueSubject<Int, Never>(0)
```

New subscribers immediately receive:

```
0
```

before any future values.

---

### What is `AnyCancellable`?

An object representing an active Combine subscription. You must retain it, or the subscription is automatically cancelled.

---

### Why store subscriptions in a Set?

To keep multiple subscriptions alive for as long as the owning object exists, avoiding premature cancellation.

```swift
private var cancellables = Set<AnyCancellable>()
```

---

# Summary

```
Publisher
    │
Produces values
    │
    ▼
PassthroughSubject
    │
send(value)
    │
    ▼
sink
    │
Receives values
    │
    ▼
AnyCancellable
    │
Keeps subscription alive
```

Your scanner example is a great real-world use of Combine. It implements an event bus where the scanner publishes strongly typed events (`ScanEvent`), and any part of the app can subscribe with `sink` without creating tight dependencies between components.