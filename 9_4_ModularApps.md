# 9.4 Modular apps

Modular apps split code into focused pieces that can build and evolve independently.

## Sample Topics

### Feature modules
Modules containing one product feature.

```swift
import SearchFeature
```

### Shared modules
Reusable modules used by many features.

```swift
import DesignSystem
```

### Package boundaries
Rules controlling what each module exposes.

```swift
public struct PrimaryButton: View { }
```
