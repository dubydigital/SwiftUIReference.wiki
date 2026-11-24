# Basic Network Calls


> @escaping means the closure is allowed to outlive the function call. 
# Itunes Sample
```swift

struct MusicItem: Identifiable, Decodable {
    let id = UUID() // For SwiftUIList
    let trackName: String
    let artistName: String
    let artworkUrl100: String // 100x100 album art
    
    private enum CodingKeys: String, CodingKey {
        case trackName, artistName, artworkUrl100 // excludes "id" to get rid of warning
    }
}

struct SearchResult: Decodable {
    let results: [MusicItem]
}

class MusicViewModel: ObservableObject {
    @Published var musicItems: [MusicItem] = [] // empty string @published bc observable
    
    func fetchMusic(searchTerm: String) {
        let formattedTerm = searchTerm.addingPercentEncoding(withAllowedCharacters: .urlQueryAllowed) ?? ""
        let urlString = "https://itunes.apple.com/search?term=\(formattedTerm)&entity=song&limit=200"
        // https://itunes.apple.com/search?term=system%20of%20a%20down&entity=song&limit=200

        
        guard let url = URL(string: urlString) else { return }
        
        URLSession.shared.dataTask(with: url) { data, response, error in
            if let data = data {
                do {
                    let result = try JSONDecoder().decode(SearchResult.self, from: data)
                    DispatchQueue.main.async {
                        self.musicItems = result.results
                    }
                } catch {
                    print("Error Decoding JSON: \(error)")
                }
            }
        }.resume()
    }
    
}

// To Call: 
fetchMusic(searchTerm: "System Of A Down")
```


# Appetizer Sample
```swift
func getAppetizers(
    completed: @escaping (Result<[Appetizer], Error>) -> Void
) {
    URLSession.shared.dataTask(with: someURL) { data, response, error in
        // This runs later, after getAppetizers() has already returned.

        if let error {
            completed(.failure(error))
            return
        }

        // Decode data...

        completed(.success(appetizers))
    }
    .resume()
}
```

Sample no @escaping:
```swift
func performImmediately(completed: () -> Void) {
    completed()
}
```

Sample Data: 
```swift
struct Appetizer: Decodable, Identifiable {
    let id: Int
    let name: String
    let description: String
    let price: Double
    let imageURL: String
    let calories: Int
    let protiein: Int
    let carbs: Int
}

struct AppetizerResponse: Decodable {
    let request: [Appetizer]
}

// Mock Data
struct MockData {
    static let sampleAppetizer = Appetizer(id: 001,
                                           name: "Test Appetizer",
                                           description: "Test Decscription",
                                           price: 10.00,
                                           imageURL: "",
                                           calories: 2000,
                                           protiein: 99,
                                           carbs: 99)
    static let appetizers = [sampleAppetizer, sampleAppetizer, sampleAppetizer, sampleAppetizer]
}

enum APError: Error {
    case invalidURL //
    case invalidResponse  // 404
    case invalidData  // can't parse
    case unableToComplete //
}

//-------------------
NetworkManager
//-------------------

// Singleton
final class NetworkManager {

    static let shared = NetworkManager()
    
    static let baseURL = "https://seanallen-course-backend.herokuapp.com/swiftui-fundamentals/"
    private let appetizerURL = baseURL + "appetizers"
    
    private init() {}
    
    func getAppetizers(completed: @escaping (Result<[Appetizer], APError>) -> Void) {
        // Invalid URL 
        guard let url = URL(string: appetizerURL ) else {
            completed(.failure(.invalidURL))
            return
        }
        let task = URLSession.shared.dataTask(with: URLRequest(url: url)) { data, response, error in
            // Unable to Complete
            guard let _ = error else {
                completed(.failure(.unableToComplete))
                return
            }
            // Invalid Response
            guard let response = response as? HTTPURLResponse, response.statusCode == 200 else {
                completed(.failure(.invalidResponse))
                return
            }
            // Invalid Data
            guard let data = data else {
                completed(.failure(.invalidData))
                return
            }
            // Decoder
            do {
                let decoder = JSONDecoder() 
                let decodedRespose = try decoder.decode(AppetizerResponse.self, from: data)
                completed(.success(decodedRespose.request))
            } catch {
                completed(.failure(APError.invalidData))
            }
        }   
        task.resume()
    }
}



```

Result 
```swift
Result<Success, Failure>
// our custom result: 
Result<[Appetizer], APError>
```

### Refactored Network Manager
```swift
import Foundation

// Singleton
final class NetworkManager {

    static let shared = NetworkManager()
    
    static let baseURL = "https://xxx.execute-api.us-east-1.amazonaws.com/prod/"

    // "http://127.0.0.1:8000/"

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
}
```