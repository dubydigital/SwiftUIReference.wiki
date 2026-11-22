# Closure Lifetime

## @escaping

@escaping means the closure is allowed to outlive the function call.
<p></p>
In a network request, getAppetizers finishes executing before the server responds. The completed closure must therefore be stored and called later when the network request finishes.

```swift
func getAppetizers(
    completed: @escaping (Result<[Appetizer], Error>) -> Void
) {
    URLSession.shared.dataTask(with: someURL) { data, response, error in
        // This runs later, after getAppetizers() has already returned.

        if let error {
            completed(.failure(error))
            return
        }

        // Decode data...

        completed(.success(appetizers))
    }
    .resume()
}
```
Without @escaping, Swift assumes the closure will be executed before getAppetizers returns:

```swift
func performImmediately(completed: () -> Void) {
    completed()
}
```
Breaking down the closure type
- (Result<[Appetizer], Error>) -> Void

This closure:

- Receives a Result
- On success, contains [Appetizer]
- On failure, contains an Error
- Returns nothing, represented by Void

Example usage:
```swift
NetworkManager.shared.getAppetizers { result in
    switch result {
    case .success(let appetizers):
        print(appetizers)

    case .failure(let error):
        print(error.localizedDescription)
    }
}
```

A useful mental model is:
<p></p>
“Start the network request now, and run this closure later when the result is available.”
Because “later” occurs after getAppetizers returns, the closure is escaping.