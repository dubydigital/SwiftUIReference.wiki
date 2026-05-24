# Text
- Purpose: Displays plain or styled text.
- Use Case: Ideal for when you need to show text without an associated icon or when you need complete control over text styling.
-  Features:
   - Fully customizable with modifiers like .font(), .foregroundColor(), and .lineLimit().
   - Can display both plain strings and dynamic data (e.g., Text("Hello, World!") or Text("\(count)")).
   - Does not inherently support icons or images alongside the text.

```
VStack {
                Divider().background(Color.white)
                
                //---------------------------------
                // Standard
                Text("Hello, SwiftUI!")
                    .font(.title)
                    .foregroundColor(.blue)
                Divider().background(Color.white)
                
                //---------------------------------
                // Formatting
                Text("SwiftUI is ")
                + Text("awesome").bold().foregroundColor(.red)
                + Text(" and powerful!")
                
                Divider().background(Color.white)
                
                //---------------------------------
                // Multi
                Text("""
            SwiftUI makes UI development faster.
            It's declarative and easy to use.
            """)
                .multilineTextAlignment(.leading)
                
                //---------------------------------
                Divider().background(Color.white)
                // Date
                Text(Date(), style: .date)  // Example output: Jan 31, 2025
            }// VStack
```


# Label
- Purpose: Combines text and an icon (image or symbol) in one view.
- Use Case: Ideal for when you want to display a text with a corresponding icon, such as in a settings menu or action list.
- Key Features:
	- Automatically lays out text and icon (either horizontally or vertically, depending on the context).
	- You can use system SF Symbols or custom images as icons.
	- Provides a convenient API to create accessible and visually consistent labels.

```
VStack {
                    //---------------------------------
                    Divider().background(Color.black)
                    // Basic
                    Label("Settings", systemImage: "gear")
                    
                    //---------------------------------
                    Divider().background(Color.black)
                    Label {
                        Text("Download")
                            .font(.headline)
                            .foregroundColor(.blue)
                    } icon: {
                        Image(systemName: "arrow.down.circle")
                            .foregroundColor(.blue)
                    }
                    
                    //---------------------------------
                    Divider().background(Color.black)
                    Button(action: { print("Tapped") }) {
                        Label("Add to Cart", systemImage: "cart.fill")
                    }
                    
                    //---------------------------------
                    Divider().background(Color.black)
                    
                } // VStack
```