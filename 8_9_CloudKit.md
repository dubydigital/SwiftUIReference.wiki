# 8.9 CloudKit

CloudKit stores and syncs structured app data with iCloud.

## Sample Topics

### Containers
CloudKit containers organize an app's cloud data.

```swift
let container = CKContainer.default()
```

### Records
Records are individual pieces of stored data.

```swift
let record = CKRecord(recordType: "Note")
```

### Private database
User-specific iCloud data.

```swift
let db = CKContainer.default().privateCloudDatabase
```

### Public database
Shared data visible to app users.

```swift
let db = CKContainer.default().publicCloudDatabase
```
