# Protocol Examples 

Structs do not have inheritance but you can use Protocols to get required variables i.e. 

## Method 1: Using Protocols (Recommended)
### A protocol defines a blueprint of properties. Any struct that adopts this protocol is guaranteed to have those variables. You can also use a Protocol Extension to provide default values.

```
import SwiftUI

// 1. Define the protocol ("Parent")
protocol IdentifiableItem {
    var id: String { get set }
    var createdAt: Date { get set }
}

// 2. Create child structs that conform to it
struct UserItem: IdentifiableItem {
    var id: String                  // Required
    var createdAt: Date             // Required
    var username: String            // Unique to child
}

struct ProductItem: IdentifiableItem {
    var id: String                  // Required
    var createdAt: Date             // Required
    var price: Double               // Unique to child
}
```