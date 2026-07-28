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

## @ObservedObject 
- @ObservedObject — observes an object owned elsewhere

## @EnvironmentObject
- @EnvironmentObject — observes shared data provided through the environment

## @Published 
- @Published — publishes changes from an ObservableObject


## - @Observable 
— the newer Observation framework approach

## ObservableObject 
- ObservableObject — a Combine-era protocol for observable reference models




#### Sample View Model 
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
