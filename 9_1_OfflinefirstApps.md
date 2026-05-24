# 9.1 Offline-first apps

Offline-first apps prioritize local data and sync later when the network is available.

## Sample Topics

### Local source of truth
The app reads from local storage first.

```swift
let notes = try await localDatabase.notes()
```

### Sync queues
Pending changes are queued until they can be uploaded.

```swift
pendingChanges.append(.updateNote(note))
```

### Conflict handling
Conflicts are resolved when local and remote changes disagree.

```swift
let winner = resolve(local: localNote, remote: remoteNote)
```
