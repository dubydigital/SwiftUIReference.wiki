# Combine/ Publisher/ .sink

```
// Subscribe:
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

## Sample
```

// Sample 
@State private var cancellables = Set<AnyCancellable>()

ScanEventManager.shared.eventPublisher
    .sink { event in
        // do something with event
    }
    .store(in: &cancellables)

```

