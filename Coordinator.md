# Coordinator
UIViewController ->  Coordinator -> SwiftUIView -> ContainerUIView

## SimpleVC: UIViewController
```swift
import Foundation
import UIKit
import SwiftUI

protocol SimpleVCDelegate: AnyObject {
    func didTapButton(value: String)
}

final class SimpleVC: UIViewController {
    let my_v:UIView = UIView()
    let my_btn: UIButton = UIButton(frame: CGRect(x: 50, y: 200, width: 300, height: 50))
    weak var simpleVCDelegate: SimpleVCDelegate?
        
    init(simpleVCDelegate: SimpleVCDelegate?) {
        super.init(nibName: nil, bundle: nil)
        self.simpleVCDelegate = simpleVCDelegate
    }
    
    required init?(coder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
        
    override func viewDidLoad() {
        super.viewDidLoad()
        setupButton()
        setupView()
    }
    
    func setupView() {
        self.my_v.backgroundColor = .green
        my_v.addSubview(my_btn)
        self.view = my_v
    }
    
    func setupButton() {
        my_btn.setTitle("Btn", for: UIControl.State.normal)
        my_btn.layer.cornerRadius = 10
        my_btn.titleLabel?.font = UIFont.preferredFont(forTextStyle: .largeTitle) //UIFont.systemFont(ofSize: 20.0)
        my_btn.backgroundColor = .blue
        my_btn.addTarget(self, action: #selector(btnAction ), for: UIControl.Event.touchUpInside)
    }
    
    @objc private func btnAction() {
        print("Btn Action")
        let dateFormatter = DateFormatter()
        dateFormatter.dateFormat = "dd/MM/yyyy HH:mm:ss" // Day/Month/Year Hour:Minute:Second
        let currentDate = Date()
        let formattedDate = dateFormatter.string(from: currentDate)
        self.simpleVCDelegate?.didTapButton(value:formattedDate )
    }
}

// 1️⃣ Create a SwiftUI Wrapper for the UIKit ViewController
struct ViewControllerPreview: UIViewControllerRepresentable {
    func makeUIViewController(context: Context) -> UIViewController {
        return SimpleVC(simpleVCDelegate: nil) // Replace with your ViewController
    }
    
    func updateUIViewController(_ uiViewController: UIViewController, context: Context) {
        // No updates needed for static previews
    }
}

// 2️⃣ Enable Live Previews in SwiftUI
#Preview {
    ViewControllerPreview()
}
```

## SimpleUIView: View
```swift
import SwiftUI

struct SimpleUIView: UIViewControllerRepresentable {
    @Binding var txtValue:String
    
    func makeUIViewController(context: Context) -> SimpleVC {
        SimpleVC(simpleVCDelegate: context.coordinator)
    }
    
    func updateUIViewController(_ uiViewController: SimpleVC, context: Context) {
        //
    }
    
    func makeCoordinator() -> Coordinator {
        Coordinator(simpleView: self)
    }
    
    final class Coordinator: NSObject, SimpleVCDelegate {
        private let simpleUIView: SimpleUIView
        
        init(simpleView: SimpleUIView) {
            self.simpleUIView = simpleView
        }
        
        func didTapButton(value: String) {
            self.simpleUIView.txtValue = value
        }
    }
}

#Preview {
    SimpleUIView(txtValue: .constant("Sample"))
}

```

## SimpleContainerUIView: View
```swift
import SwiftUI

struct SimpleContainerUIView: View {
    @State var txtValue = "Text Value"
    var body: some View {
        VStack {
            Spacer()
            Text(txtValue)
                .padding()
                .font(.largeTitle)
                .background(Color.gray)
                .cornerRadius(10)
            // .frame(width: .infinity, height: 50, alignment: .center)
            
            SimpleUIView(txtValue: $txtValue)
                .cornerRadius(10)
                .padding()
//                .edgesIgnoringSafeArea(.all)
        }
    }
}

#Preview {
    SimpleContainerUIView()
}

```

