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