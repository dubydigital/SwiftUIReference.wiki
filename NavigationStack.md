# NavigationStack Sample 1
```
import SwiftUI
import Foundation

struct NavigationStackRefUIView: View {
    
    var body: some View {
        NavigationStack {
            Text("Main Content")
//                .navigationTitle("Home")
                .toolbar {
                    ToolbarItem(placement: .navigationBarTrailing) {
                        NavigationLink(destination: ProfileView()) {
                            Label("Profile", systemImage: "person.crop.circle")
                        }
                    }
                    ToolbarItem(placement: .navigationBarLeading) {
                        NavigationLink(destination: ProfileView()) {
                            Label("Profile", systemImage: "person.crop.square")
                        }
                    }
                }
            
            List {
                ForEach(0..<6, id: \.self) { i in
                    NavigationLink("Go to Detail \(i)", destination: ProfileView())
                }
                ForEach(6...10, id: \.self) { i in
                    NavigationLink("Go to Detail \(i)", destination: ProfileView())
                }
                
            }
            
        }
    }
}

struct ProfileView: View {
    var body: some View {
        Text("Profile Page")
            .navigationTitle("Profile")
            .toolbar {
                ToolbarItem(placement: .navigationBarTrailing) {
                    NavigationLink(destination: ProfileView()) {
                        Label("Profile", systemImage: "person.crop.circle")
                    }
                }
            }
    }
}

#Preview {
    NavigationStackRefUIView()
}
```

# NavigationStack Sample 2
```
import SwiftUI

struct NavStackRefUIView: View {
    @State private var path: [String] = []
    
    var body: some View {
        
        NavigationStack(path: $path) {
            
            VStack {
                // Button
                Button("Go to Page 1") {
                    path.append("Page 1")
                }.padding()
                // Button
                Button("Go to Page 2") {
                    path.append("Page 2")
                }.padding()
                
                // List
                List {
                    NavigationLink("Go to Detail", destination: DetailView())
                }
            }
            .navigationTitle("Home")
            .navigationDestination(for: String.self) { value in
                Text("You are on \(value)")
                
//                if value == "Page 1" {
//                    PageOneView()
//                } else if value == "Page 2" {
//                    PageTwoView()
//                }
                
            }
        }
    }
}

struct PageOneView: View {
    var body: some View {
        VStack {
            Text("Welcome to Page 1")
                .font(.largeTitle)
        }
        .navigationTitle("Page 1")
    }
}

struct PageTwoView: View {
    var body: some View {
        VStack {
            Text("Welcome to Page 2")
                .font(.largeTitle)
        }
        .navigationTitle("Page 2")
    }
}

struct DetailView: View {
    var body: some View {
        Text("Detail View")
            .navigationTitle("Detail")
    }
}

#Preview {
    NavStackRefUIView()
}
```