```
VStack {
            if viewModel.isSignedIn, !viewModel.currentUserId.isEmpty {
                // signed in
                accountView
                    .transition(.move(edge: .trailing))
            } else {
                LoginView()
                    .transition(.move(edge: .leading))
            }
        }
        .animation(.easeInOut(duration: 0.2), value: viewModel.isSignedIn)
```