* Decodoabe just for decoding
* Encodable for manipulating data
* Codable both

```
/*
    "imageURL": "https://seanallen-course-backend.herokuapp.com/images/appetizers/asian-flank-steak.jpg",
    "description": "This perfectly thin cut just melts in your mouth.",
    "calories": 300,
    "protein": 14,
    "name": "Asian Flank Steak",
    "price": 8.99,
    "carbs": 0,
    "id": 1
*/

struct Appetizer: Decodable  {
    let id: Int
    let name: String
    let description: String
    let price: Double
    let imageURL: String
    let calories: Int
    let protein: Int
    let carbs: Int
     
}
```
