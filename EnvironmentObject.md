# Environment Ovject 

## Sample 


Order Class
```swift
import Foundation
internal import Combine

final class Order: ObservableObject {
    @Published var items: [Appetizer] = []
}
```

Our main app class
```swift
@main
struct AppetizersApp: App {
    var order = Order() // <--- our environment object    
    var body: some Scene {
        WindowGroup {
            AppetizerTabView().environmentObject(order)
        }
    }
}
```

Child Class using environment object


## Sample Add Environment object to a preview: 
```swift
#Preview {
    OrderView()
        .environmentObject(Order()) // <-- Add here
}
```