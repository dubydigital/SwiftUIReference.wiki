# 3.2 State Management

State management controls where data lives and how changes flow through the UI.


# Property Wrappers
- @State 
- @Binding 
- @StateObject  // creating new object
- @ObserverObject  // passing it in
- @EnvironmentObject // Moves down hierarchy 

## @EnvironmentObject

```
import SwiftUI

class UserSettings: ObservableObject {
    @Published var username: String = "Devil Dog"
}

struct PropertyWrapperView: View {
    let userSettings = UserSettings()
    
    var body: some View {
        VStack {
            InnerView()
        }
        .environmentObject(userSettings)
    }
}

struct InnerView: View {
    @EnvironmentObject var userSettings: UserSettings
    
    var body: some View {
        Text("Hello:  \(userSettings.username)" )
    }
}

#Preview {
    PropertyWrapperView()
}

```

### `@State`
Local source-of-truth state owned by a view identity.

```swift
@State private var isPresented = false
```

### `@Binding`
A two-way connection to state owned elsewhere.

```swift
Toggle("On", isOn: $isOn)
```

### `@ObservedObject`
A view observes an external reference object.

```swift
@ObservedObject var viewModel: ProfileViewModel
```

### `@StateObject`
A view creates and owns an observable reference object.

```swift
@StateObject private var viewModel = ProfileViewModel()
```

### `@EnvironmentObject`
Shared observable state provided through the environment.

```swift
@EnvironmentObject var session: SessionStore
```

### `@Observable`
Modern Observation macro for observable model types.

```swift
@Observable
final class Counter { var count = 0 }
```

### Data flow patterns
Patterns that define how data moves through screens and features.

```swift
Button("Save") { viewModel.send(.saveTapped) }
```
