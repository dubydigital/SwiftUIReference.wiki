# Tab View Samples

```
TabView {
            AppetizersListView()
                .tabItem {
                    Image(systemName: "house")
                    Text("Home")
            }
            
            AppetizersAccountView()
                .tabItem {
                    Image(systemName: "person")
                    Text("Account")
            }
            
            AppetizersOrderView()
                .tabItem {
                    Image(systemName: "bag")
                    Text("Order")
            }
                        
        }
```