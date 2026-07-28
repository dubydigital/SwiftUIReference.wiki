
# String Extensions

## String Interpolation sample
```
let name = "Alice"
let age = 28

let greeting = "Hello, my name is \(name) and I am \(age) years old."
print(greeting) 
// Prints: Hello, my name is Alice and I am 28 years old.

```

## Email validation String Extension

```
import Foundation

extension String {
    var isValidEmail: Bool {
        let emailFormat = "[A-Z0-9a-z._%+-]+@[A-Za-z0-9.-]+\\.[A-Za-z]{2,64}"
        let emailPredicate = NSPredicate(format: "SELF MATCHES %@", emailFormat)
        return emailPredicate.evaluate(with: self)
    }
}

```