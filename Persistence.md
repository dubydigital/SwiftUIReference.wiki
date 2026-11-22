# Persistence

## @AppStorage | NSUserDefaults 

- @AppStorage uses NSUserDefaults and monitors it for changes.  Persistence of user storge ideal for small persistence. 

```swift

import Foundation
import SwiftUI
internal import Combine

final class AccountViewModel: ObservableObject {
     
    // App Storage
    @AppStorage("user") private var userData: Data?
        
    @Published var user = User()
    @Published var alertItem: AlertItem?
    //-----------------
    // Saves User in Defaults
    //-----------------
    func saveChanges() {
        guard isValidForm  else { return }
        
        // encode user to data
        do {
            // Encodes User Data
            let data = try JSONEncoder().encode(user)
            userData = data
            alertItem = AlertContext.userSaveSuccess
        } catch {
            alertItem = AlertContext.invalidUserData
        }
    }
    //-----------------
    // Retrieves User 
    //-----------------
    func retrieveUser() {
        // Check if User Data is not nil
        guard let userData = userData else { return }
        do {
            // Assign data to user
            user = try JSONDecoder().decode(User.self, from: userData )
        } catch {
            alertItem = AlertContext.invalidUserData
        }
    }

    ...
}

```