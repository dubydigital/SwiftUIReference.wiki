# Modifiers

Sample Modifier for button: 

```swift
import Foundation
import SwiftUI

struct StandardButtonStyle: ViewModifier {
    func body(content: Content) -> some View {
        content
            .buttonStyle(.bordered)
            .tint(.brandPrimary)
            .controlSize(.large)
    }
}
 

```

### How it's used: 
```

```