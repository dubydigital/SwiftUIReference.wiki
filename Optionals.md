# Optionals

## if let 
```
Let age: Int?
// IF LET
If let revealAge = age {
	print(age)
} else {
	// no age
}
```
## guard let 
```
func check(age: Int?) {
	guard let age = age else {
		print(“age is nil”)
		return 
	}	
	if age > 40 {
		// age exist
	}
} 
```

## nil Coaliescing 
```
let age = user.age ?? 0
```

## Force unwrap
```
let age = user.age!
```
## Optional Chaining 
```
struct User? {
	let name: String
	let age: Int
} 
var optionalUser: User? 
Let name = optionalUser?.name ?? “Not given” 
```


