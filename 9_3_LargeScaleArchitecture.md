# 9.3 Large-scale architecture

Large-scale architecture helps codebases remain understandable as they grow.

## Sample Topics

### Boundaries
Clear lines between features, services, and layers.

```swift
protocol UserRepository {}
```

### Modules
Independent units of code with limited dependencies.

```swift
import AppCore
```

### Shared services
Reusable services such as analytics, auth, or networking.

```swift
let analytics: AnalyticsService
```

### Ownership
Teams or developers own clear areas of the app.

```swift
// Ownership: Checkout team owns CheckoutFeature
```
