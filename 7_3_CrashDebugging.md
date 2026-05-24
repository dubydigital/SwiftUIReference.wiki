# 7.3 Crash Debugging

Crash debugging turns crash reports into actionable fixes.

## Sample Topics

### Symbolication
Converts crash addresses into readable function names and lines.

```swift
// Upload dSYM files for symbolicated crash reports
```

### Crash logs
Reports that show where and why the app crashed.

```swift
// Inspect exception type and crashed thread
```

### Analytics
Runtime data that helps identify crash patterns.

```swift
analytics.track("crash_context", properties: ["screen": screen])
```
