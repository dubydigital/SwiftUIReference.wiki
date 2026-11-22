# App Life Cycle 


```swift
@main // acts as main entry point to your program. 

struct AppetizersApp: App { // Conforms to App, 'The type of scene representing the content of the app' 
    var body: some Scene {
        WindowGroup {. // <-- Container
            AppetizerTabView() // <---  View we want to display
        }
    }
}

```

- Scene allows you to have multiple scenes 
- Body: of an App returns a scene (window of app)
- Body: is a SceneBuilder
- Windowgroup: scene that presents a group of identical structured windows <br>
Use as a container for a view hierarchy prsented by your app. 