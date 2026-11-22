# AsyncImage

### PRO
easy to update

### CON
 won't cache image

```swift
import SwiftUI

struct AppetizerListCell: View {
    let imageURL: String    
    var body: some View {        
        HStack {
            ZStack {
                Color(.brandPrimary)
                    .frame(width: 136, height: 86)
                    .cornerRadius(12)
                // 1. Async Image
                AsyncImage(url: URL(string:  imageURL )) { image in
                    image
                        .resizable()
                        .aspectRatio(contentMode: .fill)
                        .frame(width: 128, height: 80)
                        .cornerRadius(12)
                } placeholder: {
                    Image("sample_img")
                        .resizable()
                        .aspectRatio(contentMode: .fit)
                        .frame(width: 128, height: 80)
                        .cornerRadius(12)
                }
            }
        }
    }
}

#Preview {
    AppetizerListCell(imageURL: "https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?auto=format&fit=crop&w=1200&q=80")
}

```

## Update Caching with Async Image
only iOS 27 and later

```swift
private let imageSession: URLSession = {
    let configuration = URLSessionConfiguration.default

    configuration.urlCache = URLCache(
        memoryCapacity: 50 * 1024 * 1024,   // 50 MB
        diskCapacity: 200 * 1024 * 1024     // 200 MB
    )

    configuration.requestCachePolicy = .useProtocolCachePolicy

    return URLSession(configuration: configuration)
}()
```
Then

```swift
AsyncImage(url: URL(string: appetizer.imageURL)) { image in
    image
        .resizable()
        .aspectRatio(contentMode: .fill)
        .frame(width: 128, height: 80)
        .clipShape(RoundedRectangle(cornerRadius: 12))
} placeholder: {
    Image("sample_img")
        .resizable()
        .aspectRatio(contentMode: .fill)
        .frame(width: 128, height: 80)
        .clipShape(RoundedRectangle(cornerRadius: 12))
}
.asyncImageURLSession(imageSession)
```