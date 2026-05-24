# 3.4 Navigation

Navigation controls how users move between screens and how routes are modeled.

## Sample Topics

### NavigationStack
Modern stack-based navigation for pushing and popping screens.

```swift
NavigationStack { Text("Home") }
```

### Routing
Routing maps app destinations to concrete screens.

```swift
enum Route { case detail(id: UUID) }
```

### Deep linking
Deep linking opens a specific screen from an external URL or notification.

```swift
.onOpenURL { url in handle(url) }
```

### Coordinators
Coordinators centralize navigation decisions outside individual views.

```swift
coordinator.showProfile(userID)
```
