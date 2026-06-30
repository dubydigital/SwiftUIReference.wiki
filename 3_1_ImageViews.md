# ImageView 

```
 Image(systemName: "person.fill")
            .resizable()
            .scaledToFit()
            .frame(width: 50, height: 50)
            .foregroundColor(Color.blue)
            .clipShape(Circle()) // Makes the image circular
```


# SwiftUI Image Examples

In **SwiftUI**, the view is called `Image`, not `ImageView`.

In **UIKit**, the equivalent view is called `UIImageView`.

This note shows simple examples for using images from:

1. App assets
2. Device/local storage
3. Remote URLs

---

## 1. Image Bundled with the App

Use this when the image is included inside your app, such as a logo, icon, placeholder, or static illustration.

First, add the image to **Assets.xcassets**.

Example:

```text
Assets.xcassets
 └── dog.imageset
```

Then use it in SwiftUI like this:

```swift
import SwiftUI

struct AssetImageExample: View {
    var body: some View {
        Image("dog")
            .resizable()
            .scaledToFit()
            .frame(width: 200, height: 200)
    }
}
```

### Simple Asset Image Example

```swift
Image("app_logo")
    .resizable()
    .scaledToFit()
    .frame(width: 120, height: 120)
```

---

## 2. Image Stored on the Device

Use this when the image is stored locally on the user's device.

Examples include:

- Profile photos
- User-generated images
- Downloaded images saved by the app
- Receipts
- Cached files

This example loads an image from the app's **Documents directory**.

```swift
import SwiftUI

struct LocalFileImageExample: View {
    var body: some View {
        if let image = loadImageFromDocuments(named: "profile.png") {
            Image(uiImage: image)
                .resizable()
                .scaledToFit()
                .frame(width: 200, height: 200)
        } else {
            Text("Image not found")
        }
    }

    func loadImageFromDocuments(named fileName: String) -> UIImage? {
        let documentsURL = FileManager.default.urls(
            for: .documentDirectory,
            in: .userDomainMask
        )[0]

        let fileURL = documentsURL.appendingPathComponent(fileName)

        guard let data = try? Data(contentsOf: fileURL) else {
            return nil
        }

        return UIImage(data: data)
    }
}
```

### Short Local Image Loading Example

```swift
func loadImageFromDocuments(named fileName: String) -> UIImage? {
    let documentsURL = FileManager.default.urls(
        for: .documentDirectory,
        in: .userDomainMask
    )[0]

    let fileURL = documentsURL.appendingPathComponent(fileName)

    guard let data = try? Data(contentsOf: fileURL) else {
        return nil
    }

    return UIImage(data: data)
}
```

Then display it with:

```swift
if let savedImage = loadImageFromDocuments(named: "profile.png") {
    Image(uiImage: savedImage)
        .resizable()
        .scaledToFit()
        .frame(width: 200, height: 200)
}
```

---

## 3. Image Hosted Remotely

Use this when the image comes from a URL.

Examples include:

- Profile pictures from an API
- Product images
- CDN-hosted images
- Cloud-hosted user uploads
- Images returned from a backend service

SwiftUI provides `AsyncImage` for loading remote images.

```swift
import SwiftUI

struct RemoteImageExample: View {
    let imageURL = URL(string: "https://example.com/profile.png")

    var body: some View {
        AsyncImage(url: imageURL) { phase in
            switch phase {
            case .empty:
                ProgressView()

            case .success(let image):
                image
                    .resizable()
                    .scaledToFit()
                    .frame(width: 200, height: 200)

            case .failure:
                Image(systemName: "photo")
                    .resizable()
                    .scaledToFit()
                    .frame(width: 100, height: 100)

            @unknown default:
                EmptyView()
            }
        }
    }
}
```

### Simpler Remote Image Example

```swift
AsyncImage(url: URL(string: "https://example.com/photo.jpg")) { image in
    image
        .resizable()
        .scaledToFit()
} placeholder: {
    ProgressView()
}
.frame(width: 200, height: 200)
```

---

## Quick Comparison

| Image Source | SwiftUI View | Example |
|---|---|---|
| App assets | `Image("name")` | `Image("dog")` |
| Device storage | `Image(uiImage:)` | `Image(uiImage: savedImage)` |
| Remote URL | `AsyncImage` | `AsyncImage(url: imageURL)` |

---

## Combined Example

This example shows both a bundled app image and a remote image in the same SwiftUI view.

```swift
import SwiftUI

struct ImageExamplesView: View {
    var body: some View {
        VStack(spacing: 24) {

            Image("app_logo")
                .resizable()
                .scaledToFit()
                .frame(width: 120, height: 120)

            AsyncImage(url: URL(string: "https://example.com/photo.jpg")) { image in
                image
                    .resizable()
                    .scaledToFit()
            } placeholder: {
                ProgressView()
            }
            .frame(width: 200, height: 200)
        }
        .padding()
    }
}
```

---

## Basic Rules to Remember

Use this for an image inside your app bundle:

```swift
Image("assetName")
```

Use this for an image already loaded as a `UIImage`:

```swift
Image(uiImage: someUIImage)
```

Use this for an image from a remote URL:

```swift
AsyncImage(url: url)
```

---

## Notes

- `Image` is a SwiftUI view.
- `UIImageView` is a UIKit view.
- `Image("name")` looks for images in the app bundle or asset catalog.
- `Image(uiImage:)` is useful when you already have a `UIImage`.
- `AsyncImage` is the simplest built-in SwiftUI way to load images from a URL.
- For production apps with advanced caching, retries, or placeholders, developers often use custom image loaders or third-party libraries.
