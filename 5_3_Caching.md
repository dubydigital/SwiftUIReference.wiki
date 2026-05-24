# 5.3 Caching

Caching improves performance by reusing previously loaded data.

## Sample Topics

### Memory caching
Fast temporary cache that disappears when memory is reclaimed or app exits.

```swift
let cache = NSCache<NSString, UIImage>()
```

### Disk caching
Persistent cache stored on device storage.

```swift
try data.write(to: fileURL)
```

### Image caching
Avoids repeatedly downloading or decoding images.

```swift
imageCache.setObject(image, forKey: url.absoluteString as NSString)
```
