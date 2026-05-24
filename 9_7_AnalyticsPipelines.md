# 9.7 Analytics pipelines

Analytics pipelines collect, validate, send, and analyze product events.

## Sample Topics

### Event taxonomy
A consistent naming system for analytics events.

```swift
enum EventName { static let checkoutStarted = "checkout_started" }
```

### Tracking
Recording user actions and app events.

```swift
analytics.track(EventName.checkoutStarted)
```

### Batching
Sending multiple events together for efficiency.

```swift
eventBuffer.append(event)
```

### Privacy
Limiting and protecting user data in analytics.

```swift
analytics.track("login", properties: ["method": "email"]) // avoid raw PII
```
