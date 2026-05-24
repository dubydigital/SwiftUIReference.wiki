# Filtering 
Samples 
[Reference](https://www.youtube.com/watch?v=XTAziR-tY-A&t=3252s): 


```
Struct IndieApp {
	let name: String 
	let prices: Int
	let users: int
}

Let freeApps = appPortfolio.filter { $0.monthlyPrice: == 0} // has to be a condition 

// aka

Var highUsers: [IndiApp] = []
For app in appPortfolio { 
	if app.users > 5000 {
	highHusers.append(app)
	}
}
```

### Map
```
// Create new array by just name and additionally sorted
let appNames = appPortfolio.map { $0.name }.sorted()

// Can also  transform 
let increasedPrices = appPortfolio.map { $0.monthlyPrice * 1.5 }
```
 
### Reduce
```
let numbers = [3, 5, 8, 12]
// adds all in array
Let sum = numbers.reduce(0, + ) 
// 0 initial value

Let sum = numbers.reduce(100, -)

// get total users
Let totalUsers = appPortfolio.reduce(0, {$0 + $1.users})
```


### Chaining
```
Let recurringRevenue = appPortfolio.map { $0.monthlyPrice * Double($0.users) }.reduce(0, +)
Let recurringRevenue = appPortfolio.map { $0.monthlyPrice * Double($0.users) * 0.7 }.reduce(0, +)
```


### Compact Map
```
// Removes nils from array 
let nilNumbers: [Int?] = [1, nil, 17, nil, 3, 7]
let nonNilNumbers = nilNumbers.compactMap { $0 }
```

### Flat Map
```
Let arrayOfArrays: [[Int]] = [[1,2,3], [1,2,3],  [1,2,3] ] 
let singleArray = arrayOfArrays.flatMap { $0 }
// or
let singleArray = arrayOfArrays.flatMap { $0.map { $0 * 2} }
```

