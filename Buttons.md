# Buttons

### Button Sample
```swift
 // Button
            Button {
                print("tapped")
            } label: {
                
                Text("$\(appetizer.price, specifier: "%.2f") - Add to Order")
                    .font(.title3)
                    .fontWeight(.semibold)
                    .frame(width: 260, height: 50)
                    .foregroundColor(.white)
                    .background(Color(.brandPrimary))
                    .cornerRadius(10)
                    
            }
            .padding(.bottom,30)
```