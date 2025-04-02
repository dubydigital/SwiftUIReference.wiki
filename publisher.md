# Combine/ Publisher/ .sink


### Example with PassThrough
```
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
```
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
```
var cancellables = Set<AnyCancellable>()

viewModel.buttonTapSubject
    .sink { value in
        print(value)
    }
    .store(in: &cancellables)

```



--- 
### ScanEvent.swift
```
public enum ScanEvent {
    case started
    case stopped
    case objectDetected(ScanResult)
    case error(String)
}
```

### ScanEventManager
```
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
```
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
```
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
```

// Sample 
@State private var cancellables = Set<AnyCancellable>()

ScanEventManager.shared.eventPublisher
    .sink { event in
        // do something with event
    }
    .store(in: &cancellables)

```

