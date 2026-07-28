# Safe/Optional Unwrapping | Optional Binding

## Optional Binding (if let)
Use this when you want to execute code only if the optional contains a value. The unwrapped variable is only available inside the if block.
```
let username: String? = "Alice"
if let unwrappedName = username {
    print("Hello, \(unwrappedName)!") // Accessible here
} else {
    print("No username found.")
}
// unwrappedName is not accessible here
```

## 2. Early Exit (guard let)
Use this inside functions to exit early if an optional is nil. It keeps your code flat and readable. The unwrapped variable remains available for the rest of the scope.
```
func greetUser(username: String?) {
    guard let unwrappedName = username else {
        print("Exiting: No username found.")
        return // Must exit the function
    }
    
    print("Hello, \(unwrappedName)!") // Accessible here and below
}
```

## 3. Nil-Coalescing (??)
Use this to unwrap an optional and provide a default fallback value if the optional is nil.
```
let userRole: String? = nil
let activeRole = userRole ?? "Guest"

print("User is logged in as: \(activeRole)") // Prints "Guest"
```

## 4. Optional Chaining (?.)
Use this to call methods, properties, or subscripts on an optional that might currently be nil. If the optional is nil, the entire chain fails gracefully and returns nil.
```
struct Task {
    let title: String
}

let currentTask: Task? = Task(title: "Code in Swift")
let titleLength = currentTask?.title.count // Returns an Optional Int (Int?)
```

## 5. Pattern Matching (switch)
In Swift, optionals are actually implemented as an enum under the hood. This enum has two cases: .none (which represents nil) and .some(Value) (which holds the actual wrapped data).Because optionals are enums, you can use Swift's powerful pattern matching system (switch and if case) to unwrap them
### A. The Standard switch Pattern
This matches the explicit underlying structure of the optional enum.
```
let score: Int? = 85

switch score {
case .some(let value):
    print("The actual score is \(value)")
case .none:
    print("No score was recorded")
}

```

### B. Shorthand switch Pattern (The ? Operator)
Swift provides a cleaner shorthand using a question mark (?) after the variable name. This allows you to skip writing .some.
```
let jobTitle: String? = "Engineer"

switch jobTitle {
case let title?: 
    print("Job title is: \(title)")
case nil:
    print("Unemployed or not specified")
}
```

### C. Pattern Matching with Value Filtering (where)
The real power of pattern matching comes when you combine unwrapping with conditional filters using the where clause. This evaluates everything in a single, readable line
```
let temperature: Int? = 102

switch temperature {
case let temp? where temp >= 100:
    print("High fever alert: \(temp)°F!")
case let temp? where temp > 98:
    print("Low-grade fever: \(temp)°F")
case let temp?:
    print("Normal temperature: \(temp)°F")
case nil:
    print("No temperature data available")
}

```