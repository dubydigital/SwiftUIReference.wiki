# 5 Data Layer

The data layer handles remote APIs, local storage, caching, and sync concerns.

## Sample Topics

### API Layer
Encapsulates request construction, decoding, and server errors.

```swift
let user = try await api.fetchUser()
```

### Local Persistence
Stores data locally for offline access and fast loading.

```swift
try context.save()
```

### Caching
Keeps temporary copies of data to improve speed and reduce repeated work.

```swift
cache.setObject(image, forKey: key)
```
