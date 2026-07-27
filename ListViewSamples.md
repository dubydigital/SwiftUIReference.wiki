# ListView Samples

Sample of Listview that 
1. Disables ListView 
2. Blurs Navigation 

```
NavigationView { 
                List(viewModel.appetizers, id: \.id) { appetizer in
                    AppetizerListCell(appetizer: appetizer)
                        .onTapGesture {
                            print("tapGesture")
                            isShowingDetail = true
                        }
                }
                .navigationTitle(Text("🍟 Appetizers"))   
                .disabled(isShowingDetail) // <--- Disables ListView             
            }
            .onAppear() {
                viewModel.getAppetizers()
            }
            .blur(radius: isShowingDetail ? 20 : 0)// <--  Adds Blur 
```


## List View with Swipe To Delete: 

```
struct OrderView: View {
    
    @State private var orderItems = MockData.orderItems
    
    var body: some View {
    List {
        ForEach(orderItems) { appetizer in
            AppetizerListCell(appetizer: appetizer)
        }
        .onDelete(perform: { indexSet in
            orderItems.remove(atOffsets: indexSet) // <---  Enables delete
        })
    }
    .listStyle(.plain)
    }
}
```
### Altenatively you can write a function for delete
```
 ...
    
    var body: some View {
    List {
        ForEach(orderItems) { appetizer in
            AppetizerListCell(appetizer: appetizer)  
        }
        .onDelete(perform: deleteItems ) // <--  Alternative delete
    }
    .listStyle(.plain)
    }

    // Alternative function you can pass to .onDelete
    func deleteItems(at offesets: IndexSet) {
        orderItems.remove(atOffsets: offesets)
    }

```


#### Sample Data 

```
struct MockData {
  static let orderItem4 = Appetizer(id: 0004,
                                           name: "Test Appetizer 4",
                                           description: "Test Decscription. Ze best appetizer zer is. Simply the best. Oui",
                                           price: 10.00,
                                           imageURL: "",
                                           calories: 2000,
                                           protein: 99,
                                           carbs: 99)    
    static let orderItems = [orderItem1]
}
```

### Sample to extend the LineSeparator all the way: 
```
List(viewModel.appetizers, id: \.id) { appetizer in
                    AppetizerListCell(appetizer: appetizer)
//                        .listRowSeparator(.hidden)
                        .alignmentGuide(.listRowSeparatorLeading) { dimensions in
                                   dimensions[.leading]
                               }
                        .listRowSeparatorTint(.brandPrimary)
                        .onTapGesture {
                            print("tapGesture")
                            viewModel.isShowingDetail = true
                            viewModel.selectedAppetizer = appetizer
                        }
                }
```