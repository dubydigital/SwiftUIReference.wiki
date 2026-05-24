# 4 Architecture

Architecture organizes code so apps are easier to test, maintain, scale, and reason about.

## Sample Topics

### Design Patterns
Reusable approaches like MVC, MVVM, Coordinator, Redux/TCA, and Clean Architecture.

```swift
final class ViewModel: ObservableObject { @Published var title = "" }
```

### Feature Organization
How files and modules are grouped around features.

```swift
// Features/Profile/ProfileView.swift
```

### State Architecture
How app state is modeled and updated.

```swift
struct AppState { var isLoggedIn = false }
```

### Dependency Management
How packages, services, and modules are wired together.

```swift
let api = LiveAPIClient()
```
