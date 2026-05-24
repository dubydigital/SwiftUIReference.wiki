# 8.5 AVFoundation

AVFoundation supports capture, playback, editing, and processing of audiovisual media.

## Sample Topics

### Camera
Capture photos and video from device cameras.

```swift
let session = AVCaptureSession()
```

### Playback
Play audio and video content.

```swift
let player = AVPlayer(url: videoURL)
```

### Recording
Record audio or video streams.

```swift
let output = AVCaptureMovieFileOutput()
```

### AVCaptureSession
Coordinates capture inputs and outputs.

```swift
session.startRunning()
```
