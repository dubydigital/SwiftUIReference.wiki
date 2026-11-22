# Download List Images

Sample a ListView with placeholder images that caches download images from a url. 
// Sample Json response: 
```swift
{
    "request": [
        {
            "id": 1,
            "name": "Classic Buffalo Wings",
            "description": "Crispy chicken wings tossed in spicy buffalo sauce.",
            "price": 10.99,
            "imageURL": "https://images.unsplash.com/photo-1555939594-58d7cb561ad1?auto=format&fit=crop&w=1200&q=80",
            "calories": 720,
            "protein": 48,
            "carbs": 18
        }
    ]
}
```

## Network Manager
```swift
import UIKit

// Singleton
final class NetworkManager {

    static let shared = NetworkManager()
    private let cache = NSCache<NSString, UIImage>()
    
    static let baseURL = "https://xxxx.execute-api.us-east-1.amazonaws.com/prod/"
    private let appetizerURL = baseURL + "appetizers"
    
    private init() {}

    func downloadImage(fromURLString urlString: String, completed: @escaping (UIImage?) -> Void) {
        print("downloadImage: urlString: \(urlString)")
        // Use unique keys, in sample using URL
        let cacheKey = NSString(string: urlString)
        
        // If cache   exist
        if let image = cache.object(forKey:cacheKey) {
            print("downloadImage: cache does not exist")
            completed(image)
            return
        }
        // Check URL
        guard let url = URL(string: urlString) else {
            print("downloadImage: url does not checkout")
            completed(nil)
            return
        }
        // URL Session        
        let task = URLSession.shared.dataTask(with: URLRequest(url: url)) { (data, response, error) in
            guard let data = data, let image = UIImage(data: data ) else {
                print("downloadImage: Bad Data")
                completed(nil)
                return
            }
            // Set image for cacheKey
            self.cache.setObject(image, forKey: cacheKey)
            completed(image)// <-- Don't forget this
        }
        // Resume
        task.resume()
    }
}

```

## Remote Image  Cached and place holder
```swift
import SwiftUI
internal import Combine

final class ImageLoader: ObservableObject {
    @Published var image: Image? = nil
    
    func load(fromURLString urlString: String ) {
        
        NetworkManager.shared.downloadImage(fromURLString: urlString) { uiImage in
            guard let uiImage = uiImage else {
                return
            }
            // Main thread to trigger UI
            DispatchQueue.main.async {
                self.image = Image(uiImage: uiImage)
            }
        }
    }
}

// Placeholder Image
struct RemoteImage: View {
    var image: Image?
    var body: some View {
        image?.resizable() ?? Image("DPL_Logo")
    }
}

// Use in our ListView
struct AppetizerRemoteImage: View {
    @StateObject var imageLoader = ImageLoader()
    let urlString: String
    
    var body: some View {
        // Remote Image
        RemoteImage(image: imageLoader.image)
            .onAppear {
                // On Appear, load
                imageLoader.load(fromURLString: urlString)
            }
    }
}
```

## Used in a ListView Cell

```swift
import SwiftUI

struct AppetizerListCell: View {
    let appetizer: Appetizer
    
    var body: some View {
        HStack {
            AppetizerRemoteImage(urlString: appetizer.imageURL)
                .aspectRatio(contentMode: .fill)
                .frame(width: 128, height: 85.1)
                .cornerRadius(12)
            
//            Image("sample_img")
//                .resizable()
//                .aspectRatio(contentMode: .fit)
//                .frame(width: 128, height: 85.1)
//                .cornerRadius(12)
            
            VStack(alignment: .leading, spacing: 5) {
                Text(appetizer.name)
                    .font(.title2)
                    .bold().fontWeight(.medium)
                Text("$\(appetizer.price, specifier: "%.2f")")
                    .font(.title2).foregroundColor(Color.secondary)
                    .fontWeight(.semibold)
            }
            .padding(.leading)
        }
    }
}
```