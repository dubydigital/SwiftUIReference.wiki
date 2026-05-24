# 8.4 Vision

Vision analyzes images and video for visual understanding tasks.

## Sample Topics

### Image requests
Requests define the visual analysis to perform.

```swift
let request = VNDetectFaceRectanglesRequest()
```

### Text recognition
Finds and reads text in images.

```swift
let request = VNRecognizeTextRequest()
```

### Object detection
Locates recognized objects in images or frames.

```swift
// Use VNCoreMLRequest with an object detection model
```

### VNRequest
Base request type for Vision operations.

```swift
let requests: [VNRequest] = [request]
```
