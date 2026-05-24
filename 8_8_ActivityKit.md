# 8.8 ActivityKit

ActivityKit powers Live Activities for real-time status updates.

## Sample Topics

### Live Activities
Lock Screen and Dynamic Island experiences for ongoing tasks.

```swift
// Start a Live Activity for an active delivery
```

### Activity attributes
Static and dynamic data used by an activity.

```swift
struct OrderAttributes: ActivityAttributes { struct ContentState: Codable, Hashable { var status: String } }
```

### Dynamic Island
A system UI surface for live updates on supported iPhones.

```swift
// Define DynamicIsland regions in ActivityConfiguration
```

### Push updates
Remote updates that keep activities current.

```swift
// Use pushTokenUpdates to send remote Live Activity updates
```
