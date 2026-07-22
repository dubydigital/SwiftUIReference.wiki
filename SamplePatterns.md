# Sample Patterns

### Singleton
```
import Foundation
// Singleton
final class NetworkManager {
    static let shared = NetworkManager()    
    private init() {}
}
```