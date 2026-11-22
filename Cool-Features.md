# Cool Features


## Using Link to Safari
```swift
 VStack {
        Link(destination: URL(string: viewModel.framework.urlString) ?? URL(string: "www.apple.com")! ) {
            AFButton(title: "Learn More")
        }
    }
```
alternative: 
```swift
@State var isShowingSafariView = false
... 
 VStack {
            Button {
                 isShowingSafariView = true
            } label: {
                AFButton(title: "Learn More")
            }
    }
    .sheet(isPresented: $viewModel.isShowingSafariView, content: {
            SafariView(url: URL(string: viewModel.framework.urlString) ?? URL(string: "www.apple.com")!)
        })
        // can use .sheet or .fullScreenCover
```

## Automatic Grammar Agreement 
- available for some languages

```swift
Text("^[\(count) Person](inflect: true)").padding()
```

### Sample Usecase: 
```swift
import SwiftUI

struct AutomaticGrammarAgreementRefView: View {
    @State private var count = 1
    
    var body: some View {
        VStack {
            HStack {
                Button("+ Add") {count += 1}.padding()
                Button("- Remove") {count -= 1}.padding()
            }
//            Text("\(count) Person").padding()
            // AutomaticGrammarAgreement
            Text("^[\(count) Person](inflect: true)").padding()
        }
    }
}

#Preview {
    AutomaticGrammarAgreementRefView()
}

```