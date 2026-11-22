# Alert | Progress Views

## Simple Sample alert
```SWIFT
ZStack {
     ProgressView("Loading...")
                .progressViewStyle(CircularProgressViewStyle(tint: .brandPrimary))
                .scaleEffect(1.5)
}
```

```swift
struct ActivityIndicator: UIViewRepresentable {
    func makeUIView(context: Context) -> UIActivityIndicatorView {
        let activityIndicatorView = UIActivityIndicatorView(style: .large)
        activityIndicatorView.color = .brandPrimary
        activityIndicatorView.startAnimating()
        return activityIndicatorView
    }
    func updateUIView(_ uiView: UIActivityIndicatorView, context: Context) {
        //
    }
}
struct LoadingView: View {
    var body: some View {
        ZStack {
            Color(.systemBackground)
                .ignoresSafeArea(.all)            
//            ActivityIndicator()            
            ProgressView()
                .progressViewStyle(CircularProgressViewStyle(tint: .brandPrimary))
        }
    }
}
```


### Alert Item 
```swift
import SwiftUI

struct AlertItem: Identifiable {
    let id = UUID()
    let title: Text
    let message: Text
    let dismissButton: Alert.Button
}

struct AlertContext {     
    static let unableToComplete = AlertItem(title: Text("Server Error"),
                                            message: Text("Unable to complete your request at this time, please check your internet connection"),
                                            dismissButton: .default(Text("OK") ))
    
    //MARK: - Account Alerts
    static let invalidForm = AlertItem(title: Text("Invalid form"),
                                           message: Text("Please make sure all forms are filled"),
                                           dismissButton: .default(Text("OK") ))
    
    static let invalidEmail = AlertItem(title: Text("Invalid Email"),
                                      message: Text("Please make sure your email is valid"),
                                      dismissButton: .default(Text("OK") ))
}

```


### View Model 
```swift
import SwiftUI
internal import Combine

final class AccountViewModel: ObservableObject {
    @Published  var email = ""
    @Published var alertItem: AlertItem?

        var isValidForm: Bool {       
        guard email.isValidEmail else { // Uses String Extension for Email Validation
            alertItem = AlertContext.invalidEmail
            return false
        }        
        return true
    }
}
```

- [String Extension](StringExtension)
### View Using Alert 
```swift
struct AccountView: View {
    @StateObject var accountViewModel = AccountViewModel()
    
    var body: some View {
        NavigationView {             
             Button { save()
            } label : {
                Text("Save Changes")
            }
        }
    }.alert(item: $accountViewModel.alertItem) { alertItem in
            Alert(title: alertItem.title,
                  message: alertItem.message,
                  dismissButton: .cancel())
        }

    func save() {
        if accountViewModel.isValidForm {
            print("Save Pressed")
        }
    }
}

```