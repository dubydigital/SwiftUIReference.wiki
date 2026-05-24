# 2.4 Networking

Networking covers making API calls, decoding server responses, and handling failure conditions.

## Sample Topics

### URLSession
Apple's main API for HTTP requests and downloads.

```swift
let (data, response) = try await URLSession.shared.data(from: url)
```

### REST
A common API style based on resources, URLs, and HTTP methods.

```swift
var request = URLRequest(url: url)
request.httpMethod = "GET"
```

### JSON
A common data format for API request and response bodies.

```swift
let json = try JSONSerialization.jsonObject(with: data)
```

### Codable
Swift's standard way to encode and decode models.

```swift
let user = try JSONDecoder().decode(User.self, from: data)
```

### Authentication
Authentication proves who the user or client is, often using tokens.

```swift
request.setValue("Bearer \(token)", forHTTPHeaderField: "Authorization")
```

### Retry logic
Retry logic handles temporary failures like flaky connections.

```swift
for attempt in 1...3 {
    do { return try await load() } catch { print(attempt) }
}
```

### Caching
Caching saves responses locally to improve speed and reduce network usage.

```swift
URLCache.shared.storeCachedResponse(cached, for: request)
```
