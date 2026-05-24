# 9.6 Feature flagging

Feature flags let teams control features after the app is built.

## Sample Topics

### Remote config
Server-controlled values that change app behavior.

```swift
let enabled = remoteConfig.bool(forKey: "new_home")
```

### A/B testing
Comparing different feature versions with user groups.

```swift
let variant = experiment.variant(for: "checkout")
```

### Gradual rollout
Releasing features to a small percentage first.

```swift
if rollout.percent("new_feed") > 10 { OldFeedView() }
```

### Kill switches
Quickly disabling risky features.

```swift
guard !flags.disablePayments else { return }
```
