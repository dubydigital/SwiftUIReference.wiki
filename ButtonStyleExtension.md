# Button Style Extension 

Uses custom modifier and apply an extension to a View to style a button i.e.

```swift
import SwiftUI

struct StandardButtonStyle: ViewModifier {
    func body(content: Content) -> some View {
        content
            .buttonStyle(.bordered)
            .tint(.brandPrimary)
            .controlSize(.large)
    }
}
 
extension View {
    func standardButtonStyle() -> some View {
        self.modifier(StandardButtonStyle())
    }
}
```

## Sample 
```swift
            Button {
                print("Button tapped")
            } label: {
                Text("My Button")
            }
//            .modifier(StandardButtonStyle()). <-- Use modifier directly 
            .standardButtonStyle() <-- Use View Extension using modifier
            .padding(.bottom,30)

```