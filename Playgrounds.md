Show Preview in Playgrounds for both UIKit and Swift UI

```swift
import UIKit
import PlaygroundSupport
import SwiftUI

class MyViewController : UIViewController {
    override func loadView() {
        let view = UIView()
        view.backgroundColor = .white
        
        let label = UILabel()
        label.frame = CGRect(x: 150, y: 200, width: 200, height: 20)
        label.text = "Hello World!"
        label.textColor = .black
        
        view.addSubview(label)
        self.view = view
    }
}

struct MySimpleView: View {
    var body: some View {
        ZStack {
            Rectangle().fill(Color.green)
                .edgesIgnoringSafeArea(.all)
            
            VStack {
                Text("My Simple View")
                
                List {
                    ForEach(0..<6, id: \.self) { i in
                        NavigationLink("Go to Detail \(i)", destination: Text("Kimbo \(i)"))
                    }
                }.padding(50)
                    .cornerRadius(20)
            }
        }
    }
    
}

let hostingController = UIHostingController(rootView: MySimpleView())
hostingController.view.frame = CGRect(x: 0, y: 0, width: 400, height: 400)

// Display Preview via Hosting controller
PlaygroundPage.current.liveView = hostingController
PlaygroundPage.current.needsIndefiniteExecution = true

// Present the view controller in the Live View window 
// Uncomment to just preview the simple MyViewController, make sure to comment out 
//PlaygroundPage.current.liveView =  MyViewController() 


import PlaygroundSupport

PlaygroundPage.current.needsIndefiniteExecution = true
PlaygroundPage.current.setLiveView(MyView())


```