# Text


### Text Samples 

```
VStack(spacing: 5){
    Text("Calories")
        .bold()
        .font(.caption)
    Text("\(appetizer.calories)" )
        .foregroundColor(.secondary)
        .fontWeight(.semibold)
        .italic()
}
```


### TextField Samples 
```
@State private var firstName = ""
@State private var lastName = ""
@State private var email = ""

VStack{
    TextField("First Name", text: $firstName)
    TextField("Last Name", text: $lastName)
    TextField("Email", text: $email)
        .keyboardType(.emailAddress)
        .autocapitalization(.none)
        .disableAutocorrection(true)
}
```