# State Management

- @State — locally owned view state
- @Binding — a reference-like connection to state owned elsewhere
- @StateObject — a view-owned observable reference object
- @ObservedObject — observes an object owned elsewhere
- @EnvironmentObject — observes shared data provided through the environment
- @Published — publishes changes from an ObservableObject
- ObservableObject — a Combine-era protocol for observable reference models
- @Observable — the newer Observation framework approach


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
