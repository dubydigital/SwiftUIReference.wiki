# 8.6 MapKit

MapKit adds maps, annotations, locations, and routes to apps.

## Sample Topics

### Map
Displays map content in SwiftUI or UIKit.

```swift
Map(position: $position)
```

### Annotations
Marks points of interest.

```swift
Marker("Home", coordinate: coordinate)
```

### Regions
Defines the visible map area.

```swift
let region = MKCoordinateRegion(center: coordinate, span: span)
```

### Directions
Calculates routes between locations.

```swift
let request = MKDirections.Request()
```
