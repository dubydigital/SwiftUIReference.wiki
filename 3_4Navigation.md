# 3.4 Navigation

Navigation controls how users move between screens and how routes are modeled

### NavigationStack
Modern stack-based navigation for pushing and popping screens.
---
# Navigation types
- Data-Driven Navigation API
- NavigationView requires Navigation Sheet 

## Quick Ref
- .sheet sample 
 ``.sheet(isPresented: $isShowingSafariView, content: {											
            SafariView(url: URL(string: framework.urlString) ?? URL(string: "www.apple.com")!)
        })																					
``
- .fullScreenCover
 ``.fullScreenCover(isPresented: $isShowingSafariView, content: {
            SafariView(url: URL(string: framework.urlString) ?? URL(string: "www.apple.com")!)
        })``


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

### Routing
Routing maps app destinations to concrete screens.

```swift
enum Route { case detail(id: UUID) }
```

### Deep linking
Deep linking opens a specific screen from an external URL or notification.

```swift
.onOpenURL { url in handle(url) }
```

### Coordinators
Coordinators centralize navigation decisions outside individual views.

```swift
coordinator.showProfile(userID)
```

---
# NavigationView Sample
Simple View with showing a detail view via sheet(), fullScreenCover() or NavigationLink() 

### MainView
```
import SwiftUI

struct NavigationViewREFView: View {
    @State var isShowingSheet = false
    @State var isShowingFullScreen = false
    
    var body: some View {
        NavigationView {
            ScrollView {
                // Button to show sheet sample
                Button("Show Sheet") {
                    isShowingSheet = true
                }
                .tint(Color.white)
                .padding(10)
                .frame(width: 200, height: 50)
                .background(Color.red)
                .cornerRadius(10)
                
                // Button to show full screen sample
                Button("Show Sheet") {
                    isShowingFullScreen = true
                }
                .padding(10)
                .frame(width: 200, height: 50)
                .overlay(content: {
                    RoundedRectangle(cornerRadius: 10)
                        .stroke(Color.blue, lineWidth: 2)
                })
                                
                // Navigation Link
                NavigationLink("Push View", destination: { Text("Detail View")})
                    .tint(Color.white)
                    .padding(10)
                    .frame(width: 200, height: 50)
                    .background(Color.blue)
                    .cornerRadius(10)
            }
            .navigationTitle("NavigationView Sample")
            // Shows Sheet
            .sheet(isPresented: $isShowingSheet, content: {
                Text("Sheet Shown")
            }) // Shows Full Screen
            .fullScreenCover(isPresented: $isShowingFullScreen, content: {
                FullView(isShowingDetailView: $isShowingFullScreen)
            })
            
        }
    }
}
#Preview {
    NavigationViewREFView()
}

```

### FullView Detail
```
import SwiftUI
struct FullView: View {
    @Binding var isShowingDetailView:Bool    
    var body: some View {
        DismissButtonView(isShowingDetailView: $isShowingDetailView)
            .padding()
        Spacer()
        Text("Full Sheet Veiw")
        Spacer()
    }
}
```

### DismissButtonView
```
import SwiftUI

struct DismissButtonView: View {
    @Binding var isShowingDetailView: Bool
    var body: some View {
        HStack() {
            Spacer()
            Button {
                isShowingDetailView = false
            } label: {
                Image(systemName: "xmark")
                    .foregroundColor(Color(.label))
                    .imageScale(.large)
                    .frame(width: 44, height: 44)
            }
        }
    }
}

#Preview {
    DismissButtonView(isShowingDetailView: Binding.constant(false))
}

```
---
# NavigationSplitView Sample 1

```
import SwiftUI

struct NavSplitRefUIView: View {
    var body: some View {
        NavigationSplitView {
            List {
                NavigationLink("Item 1", destination: MoreDetailView(detail: "Item 1"))
                NavigationLink("Item 2", destination: MoreDetailView(detail: "Item 2"))
            }.navigationTitle("Side bar")
        } detail: {
            Text("Select an item")
        }
    }
}

struct MoreDetailView: View {
    var detail: String
    var body: some View {
        Text("Detail for \(detail)").padding()
    }
}

#Preview {
    NavSplitRefUIView()
}
```

# NavigationSplitView Sample 2

```
import SwiftUI

struct NavSplitAltRefView: View {
    @State private var selectedCategory: String?
    @State private var selectedSubitem: String?

    let categories = ["Category 1", "Category 2"]
    let subitems = ["Subitem A", "Subitem B"]

    var body: some View {
        NavigationSplitView {
            // Sidebar: Displays category list
            List(categories, id: \.self, selection: $selectedCategory) { category in
                Text(category)
            }
            .navigationTitle("Categories")
        } content: {
            // Content: Shows subitems when a category is selected
            if let category = selectedCategory {
                List(subitems, id: \.self, selection: $selectedSubitem) { subitem in
                    Text(subitem)
                }
                .navigationTitle(category)
            } else {
                Text("Select a category")
                    .navigationTitle("Subitems")
            }
        } detail: {
            // Detail: Shows details for the selected subitem
            if let subitem = selectedSubitem {
                Text("Detail for \(subitem)")
                    .navigationTitle(subitem)
            } else {
                Text("Select an item")
                    .navigationTitle("Detail")
            }
        }
    }
}


#Preview {
    NavSplitAltRefView()
}
```
