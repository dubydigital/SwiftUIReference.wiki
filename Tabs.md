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

--- 

```
✅ 1. Create a Shared AppState (EnvironmentObject)
This gives global access to your tab index and navigation stack resets.

swift
Copy
Edit
class AppState: ObservableObject {
    @Published var selectedTab: Int = 0
    @Published var homeNavigationPath = NavigationPath()
    @Published var settingsNavigationPath = NavigationPath()
}

✅ 2. Use It in Your Root View
Attach the environment object and connect it to your TabView and NavigationStacks:


struct ContentView: View {
    @StateObject private var appState = AppState()
    
    var body: some View {
        TabView(selection: $appState.selectedTab) {
            NavigationStack(path: $appState.homeNavigationPath) {
                HomeView()
            }
            .tabItem { Label("Home", systemImage: "house") }
            .tag(0)

            NavigationStack(path: $appState.settingsNavigationPath) {
                SettingsView()
            }
            .tabItem { Label("Settings", systemImage: "gear") }
            .tag(1)
        }
        .environmentObject(appState)
    }
}
✅ 3. Access AppState in Nested Views
Now in any nested view, you can:

Change the tab
Pop to root

struct NestedSettingsView: View {
    @EnvironmentObject var appState: AppState

    var body: some View {
        VStack {
            Text("Nested Settings")
            Button("Go to Home Tab and Reset Navigation") {
                appState.selectedTab = 0
                appState.homeNavigationPath.removeLast(appState.homeNavigationPath.count)
            }
        }
    }
}

```

> 📝 Notes: NavigationPath is preferred over NavigationStack with classic NavigationLink, as it's easier to manipulate programmatically. If you support older iOS versions (prior to iOS 16), you'll need a different pattern using NavigationView and perhaps custom pop-to-root helpers.













