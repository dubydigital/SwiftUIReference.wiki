# 9.2 Sync engines

Sync engines coordinate data movement between device and server.

## Sample Topics

### Pull sync
Downloads remote changes to local storage.

```swift
let remoteChanges = try await api.fetchChanges()
```

### Push sync
Uploads local changes to the server.

```swift
try await api.upload(change)
```

### Conflict resolution
Decides what happens when both sides changed.

```swift
return local.updatedAt > remote.updatedAt ? local : remote
```

### Retry policy
Retries temporary sync failures safely.

```swift
try await retry(times: 3) { try await sync() }
```
