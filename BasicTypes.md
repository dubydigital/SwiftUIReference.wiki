# BasicTypes

### Basic Types

| Basic Type  |     |           |
|---    |---        |---        |
|Bool   | true      | false     |
|String |"Herrow"   |           |
|Int    | 1,2,3,4   |           |
|Double | 3.141592653589793     | 64-bit (8 bytes)|
|Float  |3.1415927              | 32-bit (4 bytes)|

| Collection Type       |       |       |
|---    |---            |---    |
| Array | Array<Int>[100,99,100]   |  can have duplicates  |
| Set   |  Set<String> = ["A","B","C"]|  no duplicates     | 
| Dictionary | [key: value] | var capitals = ["Texas":"Austin","France":"Paris"] |
| Tuple| (Type1, Type2)| ```let user = (name:"Alex", age: 29, isActive: true) ```|   |


| Custom Named Type       |       |       |
|---    |---            |---    |
| struct |||
| class |||

#### enum
```swift
enum Direction {
    case north
    case south
    case east
    case west
}

var currentHeading = Direction.north
currentHeading = .east

enum NetworkState {
    case idle
    case loading(progress: Double)
    case success(data: [String])
    case failure(errorMessage: String)
}

let state = NetworkState.loading(progress: 0.75)

switch state {
case .idle:
    print("Ready")
case .loading(let progress):
    print("Loading: \(Int(progress * 100))%")
case .success(let items):
    print("Fetched \(items.count) items")
case .failure(let message):
    print("Error: \(message)")
}
```