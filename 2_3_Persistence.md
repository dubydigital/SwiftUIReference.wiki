# 2.3 Persistence

Persistence stores app data so it survives app relaunches and offline usage.

## Sample Topics

### UserDefaults
Best for small preferences and simple flags, not large structured data.

```swift
UserDefaults.standard.bool(forKey: "isLoggedIn")
```

### FileManager
Useful for saving files, images, JSON, logs, or custom local documents.

```swift
let url = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0]
```

### Keychain
Used for sensitive values such as tokens and credentials.

```swift
// Save tokens in Keychain, not UserDefaults
```

### Core Data
A mature object graph and persistence framework for complex local data.

```swift
let context = persistentContainer.viewContext
```

### SwiftData
A newer Swift-native persistence framework built for modern app models.

```swift
@Model
final class Note { var text = "" }
```

### SQLite basics
SQLite is the underlying relational database approach used by many storage systems.

```swift
let query = "SELECT * FROM notes"
```
