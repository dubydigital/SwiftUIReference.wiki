####  For-in Loop (Iterating over an array):
```
let numbers = [1, 2, 3, 4, 5]
for number in numbers {
    print(number)
}
```
####  For-in Loop with a Range:
```
for i in 1...5 {
    print(\"Iteration: \\(i)\")
}

for i in 0..<5 {
    print(\"Iteration: \\(i)\")
}

var lyric = "Haters gonna"
for _ in 1...5 {
   lyric += "hate"
}
```
####  While Loop:
```
var count = 0
while count < 5 {
    print(\"Count is \\(count)\")
    count += 1
}
```
####  Repeat-While Loop (Executes at least once):
```
var number = 0
repeat {
    print(\"Number is \\(number)\")
    number += 1
} while number < 5
```
####  For-in Loop Iterating Over a Dictionary:
```
let fruits = [\"Apple\": 1, \"Banana\": 2, \"Orange\": 3]
for (fruit, count) in fruits {
    print(\"\(fruit): \\(count)\")
} 
```

#### Loop through dictionary
```
// Defining a dictionary with country codes and country names
var countryCodes: [String: String] = [
    "US": "United States",
    "JP": "Japan",
    "FR": "France",
    "IN": "India"
]

// Iterating over the dictionary
for (code, name) in countryCodes {
    print("\(code): \(name)")
}```


#### Filtering array: 

```
            let duplicatedArray:[MyStrcuct] = [....]

            let uniqueArray = Dictionary(grouping: self.scans, by: { $0.uuid })
                .compactMap { $0.value.first }
            print("\n--------------\n sorted \n--------------\n ")
            for  moo:myArray in uniqueArray {
                print("\(moo.ear_tag_id ?? "No Ear Tag") | \(moo.created_at)  |cattle uuid: \(moo.uuid)   ")
            }
```


