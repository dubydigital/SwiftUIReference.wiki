# 2 Core iOS Foundations

Core iOS foundations are platform-level concepts used across SwiftUI and UIKit apps.

## Sample Topics

### App Lifecycle
How apps launch, enter foreground/background, and respond to scene changes.

```swift
@Environment(\.scenePhase) var scenePhase
```

### Threading & Main Thread
How work is scheduled and why UI updates must happen on the main thread.

```swift
Task { @MainActor in
    title = "Updated"
}
```

### Persistence
Ways to store data locally using UserDefaults, files, Keychain, Core Data, SwiftData, or SQLite.

```swift
UserDefaults.standard.set(true, forKey: "hasSeenOnboarding")
```

### Networking
How apps communicate with servers using URLSession, JSON, Codable, and authentication.

```swift
let (data, _) = try await URLSession.shared.data(from: url)
```

### Dependency Injection
How services are passed into objects to improve testability and decoupling.

```swift
struct VM { let api: APIClient }
```

### Notifications & Communication
Patterns for sending events between parts of an app without tight coupling.

```swift
NotificationCenter.default.post(name: .init("didSave"), object: nil)
```

### Security
How to protect user data, credentials, network traffic, and sensitive device access.

```swift
import LocalAuthentication
let context = LAContext()
```
