# Concurrency

Async Await


#### Task
```swift
 Task {
            do {
                appetizers = try await NetworkManager.shared.getAppetizersTask()
                isLoading = false
            } catch {
                alertItem = AlertContext.invalidResponse
                isLoading = false
            }
        }


// 1. Define the asynchronous throwing function
func fetchUserData() async throws -> User {
    let url = URL(string: "https://example.com")!
    
    // The network call suspends here, freeing the thread
    let (data, _) = try await URLSession.shared.data(from: url) 
    
    let user = try JSONDecoder().decode(User.self, from: data)
    return user
}

// 2. Call it from a synchronous context using a Task
func loadProfile() {
    Task {
        do {
            let user = try await fetchUserData()
            print("Welcome back, \(user.name)")
        } catch {
            print("Failed to fetch user: \(error)")
        }
    }
}

```


You can mark "async" and or "throws" if it "throws" something
```swift
func getAppetizers() async throws ->  [Appetizer]  {... }
```

## Sample Network call: 
```swift
import UIKit

final class NetworkManager {

    static let shared = NetworkManager()
    private let cache = NSCache<NSString, UIImage>()
    
    static let baseURL = "https://xxxx.execute-api.us-east-1.amazonaws.com/prod/"
    private let appetizerURL = baseURL + "appetizers"
    
    private init() {}
    func getAppetizersTask() async throws ->  [Appetizer] {
        guard let url = URL(string: appetizerURL) else {
            // Throws invalid error
            throw APError.invalidURL
        }
        // (data, response) touple, returns non-optional data and response otherwise throws error
        let (data, response) = try await URLSession.shared.data(from: url )
        guard let response = response as? HTTPURLResponse, response.statusCode == 200 else {
            throw APError.invalidResponse
        }
        do {
            let decoder = JSONDecoder()
            /* // Option 1 to decode & return response:
            let decodedResponse = try decoder.decode(AppetizerResponse.self, from: data)
            return decodedResponse.request
            */
            
            // Option 2 to decode & return response:
            return try decoder.decode(AppetizerResponse.self, from: data).request
        } catch {
            // Throws invalid Data
            throw APError.invalidData
        }
     }
}

```


## View Model Function Sample
Make sure to add @MainActor to ensure main thread ui changes are handled.
```swift
// add "@MainActor" when using the async await api call getAppetrizersTask
@MainActor final class AppetizerListViewModel: ObservableObject {
    @Published var appetizers: [Appetizer] = []
    @Published var alertItem: AlertItem?
    @Published var isLoading: Bool = false
                
    // Using new Async Await Call
    func getAppetrizersTask(){
        self.isLoading = true
        Task {
            do {
                appetizers = try await NetworkManager.shared.getAppetizersTask()
                isLoading = false
            } catch {
                alertItem = AlertContext.invalidResponse
                isLoading = false
            }
        }
    }
}
```

## How it's called
```swift
import SwiftUI
struct AppetizerListView: View {
    @StateObject var viewModel = AppetizerListViewModel()
    var body: some View {
        ZStack {
            NavigationView {
                List(viewModel.appetizers, id: \.id) { appetizer in
                    AppetizerListCell(appetizer: appetizer)
//                        .listRowSeparator(.hidden)
//                        .listRowSeparatorTint(.brandPrimary)
                        .alignmentGuide(.listRowSeparatorLeading) { dimensions in
                                   dimensions[.leading]
                               }
                        .onTapGesture {
                            print("tapGesture")
                            viewModel.isShowingDetail = true
                            viewModel.selectedAppetizer = appetizer
                        }
                }
                .navigationTitle(Text("🍟 Appetizers"))
                .disabled(viewModel.isShowingDetail)
            }
            .onAppear() {
//                viewModel.getAppetizers() <--  Old API Call
            }
            .task {
                viewModel.getAppetrizersTask() <--  Async Await Task API Call
            }
        }
    }
}
```