# 3.7 Interoperability

Interoperability allows SwiftUI to reuse UIKit components and controllers.

## Sample Topics

### UIKit bridging
Bridging connects SwiftUI views with UIKit APIs.

```swift
// Use representable wrappers to bridge UIKit into SwiftUI
```

### UIViewRepresentable
Wraps a UIKit `UIView` for SwiftUI.

```swift
struct WrappedView: UIViewRepresentable {
    func makeUIView(context: Context) -> UIView { UIView() }
    func updateUIView(_ uiView: UIView, context: Context) {}
}
```

### UIViewControllerRepresentable
Wraps a UIKit `UIViewController` for SwiftUI.

```swift
struct WrappedController: UIViewControllerRepresentable {
    func makeUIViewController(context: Context) -> UIViewController { UIViewController() }
    func updateUIViewController(_ vc: UIViewController, context: Context) {}
}
```
