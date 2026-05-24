# 8 Apple Frameworks

Apple frameworks provide specialized capabilities for media, machine learning, maps, widgets, cloud data, and more.

## Sample Topics

### Combine
Reactive streams and publishers.

```swift
Just("Hello").sink { print($0) }
```

### Core Animation
Low-level animation and layer rendering.

```swift
view.layer.cornerRadius = 12
```

### Core ML
On-device machine learning.

```swift
let config = MLModelConfiguration()
```

### Vision
Computer vision and image analysis.

```swift
let request = VNRecognizeTextRequest()
```

### AVFoundation
Audio, video, camera, and media workflows.

```swift
let session = AVCaptureSession()
```

### MapKit
Maps, regions, annotations, and routes.

```swift
Map { Marker("Austin", coordinate: coordinate) }
```

### WidgetKit
Home screen and lock screen widgets.

```swift
struct Entry: TimelineEntry { let date: Date }
```

### ActivityKit
Live Activities and Dynamic Island updates.

```swift
// Activity<MyAttributes>.request(...)
```

### CloudKit
iCloud-backed data storage and sync.

```swift
let container = CKContainer.default()
```
