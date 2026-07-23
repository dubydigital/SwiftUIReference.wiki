# Views

### View Sample 
```
struct AppetizerDetailView: View {
    let appetizer: Appetizer
    
    var body: some View {
        VStack {
            Image("sample_img")
                .resizable()
                .aspectRatio(contentMode: .fill)
                .frame(width:300, height: 225)            
            VStack {
                // Title
                Text(appetizer.name)
                    .font(.title2)
                    .fontWeight(.semibold)
                // Description
                Text(appetizer.description)
                    .multilineTextAlignment(.center)
                    .font(.body)
                    .padding()
                // Calories
                HStack(spacing: 40) {
                    VStack(spacing: 5){
                        Text("Calories")
                            .bold()
                            .font(.caption)
                        Text("\(appetizer.calories)" )
                            .foregroundColor(.secondary)
                            .fontWeight(.semibold)
                            .italic()
                    }
                    VStack(spacing: 5){
                        Text("Carbs")
                            .bold()
                            .font(.caption)
                        Text("\(appetizer.carbs)" )
                            .foregroundColor(.secondary)
                            .fontWeight(.semibold)
                            .italic()
                    }
                    VStack(spacing: 5){
                        Text("Protien")
                            .bold()
                            .font(.caption)
                        Text("\(appetizer.protein)" )
                            .foregroundColor(.secondary)
                            .fontWeight(.semibold)
                            .italic()
                    }
                }
            }
            Spacer()
        }
        .frame(width: 300, height: 525)
        .background(Color(.systemBackground))
        .cornerRadius(12)
        .shadow(radius: 40)        
    }
}
```

 

