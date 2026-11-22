# Cache

```swift
import UIKit

 private let cache = NSCache<NSString, UIImage>()

// Use unique keys, in sample using URL
let cacheKey = NSString(string: fromURLString)

```


Cache stores the image in your app’s memory (RAM).
<br>
It is not normally saved permanently to disk. The cache is cleared when:
<br>
- The app is terminated
- iOS removes cached objects because of memory pressure
- You manually clear it
- The NSCache instance is deallocated
<br>

#### To clear the entire cache:
```swift
cache.removeAllObjects()
```

#### Sample Class:
```swift
import UIKit

// Singleton
final class NetworkManager {

    static let shared = NetworkManager()
    private let cache = NSCache<NSString, UIImage>()
    
    static let baseURL = "https://xxx.execute-api.us-east-1.amazonaws.com/prod/"
    private let appetizerURL = baseURL + "appetizers"
    
    private init() {}
    
    func getAppetizers(completed: @escaping (Result<[Appetizer], APError>) -> Void) {
        guard let url = URL(string: appetizerURL ) else {
            completed(.failure(.invalidURL))
            print("error: invalidURL")
            return
        }
        
        let task = URLSession.shared.dataTask(with: URLRequest(url: url)) { data, response, error in
            if let _ = error {
                completed(.failure(.unableToComplete))
                print("error: unableToComplete")
                return
            }
            
            guard let response = response as? HTTPURLResponse, response.statusCode == 200 else {
                completed(.failure(.invalidResponse))
                print("error: invalidResponse")
                return
            }
            
            guard let data = data else {
                completed(.failure(.invalidData))
                print("error: invalidData")
                return
            }
            
            // Decoder
            do {
                let decoder = JSONDecoder()
                let decodedRespose = try decoder.decode(AppetizerResponse.self, from: data)
                completed(.success(decodedRespose.request))
            } catch {
                completed(.failure(APError.invalidData))
                print("error: invalidData")
            }
        }
                
        task.resume()
    }
    
    func downloadImage(fromURLString urlString: String, completed: @escaping (UIImage?) -> Void) {
        // Use unique keys, in sample using URL
        let cacheKey = NSString(string: urlString)
        
        // If cache   exist
        if let image = cache.object(forKey:cacheKey) {
            completed(image)
            return
        }
        // Check URL
        guard let url = URL(string: urlString) else {
            completed(nil)
            return
        }
        
        let task = URLSession.shared.dataTask(with: URLRequest(url: url)) { (data, response, error) in
            guard let data = data, let image = UIImage(data: data ) else {
                // Bad data
                completed(nil)
                return
            }
            // Set image for cacheKey
            self.cache.setObject(image, forKey: cacheKey)
        }
        // Resume
        task.resume()
    }
}

```