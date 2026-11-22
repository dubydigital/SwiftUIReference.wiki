# Forms

Form Samples: 
```swift
import SwiftUI

struct AccountView: View {
    @State private var firstName = ""
    @State private var lastName = ""
    @State private var email = ""
    @State private var birthdate = Date()
    @State private var extraNapkins = false
    @State private var frequentRefils = false
    
    var body: some View {
        NavigationView {
            //-------------
            // FORM
            //-------------
            Form {
                Section(header: Text("Personal Info")) {
                    //-------------
                    // TextFields
                    //-------------
                    TextField("First Name", text: $firstName)
                    TextField("Last Name", text: $lastName)
                    TextField("Email", text: $email)
                        .keyboardType(.emailAddress)
                        .autocapitalization(.none)
                        .disableAutocorrection(true)
                    //-------------    
                    // Date Picker
                    //-------------
                    DatePicker("Birthday", selection: $birthdate, displayedComponents: .date)
                    //-------------
                    // Save Button
                    //-------------
                    Button {
                        print("Save")
                        save()
                    } label : {
                        Text("Save Changes")
                    }
                    
                }                
                Section(header: Text("Requests")) {
                    //-------------
                    // Toggles
                    //-------------
                    Toggle("Extra Napkins", isOn: $extraNapkins)
                    Toggle("Frequent Refils", isOn: $frequentRefils)
                }
                .toggleStyle(SwitchToggleStyle(tint: .brandPrimary))
                                
            }
            .navigationTitle(Text("😀 Account"))
        }
    }
    
    func save() {
        print("Save Pressed")
    }
    
}

```