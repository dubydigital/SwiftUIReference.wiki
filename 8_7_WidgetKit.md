# 8.7 WidgetKit

WidgetKit creates glanceable widgets powered by timelines.

## Sample Topics

### Widgets
Small UI experiences outside the main app.

```swift
struct MyWidget: Widget { var body: some WidgetConfiguration { StaticConfiguration(kind: "kind", provider: Provider()) { entry in Text("Hi") } } }
```

### Timelines
Scheduled entries that update widget content.

```swift
Timeline(entries: entries, policy: .atEnd)
```

### Entries
Data snapshots for a widget at a point in time.

```swift
struct Entry: TimelineEntry { let date: Date }
```

### Widget configuration
Defines how a widget appears and behaves.

```swift
StaticConfiguration(kind: "weather", provider: Provider()) { entry in Text("Weather") }
```
