# Loops Recursive


## Loop Through Dictionary
```swift
// Defining a dictionary with country codes and country names
var countryCodes: [String: String] = [
    "US": "United States",
    "JP": "Japan",
    "FR": "France",
    "IN": "India"
]

for val in myDict {
    print("val \(val.key)")
}


// Iterating over the dictionary
for (code, name) in countryCodes {
    print("\(code): \(name)")
}



```

## Loop Through Array
```swift
for val in myArray {
    //print(val)
}
```

## Loop through 100 and display random values 100 times
```swift
for i in 0...10 {
    //print("\(i). \(displayRandomValue())")
}
// Output 0 -> 10

for i in 1...10 {
    //print("\(i). \(displayRandomValue())")
}
// Output 1 -> 10

for i in 1..<10 {
    //print("\(i). \(displayRandomValue())")
}
// Output 1 -> 9

for i in 0..<10 {
    //print("\(i). \(displayRandomValue())")
}
// Output 0 -> 9

let sampleArr = [1,2,3,4,5,6,7,8,9,10]
for i in 0..<(sampleArr.count) {
    //print("\(i). \(displayRandomValue())")
}
// Output 0 -> 9

```
## Basic Dictionary
```swift
let myDict:NSDictionary =  ["Nepal": "Kathmandu", "Italy": "Rome", "England": "London"]
print(myDict)
```


## Enumeration sample:
```swift
enum StudentCustomEnum {
    case languageCase
    case emojiCase
    case flagCase
}

// Can be used as: 
switch value {
    case .languageCase:
        // do something

    case .emojiCase:
        // do something
    
    case .flagCase:
        // do something
}
    
```





## 1. Standard SwiftUI Loops (ForEach)
To loop in SwiftUI, the collection elements must either conform to Identifiable or be given a unique identifier keypath (typically \.self).

```swift
import SwiftUI

// 1. Core Data Model conforming to Identifiable
struct Item: Identifiable {
    let id = UUID()
    let name: String
    let icon: String
}

struct LoopExampleView: View {
    // Sample static array
    let items = [
        Item(name: "Home", icon: "house"),
        Item(name: "Profile", icon: "person"),
        Item(name: "Settings", icon: "gear")
    ]
    
    var body: some View {
        VStack(spacing: 20) {
            // A. Looping through a range
            Text("Range Loop:")
                .font(.headline)
            ForEach(0..<3) { index in
                Text("Row index: \(index)")
            }
            
            Divider()
            
            // B. Looping through Identifiable data structures
            Text("Data Structure Loop:")
                .font(.headline)
            List(items) { item in
                Label(item.name, systemImage: item.icon)
            }
        }
        .padding()
    }
}
```

## 2. Nested Loops (Creating a Grid/Matrix Layout)
When nesting loops, ensure that identifiers at each layer do not conflict. If you're building a matrix, referencing row and column index numbers is a straightforward approach.
```swift
struct MatrixLoopView: View {
    let rows = 4
    let columns = 4
    
    var body: some View {
        VStack(spacing: 8) {
            Text("Nested Multi-Loop Grid")
                .font(.headline)
            
            ForEach(0..<rows, id: \.self) { row in
                HStack(spacing: 8) {
                    ForEach(0..<columns, id: \.self) { column in
                        Text("R\(row)C\(column)")
                            .font(.caption)
                            .frame(width: 55, height: 55)
                            .background(Color.blue.opacity(Double(row + column) * 0.12 + 0.1))
                            .foregroundColor(.white)
                            .cornerRadius(8)
                    }
                }
            }
        }
        .padding()
    }
}
```

## 3. Native Recursive Collections (OutlineGroup)
For multi-level or file-system-style data schemas, SwiftUI includes a dedicated OutlineGroup component designed to render recursive collections on demand.
```swift
// 1. Recursive Data Structure
struct FileNode: Identifiable {
    let id = UUID()
    let name: String
    var children: [FileNode]? // Optional children of the exact same type
}

struct RecursiveOutlineView: View {
    // Sample tree-structured data
    let fileSystem = FileNode(name: "Root", children: [
        FileNode(name: "Documents", children: [
            FileNode(name: "Resume.pdf"),
            FileNode(name: "Taxes.xlsx")
        ]),
        FileNode(name: "Pictures", children: [
            FileNode(name: "Vacation.jpg"),
            FileNode(name: "Family.png")
        ]),
        FileNode(name: "Config.json")
    ])
    
    var body: some View {
        List {
            // OutlineGroup inspects the children keypath recursively
            OutlineGroup(fileSystem, children: \.children) { node in
                Label(
                    node.name,
                    systemImage: node.children == nil ? "doc" : "folder"
                )
            }
        }
    }
}
```

## 4. Custom Visual Recursion (Fractals / Nested Subviews)
If you need programmatic views that visually embed deeper layers inside themselves (like structural view layouts, comment threads, or graphics), a custom subview can cleanly call itself recursively.
Note: Always remember a base case limit (such as a maximum depth check) to prevent stack overflows or infinite rendering cycles.

```swift
struct VisualRecursiveView: View {
    var body: some View {
        VStack {
            Text("Custom Recursive Layout Box")
                .font(.headline)
                .padding(.bottom)
            
            // Initiate recursion at depth 0
            NestedBox(currentDepth: 0, maxDepth: 5)
                .frame(width: 250, height: 250)
        }
    }
}

struct NestedBox: View {
    let currentDepth: Int
    let maxDepth: Int
    
    var body: some View {
        ZStack {
            // Visual element representing this level
            RoundedRectangle(cornerRadius: 12)
                .stroke(Color.indigo, lineWidth: 2)
                .background(Color.indigo.opacity(0.05))
            
            Text("Depth: \(currentDepth)")
                .font(.caption)
                .foregroundColor(.indigo)
            
            // Base Case Condition Check
            if currentDepth < maxDepth {
                // Call itself recursively while stepping down the scale
                NestedBox(currentDepth: currentDepth + 1, maxDepth: maxDepth)
                    .padding(20) // Inset the next nested element
            }
        }
    }
}

````