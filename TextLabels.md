# Text & Lables | FocusState 

## Text Sample
### Sample Text with price: 
```
// $10.00
    Text("$\(appetizer.price, specifier: "%.2f")")
```

## FocusState

```
//
//  AccountView.swift
//  Appetizers
//
//  Created by Mark Dubouzet on 7/8/26.
//

import SwiftUI

struct AccountView: View {
    @StateObject var accountViewModel = AccountViewModel()
    @FocusState private var focusedTextField: FormTextField? // <-- Add
    
    enum FormTextField { // <-- Add
        case firstName
        case lastName
        case email
    }
    
    var body: some View {
        NavigationView {
            Form {
                Section(header: Text("Personal Info")) {
                    TextField("First Name", text: $accountViewModel.user.firstName)
                        .focused($focusedTextField, equals: .firstName) // <-- Add
                        .onSubmit({ // <-- Add
                            focusedTextField = .lastName
                        })
                        .submitLabel(.next) //<-- Next
                    
                    TextField("Last Name", text: $accountViewModel.user.lastName)
                        .focused($focusedTextField, equals: .lastName) // <-- Add
                        .onSubmit { focusedTextField = .email } // <-- Add
//                        .submitLabel(.next) //<-- Next
                    
                    TextField("Email", text: $accountViewModel.user.email)
                        .focused($focusedTextField, equals: .email) // <-- Add
                        .onSubmit { focusedTextField = nil } // <-- Add 
                        .submitLabel(.continue) //<-- Continue
                        .keyboardType(.emailAddress)
                        .autocapitalization(.none)
                        .disableAutocorrection(true)
                    
                    DatePicker("Birthday", selection: $accountViewModel.user.birthdate, displayedComponents: .date)
                    
                    Button {
                        print("Save")
                        accountViewModel.saveChanges()
                    } label : {
                        Text("Save Changes")
                    }
                }
                
                Section(header: Text("Requests")) {
                    Toggle("Extra Napkins", isOn: $accountViewModel.user.extraNapkins)
                    Toggle("Frequent Refils", isOn: $accountViewModel.user.frequentRefils)
                }
                .toggleStyle(SwitchToggleStyle(tint: .brandPrimary))
                                
            }
            .onAppear {
                accountViewModel.retrieveUser()
            }
            .navigationTitle(Text("😀 Account")) / <-- ADD THIS DISMISS BUTTON ON KEYBOARD
                        .toolbar {
                ToolbarItemGroup(placement: .keyboard) {
                    Button("Dismiss"){focusedTextField = nil }
                }
            }
        }
        .alert(item: $accountViewModel.alertItem) { alertItem in
            Alert(title: alertItem.title,
                  message: alertItem.message,
                  dismissButton: .cancel(Text("Done")) )
        }
    }
    

}

#Preview {
    AccountView()
}

```

## Custom Toolbar Keyboard Dismiss 
```
            .toolbar {
                ToolbarItemGroup(placement: .keyboard) {
                    Spacer()
                    Button {
                        focusedTextField = nil
                    } label: {
                        Image(systemName: "keyboard.chevron.compact.down")
                    }
                    .accessibilityLabel("Dismiss Keyboard")
                }
            }
```