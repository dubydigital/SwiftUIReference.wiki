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