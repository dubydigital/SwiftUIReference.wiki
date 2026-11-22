# Peviews

### Tab Bar
Sample: 
```swift
struct AppetizerTabView: View {
    
    var body: some View {
        TabView {
             AppetizerListView()
                .tabItem {
                    Image(systemName: "house")
                    Text("Home")
                }
            AccountView()
                .tabItem {
                    Image(systemName: "person")
                    Text("Account")
                }
            OrderView()
                .tabItem {
                    Image(systemName: "bag")
                    Text("Order")
                }
            
        }
    }
}
```

### Navigation Views 
