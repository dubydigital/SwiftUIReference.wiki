# Binding Sample 

Sample of Binding. Essentially a parent classs has a Variable that can be controlled by the child class.  In order for that to happen, the child class must have the same variable but marked as @Binding.  When Child class manipulate the variable that is bound to the parent class, it will modify the parent classs variable.


### My Parent Class
```swift
struct AppetizerListView: View {
    @State private var isShowingDetail = false

    var body: some View {
        VStack {
            if isShowingDetail {
                MyChildClass(isShowingDetail: $isShowingDetail )
            }
            
        }
    }
}

```

## Make sure to add the "$" on variables that are binding i.e. 
```swift
MyChildClass(isShowingDetail: $isShowingDetail )
```

### My Child Class
```swift
import SwiftUI
struct MyChildClass: View {
    // My Binding variable: 
    @Binding var isShowingDetail:Bool
    
    var body: some View {
        VStack {
             Text("Child Class")
        }
        .frame(width: 300, height: 525)
        .overlay( Button {
            print("Detail Dismiss")
            self.isShowingDetail = false
        } label:{
            ZStack{
                Circle()
                    .frame(width:30, height: 30)
                    .foregroundColor(.white)
                    .opacity(0.6)
                Image(systemName: "xmark")
                    .imageScale(.medium)
                    .frame(width:44, height: 44)
                    .foregroundColor(.black)
            }
        }.padding(5) , alignment: .topTrailing)
    }
}

#Preview {
    MyChildClass(appetizer: MockData.sampleAppetizer, isShowingDetail: .constant(false))
}

```

## Binding in a ViewModel Sample

```swift
import SwiftUI
final class FrameworkDetailViewModel: ObservableObject {
    var framework: Framework
    var isShowingDetailView: Binding<Bool>  // <-- 1. Binding
    
    init(framework: Framework, isShowingDetailView: Binding<Bool>) { // <-- 2. Initializer
        self.framework = framework
        self.isShowingDetailView = isShowingDetailView // <-- 3. Binding
    }
}
```

How it's used: 
```swift
import SwiftUI

struct FrameworkDetailView: View {
    @ObservedObject var viewModel: FrameworkDetailViewModel // <-- ObservedObject our ViewModel
    
    var body: some View {
        VStack {
            // Use wrappedValue for the binding '$viewModel.isShowingDetailView.wrappedValue'
            DismissButtonView(isShowingDetailView: $viewModel.isShowingDetailView.wrappedValue)
        
            Spacer()
            FrameworkTitleView(frameWork: viewModel.framework)
        }
    }
}
```