
# Foundational 

## 1. Operators
| Symbol | Info |
|---|---|
| + | Addition
| - | Subtraction
| / | Division
| < | Less than
| > | Greater than
| == | Equals
| != | Not equal
| ! | Not or Force unwrap (postfix)
| && | And
| ? : | Ternary conditional
| ... | Closed range (inclusive)
| ..<   | Half-open range (excludes upper bound)
| ===	| Reference identity (same class instance)
| !==	| Reference non-identity
| &	| In-out argument (&value)
| ->	| Function return type
| as?	| Conditional type cast
| as!	| Forced type cast
| is	| Type checking

## Ternary Sample
```swift
 myBoolianValue ? 20 : 0
```
## 2. SwiftUI Advantages

- **Declarative UI:** Views automatically update when state changes.
- **State management:** `@State`, `@Binding` and `@Observable`.
- **Forms:** Built-in form controls and layouts.
- **Concurrency:** `async/await` for asynchronous operations.
- **AsyncImage:** Asynchronous remote image loading.
- **SF Symbols:** Built-in system icons.


## 3. Class vs. Struct
Both Create Objects 
| Class | Struct |
|---|---|
| Reference type | Value type/Lightweigh |
| Ideal for shared identity | Ideal for models and SwiftUI views |
| Shares references | Independent value semantics |
| Supports inheritance | No inheritance |
| Supports method overriding | No method overriding |


### Key Architectural Differences
| Feature | UIKit | SwiftUI |
|---|---|---|
| Programming Style	| Imperative (you tell the UI how and when to update)	| Declarative (you describe what the UI should look like for a given state)| 
| Core Pattern	| MVC (Model-View-Controller)	| MV (Model-View) or MVVM | 
| Data Flow	| Manual via Delegates, Closures, or NotificationCenter	| Automatic via Property Wrappers (@State, @Binding, @Observable)| 
| View Types | Heavyweight classes (UIView, UIViewController)	| Lightweight, disposable value types (struct conforming to View)| 


## Strong vs Weak
* calling self in thread after controller deallocated retains it. 
* need to make it weak so when controller is dismissed, it should be deallocated
```swift 
// Strong by default
Class Person {
   var pet: Pet? 
}
// Weak
// Child can't own parent or delegate
class Child {
   weak var parent: Parent? // Child does not own parent
   weak var delegate: MyDelegate // used in delegate
}
```
Another weak sample:
```swift
func scanCard() {
    nfcService.onCardRead = { [weak self] balance in
        guard let self = self else { return }   // or just `guard let self` (Swift 5.7+)
        self.balanceLabel.text = "$\(balance)"
    }
    nfcService.beginSession()
}
```

## Unowned
Use it when the other object always outlives you, it can never be nil while you're alive.
It's non-optional and it's not set to nil.  If the object is gone when you access, you crash: 
```swift
Class CreditCard {
   unowned let customer: Customer // a card can't exist without its customer
   init(customer: Customer){self.customer = customer}
}

class Customer {
    let name: String
    var card: CreditCard?

    init(name: String) {
        self.name = name
    }

    deinit {
        print("Customer deallocated")
    }
}

class CreditCard {
    unowned let customer: Customer

    init(customer: Customer) {
        self.customer = customer
    }

    deinit {
        print("CreditCard deallocated")
    }
}

// Usage
var customer: Customer? = Customer(name: "John")

customer?.card = CreditCard(customer: customer!)

print(customer?.card?.customer.name ?? "")
// John

customer = nil
// Customer deallocated
// CreditCard deallocated

// Another Sample:
nfcService.onCardRead = { [unowned self] balance in
    self.balanceLabel.text = "$\(balance)"   // crashes if self is gone
}
```


## Protocol:
1. Define the protocol 
```swift
protocol Vehicle {
    var speed: Int { get set }
    func drive()
}
```
2. Struct conforms to Vehicle
```swift
struct Car: Vehicle {
    var speed: Int = 60

    func drive() {
        print("Car driving at \(speed) mph")
    }
}
```

### Protocol as generic
```swift
// Sample 1
protocol DataService {
    associatedtype T

    func fetch() -> T
}

// Sample 2
protocol DataService<T> {
    associatedtype T
    func fetch() -> T
}
```

**Class — Shared Reference**

```swift
class Car {
    var color = "Blue"
}

let car1 = Car()
let car2 = car1
car2.color = "Red"

// car1.color is now "Red"
```

**Struct — Value Semantics**

```swift
struct Car {
    var color = "Blue"
}

var car1 = Car()
var car2 = car1
car2.color = "Red"

// car1.color remains "Blue"
```

**Key:** Classes share object references. Structs have independent value semantics, even when Swift optimizes copying.

## 4. @ViewBuilder

A result builder that allows multiple views and conditional statements to be declared within a view-producing closure.

```swift
@ViewBuilder
var content: some View {
    if isLoading {
        ProgressView()
    } else if items.isEmpty {
        ContentUnavailableView("No Items", systemImage: "tray")
    } else {
        ItemListView()
    }
}
```

Containers such as `VStack`, `HStack` and `ZStack` use `@ViewBuilder` for their content closures.

## Array vs. Set

| Array | Set |
|---|---|
| Ordered | Unordered |
| Allows duplicates | Unique elements |
| Index-based access | Fast average lookup |
| Preserves insertion order | No guaranteed order |

**Array**

```swift
var numbers = [1, 2, 3, 3]
numbers.append(4)
```

**Set**

```swift
var devs: Set = ["Mark", "Megan", "Maeve"]
var seniors: Set = ["Mark", "Maggie"]
```

**Set Operations**

```swift
devs.intersection(seniors)          // Common elements
devs.union(seniors)                 // All unique elements
devs.subtracting(seniors)          // Only in devs
devs.symmetricDifference(seniors)  // In either, not both
devs.isDisjoint(with: seniors)     // No overlap?
devs.isSubset(of: seniors)         // devs contained in seniors?
devs.isSuperset(of: seniors)       // devs contains all seniors?

devs.insert("Rudeboy")
devs.remove("Mark")
devs.contains("Maeve")             // true
```


## 6. Context — UIKit Integration

`Context` is a type alias provided by `UIViewControllerRepresentable`.

```swift
typealias Context =
    UIViewControllerRepresentableContext<ScannerView>
```

Provides:

- **Coordinator:** Communication between UIKit and SwiftUI.
- **Environment:** Access to SwiftUI environment values.
- **Transaction:** Information about the current SwiftUI update.

```swift
func makeUIViewController(context: Context)
    -> ScannerViewController {

    let vc = ScannerViewController()
    vc.delegate = context.coordinator
    return vc
}
```

## 7. Closures

A closure is a self-contained block of executable code that can be stored or passed around.

**Syntax**

```swift
() -> Void                   // No parameters or return
(Int, Int) -> Int            // Two Ints, returns Int
```

**Basic Closure**

```swift
let greet = { print("Hello!") }
greet()
```

**Parameters and Return Value**

```swift
let add: (Int, Int) -> Int = { a, b in
    a + b
}

add(3, 5) // 8
```

**Function Accepting a Closure**

```swift
func performAction(_ action: () -> Void) {
    action()
}

performAction {
    print("Done!")
}
```

**SwiftUI Button Closure**

```swift
Button("Tap Me") {
    print("Tapped")
}
```

**Custom View with Closure**

```swift
struct CustomButton: View {
    let title: String
    let onTap: () -> Void

    var body: some View {
        Button(title, action: onTap)
    }
}

// Usage
CustomButton(title: "Hello") {
    print("Tapped")
}
```

**@escaping Completion Closure**

Used when a closure executes after the function returns.

```swift
func fetchData(completion: @escaping (String) -> Void) {
    DispatchQueue.global().async {
        completion("Data loaded")
    }
}

fetchData { result in
    print(result)
}
```

**Key:** `@escaping` allows a closure to outlive the function call. Modern Swift often uses `async/await` instead of completion handlers.

## 8. Generics

Generics allow reusable, type-safe code without duplication.

**Generic Swap**

```swift
func swapValues<T>(_ a: inout T, _ b: inout T) {
    let temp = a
    a = b
    b = temp
}

var x = 10
var y = 20
swapValues(&x, &y)
```

`T` is a placeholder for any type.

**Protocol-Constrained Generics**

```swift
protocol Drivable {
    var wheels: Int { get }
}

struct Porsche: Drivable {
    let wheels = 4
}

func drive<T: Drivable>(vehicle: T) {
    print(vehicle.wheels)
}

drive(vehicle: Porsche())
```

`T: Drivable` restricts accepted types to those conforming to `Drivable`.

**Comparable Constraint**

```swift
func higher<T: Comparable>(_ a: T, _ b: T) -> T {
    a > b ? a : b
}

higher(10, 20)       // 20
higher("A", "Z")     // "Z"
```

**Generic Networking with Decodable**

Avoid writing separate network functions for each model.

```swift
func fetchData<T: Decodable>(
    _ type: T.Type,
    from url: URL
) async throws -> T {

    let (data, _) = try await URLSession.shared.data(from: url)
    return try JSONDecoder().decode(T.self, from: data)
}
```

**Usage**

```swift
let user = try await fetchData(User.self, from: url)
let repo = try await fetchData(Repo.self, from: url)
```

**Key:** Generics provide type safety and reusability while protocol constraints define which types are allowed.

---

## Quick Interview Reminders

- **Class:** Reference semantics, identity and inheritance.
- **Struct:** Value semantics and independent copies.
- **@ViewBuilder:** Builds view hierarchies from multiple expressions.
- **Array:** Ordered collection allowing duplicates.
- **Set:** Unique elements with efficient membership checks.
- **Closure:** Executable code passed or stored as a value.
- **@escaping:** Closure can execute after its enclosing function returns.
- **Generic `<T>`:** Reusable code for multiple types.
- **Generic `<T: Protocol>`:** Restricts types to protocol conformers.
- **Decodable:** Converts encoded data into Swift models.
- **async/await:** Structured asynchronous programming.