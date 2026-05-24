# 4.4 Dependency Management

Dependency management controls external packages and internal service relationships.

## Sample Topics

### Swift Package Manager
Apple's package system for sharing and consuming Swift code.

```swift
// Package.swift
let package = Package(name: "AppCore")
```

### Internal packages
Private modules that isolate reusable business or feature code.

```swift
import NetworkingKit
```

### DI containers
Objects that create and provide dependencies to the app.

```swift
container.register(APIClient.self) { LiveAPIClient() }
```
