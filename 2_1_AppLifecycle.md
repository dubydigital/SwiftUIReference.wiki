# 2.1 App Lifecycle

The app lifecycle describes what happens from launch to termination and how an app responds to system state changes.

## Sample Topics

### Scene lifecycle
Scene lifecycle manages windows/scenes, especially in multi-window iPadOS apps.

```swift
@Environment(\.scenePhase) var scenePhase
```

### App states
Apps move through states like active, inactive, background, and suspended.

```swift
let state = UIApplication.shared.applicationState
```

### Background execution
Background execution lets limited work continue after the app leaves the foreground.

```swift
let taskID = UIApplication.shared.beginBackgroundTask {}
```

### State restoration
State restoration helps return users to their previous app context.

```swift
@SceneStorage("selectedTab") var selectedTab = 0
```
