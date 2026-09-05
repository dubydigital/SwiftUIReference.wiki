# State Management

## @State
- @State — locally owned view state
- A property wrapper typethat can read and write a value managed by SwiftUI
- View is invalidated when value changes, view struct is re-drawn

## @Binding
- @Binding — a reference-like connection to state owned elsewhere
- A property wrapper type that can read and write a value owned by a source of truth
```
// Child view
struct ChildView:UIViewControllerRepresentable {
    @binding var myBindingVar: String
}

// Parent View
struct ParentView: View {
    @StateObject var viewModel = ParentViewModel()
    var body: some View {
        ChildView(myBindingVar: $viewModel.bindingVar )
    }
}
```


## @StateObject 
- @StateObject — a view-owned observable reference object
- Property wrapper type that instantiates an observable object
- SwiftUI creates new instance of teh object only once for each instance of the structure that declares the object

## @ObservedObject 
- @ObservedObject — observes an object owned elsewhere
- Unlike StateObject, ObservedObjec will be destroyed and created each time. 
- Use this when you are passing in a viewModel for example which you don't instantiate.  I.e. 
```

struct DetailView: View {
    @ObservedObject var viewModel: FrameworkDetailViewModel
    var body: some View {
        VStack {
            ...
        }
    }
}
```
Parent View creates the object and pass it to the ChildView with an ObserveObject parameter
```
struct MyParenentView: View {
     @StateObject var viewModel = ParentViewModel()
     var body: some View {
        DetailView(viewModel: viewModel) <--  Pass in a viewModel here to the DetailView with the ObservedObject viewModel 
     }
}

```

## @EnvironmentObject
- @EnvironmentObject — observes shared data provided through the environment
- Usually sits much higher i.e. App level @main
- Solves having to keep passing a binding object
```
@main
struct MyApp: App {
    var myEnvObject = MyEnvObject()
    WindowGroup {
        MyChildView().environmentObject(myEnvObject)
    }
}
```
- Children should be able to access the environment object via: 
```
struct MyChildView: View {
    @EnvironmentObject var myEnvObject:MyEnvObject 

    var body: some View {
        Text(myEnvObject.name)
    }
}
```

## @Published 
- @Published — publishes changes from an ObservableObject

## ObservableObject 
- ObservableObject — a Combine-era protocol for observable reference models
- A type of object with a publisher that emits before the object has changed
```
class MyObservableObjectViewModel: ObservableObject {
    @Published var name: String. // <-- Must mark as @Published
    ...
}
// Class observing the Observable Object
struct MyObservingView: View {

    @StateObject var viewModel = MyObservableObjectViewModel()

    var body: some View {
        Text(viewModel.name)
    }
}
```

## @Observable 

- The NEWER Observation framework approach
- Alternative to ObservableObject @Publish

#### Old Way
```
import SwiftUI
class MyViewModel: ObservableObject {
    @Published var name: String
}

struct MyChildView: View {
    @StateObject var vieModel = MyViewModel(name: Kimbo)
    ... 
    Text(viewModel.name)
}
```
#### New Way
```
import SwiftUI
import Observation // <--  Add
@Observable class MyViewModel {
    var name: String = ""
}

struct MyChildView: View {
    var vieModel = MyViewModel(name: Kimbo)
}
```


## Sample View Model 
```
import Foundation
import SwiftUI
internal import Combine

final class AppetizerListViewModel: ObservableObject {
    @Published var appetizers: [Appetizer] = []
    @Published var alertItem: AlertItem?
    @Published var isLoading: Bool = false
         
    func getAppetizers() {    
        self.isLoading = true        
        NetworkManager.shared.getAppetizers { result in
            DispatchQueue.main.async { // Update UI On main Thread                  self.isLoading = false    
                switch result {
                case .success(let appetizers):
                    self.appetizers = appetizers
                case .failure(let error):
                    switch error {
                    case .invalidResponse:
                        self.alertItem = AlertContext.invalidResponse
                    case .invalidURL:
                        self.alertItem = AlertContext.invalidURL
                    case .invalidData:
                        self.alertItem = AlertContext.invalidData
                    case .unableToComplete:
                        self.alertItem = AlertContext.unableToComplete
                    }
                }
            }

        }
    }
}
```
#### View Sample 
```
import SwiftUI

struct AppetizerListView: View {
    @StateObject var viewModel = AppetizerListViewModel()
    
//    @State private var appetizers: [Appetizer] = []
    private var useMock: Bool = false
        
    var body: some View {
        ZStack {
            NavigationView {
                if useMock {
                    // Using Mock Data:
                    List(MockData.appetizers, id: \.id) { appetizer in
                        AppetizerListCell(appetizer: appetizer)
                    }
                    .navigationTitle(Text("🍟 Appetizers"))
                } else {
                    List(viewModel.appetizers, id: \.id) { appetizer in
                        AppetizerListCell(appetizer: appetizer)
                    }
                    .navigationTitle(Text("🍟 Appetizers"))
                }
            }
            .onAppear() {
                viewModel.getAppetizers()
            }
            if viewModel.isLoading {
                LoadingView()
            }
        }
        .alert(item: $viewModel.alertItem) { alertItem in
            Alert(title: alertItem.title,
                  message: alertItem.message,
                  dismissButton: alertItem.dismissButton)
        }
    }
}
```
