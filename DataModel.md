# Data Model


// Start with your object i.e.  Appetizer Object: 

```swift
struct Appetizer: Decodable {
    let id: Int
    let name: String
    let description: String
    let price: Double
    let imageURL: String
    let calories: Int
    let protiein: Int
    let carbs: Int
}
```

#### CODABLE Can use to parse
- Tpye alias
- Decodable when you receive
- Encodable to update to server
- Codable does both decode and encode

#### Identifiable 
Make sure to use identifiable and provide unique id: 

```swift
struct Appetizer: Decodable, Identifiable {
    let id: Int
    let name: String
    let description: String
    let price: Double
    let imageURL: String
    let calories: Int
    let protiein: Int
    let carbs: Int
}
```