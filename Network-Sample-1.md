# Network Sample 1
Sample calling itunes url

## Our Model
```
import Foundation
import SwiftUI

struct MusicItem: Identifiable, Decodable {
    let id = UUID()
    let trackId: Int
    let trackName: String
    let artistName: String
    let artworkUrl100: String // 100x100 album art URL
    
    private enum CodingKeys: String, CodingKey {
        case trackId, trackName, artistName, artworkUrl100    }
    
}

struct SearchResult: Decodable {
    let results: [MusicItem]
}


class MusicViewModel: ObservableObject {
    @Published var musicItems: [MusicItem] = []
    
    func fetchMusic(searchTerm: String ){
        let formattedTerm = searchTerm.addingPercentEncoding(withAllowedCharacters: .urlQueryAllowed) ?? ""
        let urlString = "https://itunes.apple.com/search?term=\(formattedTerm)&entity=song&limit=200"
        
        guard let url = URL(string: urlString) else { return }
        
        URLSession.shared.dataTask(with:url ) { data, response, error in
            if let data = data {
                do {
                    let result = try JSONDecoder().decode(SearchResult.self, from: data)
                    DispatchQueue.main.async(execute:  {
                        self.musicItems = result.results
                    })
                } catch {
                    print("error decoding JSON: \(error)")
                }
                
            }
            
        }.resume()
        
    }
}
```


## Our View
```
import SwiftUI
import Foundation

struct MusicListView: View {
    @StateObject private var viewModel = MusicViewModel()
    @State private var searchTerm = "System of A  Down"

    var body: some View {
        NavigationView {
            VStack {
                                                                        
                // Search Bar
                TextField("Search Music", text: $searchTerm, onCommit: {
                    viewModel.fetchMusic(searchTerm: searchTerm)
                })
                .textFieldStyle(RoundedBorderTextFieldStyle())
                .cornerRadius(10)
                .padding()
                
                // List of Music Items
                List(viewModel.musicItems) { item in
                    HStack {
                        // Album Artwork
                        AsyncImage(url: URL(string: item.artworkUrl100)) { image in
                            image
                                .resizable()
                                .aspectRatio(contentMode: .fit)
                                .frame(width: 50, height: 50)
                        } placeholder: {
                            ProgressView()
                        }

                        // Track Details
                        VStack(alignment: .leading) {
                            Text(item.trackName)
                                .font(.headline)
                                .lineLimit(1)
                            Text(item.artistName)
                                .font(.subheadline)
                                .foregroundColor(.secondary)
                        }
                    }
                    .padding(.vertical, 5)
                }
                .listStyle(PlainListStyle())
            }
            .navigationTitle("iTunes Music")
            .onAppear {
                viewModel.fetchMusic(searchTerm: searchTerm)
            }
        }
    }
}

#Preview {
    MusicListView()
}
```
