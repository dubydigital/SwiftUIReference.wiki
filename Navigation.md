# Navigation types
- Data-Driven Navigation API
- NavigationView requires Navigation Sheet 

## NavigationStack uses NavigationDestination(for: Hashable.Protocol.. )
```
@State private var path: [String] = []
var body: some View {
        NavigationStack(path: $path) {VStack {
           Button("Go To Page 1"){
              path.append("Page 2")
           }
        }
        .navigationDestination(for: String.self) { value in
           Text("You are on \(value)")        
        }
}
```

