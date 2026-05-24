# 4.2 Feature Organization

Feature organization keeps related code together and makes ownership clearer.

## Sample Topics

### Modularization
Splits the app into smaller independent modules.

```swift
import ProfileFeature
```

### Feature folders
Groups views, models, services, and tests by product feature.

```swift
// Features/Search/SearchView.swift
```

### Shared components
Reusable UI or utility code shared across multiple features.

```swift
struct PrimaryButton: View { var body: some View { Text("Continue") } }
```
