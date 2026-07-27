# Tabs

Tabs sample

```
import SwiftUI
struct AppetizerTabView: View {
    var body: some View {
        TabView {
             AppetizerListView()
                .tabItem {
                    Label("Home", systemImage: "house")
                    
                    // Alternative label: 
                    // Image(systemName: "house")
                    // Text("Home")
                }
            AccountView()
                .tabItem {
                    Label("Account", systemImage: "person")
                }
            OrderView()
                .tabItem {
                    Label("Order", systemImage: "bag")
                }
        }
        .accentColor(.bPrimary)
    }
}

#Preview {
    AppetizerTabView()
}

```