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