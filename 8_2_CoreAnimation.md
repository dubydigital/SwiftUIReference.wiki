# 8.2 Core Animation

Core Animation powers efficient animations and compositing using layers.

## Sample Topics

### CALayer
The backing layer used for drawing and compositing.

```swift
view.layer.cornerRadius = 16
```

### CABasicAnimation
A simple animation between two values.

```swift
let animation = CABasicAnimation(keyPath: "opacity")
```

### Timing
Controls duration, curve, and pacing.

```swift
animation.duration = 0.25
```

### Compositing
Combines layers efficiently on screen.

```swift
view.layer.masksToBounds = true
```
