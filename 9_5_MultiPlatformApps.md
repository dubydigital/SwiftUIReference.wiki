# 9.5 Multi-platform apps

Multi-platform apps share logic while adapting UI and behavior per Apple platform.

## Sample Topics

### Shared business logic
Code that can run across iOS, macOS, watchOS, tvOS, or visionOS.

```swift
struct PriceFormatter { func format(_ value: Decimal) -> String { "\(value)" } }
```

### Platform-specific UI
UI that changes to match each device type.

```swift
#if os(watchOS)
WatchHomeView()
#else
iOSHomeView()
#endif
```

### Conditional compilation
Compiler checks like `#if os(iOS)` for platform differences.

```swift
#if os(iOS)
import UIKit
#endif
```
