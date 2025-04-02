# Combine/ Publisher/ .sink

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

