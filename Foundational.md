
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
- Value Type
- Lightweight, ideal for views
- Structs are copied 
```
 var myCarStruct = Car(2024)
 stolenCar = myCarStruct // makes a copy
```





## TidBits
Context 
- Just a type alias 
``context: UIViewControllerRepresentableContext<ScannerView>``

## Closures 
() -> () = {} 

```

{ (parameters) -> returnType in 
	// statements
}

// Function Sample
func topStudentFilterF(student: Student) -> Bool {
	return student.testScore > 80
}

// Closure Sample
var topStudentFilter: (Student) -> Bool = { student in 
	return student.testScore > 80
} 

// use
Let topStudents = students.filter()


// Common sample:
VStack is a closure with optional parameters 
VStack {
} 
```

## Generics 
- Eliminates code duplication 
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



