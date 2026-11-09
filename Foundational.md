
# Foundational 

## Ternary Sample
```
 myBoolianValue ? 20 : 0
```

## SWiftUI Pros
- Forms
- Declarative or (MV Model View Pattern) @State driven
- Async Awit for network calls
- Async Image for lazy loading etc.
- system images


## Classes vs Struct
Both Create Objects 

##### Classes 
- Reference Type i.e. shared document 
- Has Inheritance, can sublclass
- Can override function
```
 var myCar = Car(2024)
 stolenCar = myCar 
 stolenCar.color = .red
 // myCar is now also .red 
```

##### Struct
ℹ️ \*Structs always get created and deleted, is more light weight \*
- Value Type
- Lightweight, ideal for views
- Structs are copied 
```
 var myCarStruct = Car(2024)
 stolenCar = myCarStruct // makes a copy
```

## ViewBuilders 
- @ViewBuilder basically the open and close { } i.e. 
`ZStack {  }` <br>
`@ViewBuilder content: () -> Content`
- Simple sample in action: 
```
ZStack {
    GroceryItremList(...)
        .onAppear(...)
        .sheet(isPresented: $isShowingItemDetail) {...}
        .alert(item: $viewModel.alertItem) {...}

        if viewModel.isLoading{
            LoadingView()
        } else if viewModel.categoryItems.isEmpty {
            EmptyState(message: "There are no items in this...)
        }
}
```


## Array vs Set
[Reference](https://www.youtube.com/watch?v=XTAziR-tY-A&t=3252s): 

- Array can have the same values and always right order
- Sets NO duplicates, unordered, best performance 


### Basic Array
```
var myArray: Array<String> = ["1", "2", "3","4","5","6","7","8"]
```

Var students: set = [“Mark”, “Megan”, “Maggie”, “Maeve”]

// overlap
var students1: set = [“Mark”, “Megan”, “Maggie”, “Maeve”]
var students2: set = [“Mark”, “Megan”, “Maggie”, “Maeve”]

let experiencedDevs = students1.intersection(students2)

// Subract 
Let jrSwiftDev = students1.subtracting(student2)

// Disjoint
Returns true if no overlap
student1.isDisjoint(with: student2) 

// Union
// Exclusive 

// Subset 
swiftUIDevs.isSubset(of: swiftDevs) 

// Superset

// Insert, Delete, Find
swiftDev.insert(“Rudeboy”)
```

## TidBits
Context 
- Just a type alias 
``context: UIViewControllerRepresentableContext<ScannerView>``

> Context: 📦 What is UIViewControllerRepresentableContext<ScannerView>?
In SwiftUI, when you wrap a UIViewController using UIViewControllerRepresentable, you work with a context that provides:
- coordinator: A bridge between UIKit and SwiftUI
- environment: Access to SwiftUI environment values like colorScheme, sizeCategory, etc.
```
func makeUIViewController(context: Context) -> MyScannerViewController {
    let vc = MyScannerViewController()
    vc.delegate = context.coordinator
    return vc
}
// Using the alias:
typealias Context = UIViewControllerRepresentableContext<ScannerView>
// just makes this cleaner:
func makeUIViewController(context: Context) -> UIViewController
```



## Closures 
() -> () = {} 
#### 1. Basic Closure Declaration & Execution
```
let greet = {
    print("Hello, world!")
}

greet() // prints: Hello, world!

```
#### 2. Closure with Parameters and Return Value
```
let add: (Int, Int) -> Int = { a, b in
    return a + b
}

let result = add(3, 5) // result = 8
```

#### 3. Function Accepting a Closure
```
func performAction(_ action: () -> Void) {
    action()
}

performAction {
    print("Action performed!") // prints this
}
```

#### 4. SwiftUI Button with Closure
```
struct ContentView: View {
    var body: some View {
        Button(action: {
            print("Button tapped")
        }) {
            Text("Tap Me")
        }
    }
}
```
#### 5. Passing a Closure to a Custom View
```
struct CustomButton: View {
    let title: String
    let onTap: () -> Void // closure passed in
    
    var body: some View {
        Button(action: {
            onTap()
        }) {
            Text(title)
        }
    }
}

// Usage:
struct ParentView: View {
    var body: some View {
        CustomButton(title: "Say Hi") {
            print("Hi from ParentView")
        }
    }
}
```
#### 6. Async Function with Completion Closure
```
func fetchData(completion: @escaping (String) -> Void) {
    DispatchQueue.global().asyncAfter(deadline: .now() + 1) {
        completion("Data loaded")
    }
}

// Call:
fetchData { result in
    print(result) // prints: Data loaded
}
```



## Generics 
- Eliminates code duplication 

### Example without Generics
```
func swapInts(_ a: inout Int, _ b: inout Int) {
    let temp = a
    a = b
    b = temp
}
```

### Example with Generics

Instead, you can write one function that works for any type:
```
func swapValues<T>(_ a: inout T, _ b: inout T) {
    let temp = a
    a = b
    b = temp
}
```

Now you can swap Integers, Doubles, Strings, or any type without writing multiple functions!
```
var num1 = 10
var num2 = 20
swapValues(&num1, &num2) // Works for Int

var str1 = "Hello"
var str2 = "World"
swapValues(&str1, &str2) // Works for String too!

```


---
```
func driveHome<T: Drivable>(vehicle: T) {

}

Protocol Drivable {
	var motor: Motor { get }
	var wheels: Int { get }
}

i.e. 

Struct Porsche911GT3: Drivable {
	var motor: Motor
	var wheels: Int
}

let my911 = Porsche911GT3(motor: Motor(), wheels: 4) 
Let myMotorCyle = Motorcycle(motor: Motor(), wheels: 2)

driveHome(vehicle: my911)
driveHome(vehicle: myMotorcycle) 

// Another example:

func determineHigherValue<T: Comparable>(valueOne: T, valueTwo: T) {
	let higherValue = valueOne > valueTwo ? Aliueone : valueTwo
	print(“\(higherValue)”)

}

determineHigherValue(valueOne: “Sean”, valueTwo: “Swift”)

// sample can convert following to Generics:

func fetchUser(from url: URL) async throws -> User {
	let (data, _) = try await URLSession.shared.data(from: url)

	do {
		return try decoder.decode(User.self, from: data)
	} catch {
		throw error
	}
} 

func fetchRepo(from url: URL) async throws -> Rep {
	let (data, _) = try await URLSession.shared.data(from: url)

	do {
		return try decoder.decode(Repo.self, from: data)
	} catch {
		throw error
	}
} 

// Can be converted to Generics: 

func fetchData<T: Decodable  >(for: T.Type, from url: URL) async throws -> T {
	let (data, _) = try await URLSession.shared.data(from: url)

	do {
		return try decoder.decode(T.self, from: data)
	} catch {
		throw error
	}
} 
```



