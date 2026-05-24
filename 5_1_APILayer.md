# 5.1 API Layer

The API layer standardizes how network requests and responses are handled.

## Sample Topics

### Request building
Creates URLs, headers, methods, query parameters, and bodies.

```swift
var request = URLRequest(url: url)
```

### Middleware
Shared logic such as auth headers, logging, or request modification.

```swift
request.setValue(token, forHTTPHeaderField: "Authorization")
```

### Error handling
Converts server, network, and decoding failures into meaningful errors.

```swift
guard http.statusCode == 200 else { throw APIError.badStatus }
```

### Pagination
Loads large lists in pages instead of all at once.

```swift
let pageURL = base.appending(queryItems: [.init(name: "page", value: "2")])
```
