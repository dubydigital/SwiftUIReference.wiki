# 5.2 Local Persistence

Local persistence keeps important data available even after app relaunch or network loss.

## Sample Topics

### Core Data
Object graph persistence for complex local data models.

```swift
let request = NSFetchRequest<UserEntity>(entityName: "UserEntity")
```

### SwiftData
Modern Swift-native model persistence.

```swift
@Query var notes: [Note]
```

### Syncing
Keeps local and remote data aligned.

```swift
try await syncEngine.sync()
```

### Offline-first architecture
Designs the local store as the primary source of truth.

```swift
let items = try await localStore.fetchItems()
```
