# 1.1 Syntax & Basics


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
--- 
### How inout Works

>Tip By adding inout before a parameter, you tell Swift:
"Don't copy this value; work with the original one."
The function can change the original variable.
```
func changeNumber(_ num: inout Int) {
    num = 100  // This directly modifies the original variable.
}

var myNumber = 5
changeNumber(&myNumber)  // Pass with `&`
print(myNumber)  // Now prints 100, because the original value was changed.

```

>Tip: The **&** symbol is required when calling a function with an inout parameter. It tells Swift:

###



### Variables (`var`, `let`)
`let` creates constants and `var` creates mutable values. Prefer `let` until a value actually needs to change.

```swift
let maxCount = 10
var currentCount = 0
```

### Types
Types describe what kind of value something is, such as `String`, `Int`, `Bool`, or a custom model.

```swift
let title: String = "Home"
let count: Int = 3
```

### Type inference
Swift can often infer a type from the assigned value, reducing unnecessary type annotations.

```swift
let username = "mark" // inferred as String
```

### Operators
Operators perform assignment, arithmetic, comparison, logical checks, and nil coalescing.

```swift
let total = 10 + 5
let isPassing = total >= 15
```

### Control flow
Control flow includes `if`, `switch`, `for`, `while`, and early exits like `guard`.

```swift
for number in 1...3 {
    print(number)
}
```

### Functions
Functions group reusable behavior and can accept parameters, return values, and throw errors.

```swift
func greet(_ name: String) -> String {
    "Hello, \(name)"
}
```

### Closures
Closures are inline blocks of behavior often passed into APIs like `map`, `Button`, or async callbacks.

```swift
let squared = [1, 2, 3].map { $0 * $0 }
```

### Optionals
Optionals represent values that may or may not exist and must be safely unwrapped.

```swift
let name: String? = "Mark"
if let name { print(name) }
```

### Error handling
Swift uses `throw`, `try`, `catch`, and `Result` to model operations that can fail.

```swift
do {
    try save()
} catch {
    print(error)
}
```
