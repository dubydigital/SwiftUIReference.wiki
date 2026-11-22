# Images

# SwiftUI Image Loading Guide

SwiftUI handles images differently depending on whether they come from SF Symbols, your Asset Catalog, a local file path, or a remote URL. **Use `Image` for local assets and system symbols, `UIImage` (or `NSImage` on macOS) for local file paths, and `AsyncImage` for remote URLs.**

---

## 1. System Images (SF Symbols)
Use `Image(systemName:)` to render built-in vector icons. Because they behave like text, you can style them with `.font()` and `.foregroundStyle()`.

```swift
import SwiftUI

struct SystemImageSample: View {
    var body: some View {
        Image(systemName: "star.fill")
            .font(.system(size: 40))
            .foregroundStyle(.yellow)
    }
}
```

---

## 2. Asset Catalog Images
For images added to your Xcode `Assets.xcassets` folder (or Resources in a Swift Playground), pass the asset's name as a string. Always add `.resizable()` before changing its dimensions.

```swift
import SwiftUI

struct AssetImageSample: View {
    var body: some View {
        Image("ProfileAvatar")
            .resizable()
            .scaledToFill()
            .frame(width: 120, height: 120)
            .clipShape(Circle())
    }
}
```

---

## 3. Local File Path or App Bundle
SwiftUI's `Image` does not have a direct initializer for a local file path string. Instead, load the file into a `UIImage` first (using `contentsOfFile` or `Bundle.main`), then pass it to `Image(uiImage:)`.

*(Note: On macOS, replace `UIImage` with `NSImage` and use `Image(nsImage:)`.)*

```swift
import SwiftUI

struct FileImageSample: View {
    // Example 1: From a specific file path (e.g., Documents directory)
    let filePath: String
    
    var body: some View {
        if let uiImage = UIImage(contentsOfFile: filePath) {
            Image(uiImage: uiImage)
                .resizable()
                .scaledToFit()
                .frame(height: 200)
        } else {
            // Fallback if the file isn't found
            Image(systemName: "photo.badge.exclamationmark")
                .foregroundStyle(.secondary)
        }
    }
}

// Example 2: Loading a loose file from the App Bundle
func bundleImage(named filename: String, ext: String) -> Image {
    if let url = Bundle.main.url(forResource: filename, withExtension: ext),
       let data = try? Data(contentsOf: url),
       let uiImage = UIImage(data: data) {
        return Image(uiImage: uiImage)
    }
    return Image(systemName: "xmark.octagon")
}
```

---

## 4. Remote URL (`AsyncImage`)
Use `AsyncImage` to download and display images from the web. Using the `phase` initializer lets you cleanly handle loading spinners and network errors.

```swift
import SwiftUI

struct RemoteImageSample: View {
    let imageURL = URL(string: "https://picsum.photos")

    var body: some View {
        AsyncImage(url: imageURL) { phase in
            switch phase {
            case .empty:
                // Loading state
                ProgressView()
            case .success(let image):
                // Loaded image
                image
                    .resizable()
                    .scaledToFill()
            case .failure:
                // Error state
                Image(systemName: "wifi.exclamationmark")
                    .font(.largeTitle)
                    .foregroundStyle(.red)
            @unknown default:
                EmptyView()
            }
        }
        .frame(width: 200, height: 200)
        .background(Color.gray.opacity(0.1))
        .clipShape(RoundedRectangle(cornerRadius: 16))
    }
}
```

---

## Quick Comparison

| Source | Initializer | Resizable? | Built-in Async / Fallback |
| :--- | :--- | :--- | :--- |
| **SF Symbols** | `Image(systemName: "...")` | Uses `.font()` | No (always available) |
| **Asset Catalog** | `Image("assetName")` | `.resizable()` | No |
| **Local File** | `Image(uiImage: ...)` | `.resizable()` | Manual `if let` check |
| **Web URL** | `AsyncImage(url: ...)` | `.resizable()` inside `.success` | Yes (`AsyncImagePhase`) |
