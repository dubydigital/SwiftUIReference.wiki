## Basics 

## SwiftUI Modfiers

Order 
- Text > Frame > BGColor > ForeColor > Font > Corner Radius

##### Dictionary
```
// Defining a dictionary with country codes and country names
var countryCodes: [String: String] = [
    "US": "United States",
    "JP": "Japan",
    "FR": "France",
    "IN": "India"
]

// Accessing a value using a key
if let countryName = countryCodes["JP"] {
    print("The country name for 'JP' is \(countryName).")
}

// Adding a new key-value pair
countryCodes["DE"] = "Germany"

// Updating an existing value
countryCodes["IN"] = "Bharat"

// Removing a key-value pair
countryCodes.removeValue(forKey: "FR")

// Iterating over the dictionary
for (code, name) in countryCodes {
    print("\(code): \(name)")
}
```
##### Array
```
 let items = Array (1...20) // Sample Data
```
##### Loops
```
 ForEach(items, id: \.self) { item in
                     Text("Item \(item)")}

for i in 1...5 {
    print(i)
}
```

#### Random Generator
```
Int.random(in: lower…upper)
Int.random(in:  1…3 )
// closed range  inclusive of 1 & 3

“..< “  excludes ‘upper’

FLoat.random()
Boolean.random()
```

