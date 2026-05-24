# 8.3 Core ML

Core ML runs trained machine learning models on Apple devices.

## Sample Topics

### MLModel
The compiled model used for prediction.

```swift
let config = MLModelConfiguration()
```

### Predictions
Outputs generated from model inputs.

```swift
// let output = try model.prediction(input: input)
```

### Model inputs
Data passed into the model.

```swift
// let input = MyModelInput(image: pixelBuffer)
```

### Model outputs
Data returned from the model.

```swift
// print(output.classLabel)
```
