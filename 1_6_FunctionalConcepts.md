# 1.6 Functional Concepts

Functional concepts help write concise transformations over values and collections.

## Sample Topics

### `map`
Transforms every element in a collection into a new value.

```swift
let names = users.map { $0.name }
```

### `compactMap`
Transforms elements and removes any nil results.

```swift
let numbers = strings.compactMap { Int($0) }
```

### `flatMap`
Flattens nested collections or transforms values while reducing nesting.

```swift
let allTags = posts.flatMap { $0.tags }
```

### `reduce`
Combines many values into one accumulated result.

```swift
let total = prices.reduce(0, +)
```

### Immutability
Immutability favors creating new values instead of changing existing ones.

```swift
let updated = user.withName("Alex")
```

### Chaining transformations
Chaining creates readable pipelines where each step transforms data.

```swift
let result = scores
    .filter { $0 > 70 }
    .map { $0 + 5 }
```
