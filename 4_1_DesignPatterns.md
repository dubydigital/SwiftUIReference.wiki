# 4.1 Design Patterns

Design patterns help separate responsibilities and reduce accidental complexity.

## Sample Topics

### MVC
Separates model, view, and controller responsibilities.

```swift
class ProfileViewController: UIViewController { }
```

### MVVM
Moves presentation logic into a ViewModel observed by the UI.

```swift
@StateObject var viewModel = ProfileViewModel()
```

### Coordinator
Moves navigation logic outside of views or view controllers.

```swift
coordinator.showDetail(id: item.id)
```

### Redux / TCA
Uses unidirectional data flow with state, actions, reducers, and effects.

```swift
enum Action { case buttonTapped }
```

### Clean Architecture
Separates domain rules from UI and infrastructure details.

```swift
protocol GetUserUseCase { func execute() async throws -> User }
```
