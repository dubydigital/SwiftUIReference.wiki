# Simple Alert View

```
struct SimpleAlertRefView: View {
    @State private var isShowingAlert = false
    
    var body: some View {
        NavigationView {
            Button {
                isShowingAlert = true
            } label: {
                Text("Show Alert")
                    .frame(width: .infinity, height: 60, alignment: .center)
                    .padding()
                    .font(.largeTitle)
                    .foregroundColor(.white)
                    .background(.blue)
                    .cornerRadius(10)
            }
        }
        .navigationTitle("Simple Alert Sample")
        .alert( isPresented: $isShowingAlert, content: {
            //
            Alert(title: Text("Simple Alert Title"),
                  message: Text("Simple Alert message"),
                  dismissButton: .default(Text("OK")) )
        })
    }    
}


#Preview {
    SimpleAlertRefView()
}

```
