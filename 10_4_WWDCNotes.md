# WWDC 2026Notes

WWDC notes capture new APIs, migration paths, and important platform changes.

## Sample Topics

### New APIs
Recently introduced frameworks, modifiers, or language features.
```swift
// Example: @Observable model types
```

### On Device Models vs Private Server Models
asdf

### Evaluations Frameworks
-  Measures quality of your intelegent features
- can't rely on unit test for results with LLMs
- Measure intelegent features that's more robust. 
    - How often does my app produce unexpected results?
    - How often does the agent take an unexpected path? 
    - Under what cirucumstances does the feature prodcue unsafe results?
- Evaluations 
    - 
- Evaluation Driven Development 


https://developer.apple.com/videos/play/wwdc2026/298/


### Models
- Use custom models like hugging face to generate images etc.
- Foundation Models ideal for: content extraction, generation, image input, 
- PyTorch can export CoreAI
- Try using instrument to see how much memory can be used for llm keep models below 2 gb
- quantize? 

### Instruments
- Roundtrip latency 
- Token bugets 
 
### Agentic Experiece with Dynamic Profile 




# Foundations
https://developer.apple.com/videos/play/wwdc2026/339/

#### Core AI
- Core AI allows local ai integrations

#### MLX
- MLX allows custom llms from hugging face
    - Package your model
        - Use Swift package manager         
    - Implement the protocol (bridge between model & Foundation)
        - Language Model 
        - Executors keyed by configuration         -
            - Transcript Entries 
            - Executor converts transcripts for inference can understand
        - You can also manage state i.e. cached 

    - Handle authentication
    - Add customization

#### Claude Gemini
- Will come with their own packages
- 


# Agentic 
https://developer.apple.com/videos/play/wwdc2026/242/

#### Dynamic Profiles 
- Dynamic profiles enable context engineering, define model bounderies 
- Dynamic profiles allow you to switch models within your session 
    - build agents or skills 
    - Profiles are made of: Instructions, Tools, a model and options.
    - i.e. Stage of the app: Brainstorming - Planning - Reviewing 
        - Each one can be an agent 
        - Create Orchestrator to orchestrate between agents or stages: 
    - Dynamic Instructions: group instructions and tools (reusable) i.e. (OrigamiExperst)
```
struct CraftProfile: LanguageModelSession,.DynamicProfile {
    var orchestrator: CraftOrchestrator 
    var body: some DynamicProfile {
        switch orhestrator.mode {
            case .brainstorming:
                Profile { BrainstormFacilitator(orchestrator: orchestrator  \)}
                    .model(orchestrator.pccLanguageModel)
                    .temperature(1)
            case .planning: 
                Profile {TutorialAuthor(orchestrator: orchestrator)} 
                    .model(orchestrator.pccLanguageModel)
                    .reasoningLevel(.deep)
            case .reviewing:
                Profile {CraftCoach() }
                    .model(orchestrator.systemLanguageModel)     
                    // Can apply trimming, can also be reused be custom Modifier 
                    .historyTransform { history in 
                        // UPdate the history for your profile 
                        guard let latestResponseIndex = lastResponseEntryIndex(history) else {
                            return history 
                        }
                        let filteredHistory = history[0..<latestResponseIndex].filter { entry in
                            isTooCallsOrTooOutput(entry)
                        }
                        return filteredHistrory + history[latestResponseIndex...]
                    }
        }
    }
}
```

#### Custom Modifier 
struct DroppingToolCallsProfileModifier: LanguageModelSession.
```
struct DynamicProfileModifier {
    func body(content: Content) -> some DynamicProfile {
        content
            .historyTransform { history in 
                guard let latestResponseIndex = lastResponseEntryIndex(history) else {
                    return history
                }    
                let filteredHistory = history[0..<latestResponseIndex].filter { entry in 
                    isTooCallsOrToolOutput(entry)
                }
                return filteredHistory + history[latestResponseIndex...]
            }
    }
}

// 
extension LanguageModelSession.DynamicProfile {
    func droppingCompletedToolCalls() -> some DynamicProfile {
        self.modifier(DroppingToolCallsProfileModifier())
    }
}


// use example:
...  case .reviewing:
                Profile {CraftCoach() }
                    .model(orchestrator.systemLanguageModel)   
                    .dropingCompletedToolCalls()


```

        
#### History Summaries 
- Good to update UI
- Update profile State

i.e. OnResponseModifier 


#### Session Properties 
- Share state between tools and profiles
- Read and write to session history 
- Store customstate with the session 


```
// Declaration
extension SessionPropertyValues {
    @SessionPropertyEntry var summary: String? 
}

// i.e. 
struct CraftProfile: LanguageModelSession,.DynamicProfile {
    @SessionProperty(\.history) var history 
    @SessionProperty(\.summary) var summary 
    var orchestrator: CraftOrchestrator 
    var body: some DynamicProfile {
        switch orchestrator.mode  {
            case .planning: 
                Profile {
                    TutorialAuthor(orchestrator: orchestrator)
                    if let summary {
                        Instructions { "Summary: \(summary)" }                       
                    }
                }
                .onResponse {
                    if history.count > 50, let responseIndex = lastResponse(history.prefix(40)) {
                        summary = try await summarize(history[0..<responseIndex])
                        history = history[responseIndex...]
                    }
                }
        }
    }
}
```

#### Agent Orchestration 
Patterns
- Baton-pass : Collaboration 
- Phone-a-friend : Consultation 

```
// Baton Pass Pattern: 
// 
* All history visible to both profiles 
* Reeviever provides response 

struct CraftProfile: LanguageModelSession.DynamicProfile {
    var orchestrator: CraftOrchestrator
    var body: some DynamicProfile {
        switch orchestrator.mode {
            case .brainstorm: 
                Profile {
                    BrainstormInstructions()
                    BattonPassTool()
                }
                .onToolCall { orchestrator.mode = .tutorial  }
                .model(orchestrator.serverModel)
            case .tutorial 
                Profile {
                    TutorialInstructions()
                    BatonPassToolI()
                }
                .onToolCall { orchestrator.mode = .brainstorm }
                .model(orchestrator.systemModel)
            }
    }
}
```
```
// Phone A Friend Pattern: 
// * Transcript from each profile ISOLATED (Not shared)
// * Parent Profile always responsible for providing answer 

// * Contrast with Baton Pass 
// Also rely on tool calling 

struct CraftProfile: LanguageModelSession.DynamicProfile {
    var body: some DynamicProfile {
        Profile {
            BrainstormInstructions()
            PhoneFriendTool(
                name: "generate_title",
                description: "Generate a creative project tile", 
                profile: TitledProfile()
            )
        }
    }
}

struct PhoneFriendTool<P: LanghuageModelSession.DynamicProfile>: Tool {
    ...
    func call(arcuments: GeneratedContent) async throws -> String {
        let session = LanguageModelSession(profile: profile() )
        let response = try await session.respond(to:arguments )
        return response.content // short lived session

    }
}

// Pass tool calling mode as a profile modifier 
struct OrigamiExpert: LanguageModelSession.DynamicProfile {
    var body: some LanguageModelSession.DynamicProfile {
        Profile {
            Instructions("You are an origami expert" )
            QueryOrigamiDatabaseTool()
            ShowDirectionsTool()
        }
        .toolCallingMode(.required)
    }
}

// Pass tool calling mode as a genration option
let response = try await session.respond(
    to: "Write out the instructions for folding a paper crane." , 
    options: GenerationOptions(toolCallingMode: .required)
)

```


#### Important: When Tool calling is Required, it is in a While LOOP
```
// Escaping a tool call loop
struct OrigamiExpert: LeanguageModelSession.DynamicProfile {
    let state: OrigamiAppState

    var body: some LanguageModelSession.DynamicProfile {
    Profile {
        Instructions("Answer questions about how to fold origami" )
        QueryOrigamiDatabseTool()
    }
    .toolCallingMode(state.queriedDatabase ? .disallowed : .required)
    .onToolCall { state.queriedDatabase = true }
    }
}


// Define a tool that throws an Error: 
actor FinalAnswerTool: Tool {
    let name = "give_final_answer"
    let description = "Provide a final answer after all work is complete" 
    var output: String? 

    @Generable struct Arguments {
        var answer: String
    }
    func call(arguments: Arguments) async throws -> Never {
        output = arguments.answer 
        throw CancellationError()
    }
}

```

####  Transcript Behavior
```
struct OrigamiExpert: LanguageeModelSession.DynamicProfile {
    let state: OrigamiAppState
    var body: some LanguageModelSession.DynamicProfile {
        Profile {
            Instructions("Answer questions about how to fold origami")
            QueryOrigamiDatabaseTool()
        }
        .transcriptErrorHandlingPolicy(.preserveTranscript)
    }
}


```



#### Skills type  | Tool Calling Mode 

```
// Tool Calling mode 
public struct ToolCallingMode: Sendable {
    static let allowed: ToolCallingMode  // Default 
    static let disallwoed: ToolCallingMode // Prevents model from calling tool
    static let required: ToolCallingMode  // Agentic 
}

// Pass tool calling mode as  a profile modfier 
struct OrigamiExpert: LanguageModelSession.DynamicProfile {
    var body: some LanguageModelSession.DynamicProfile {
        Profile {
            Instructions("You are an origami expert")
            QueryOrigamiDatabaseTool()
            ShowDirectionsTool()
        }
        .toolCallingMode(.required)
    }
}
```

--- 
### What's new Foundations
https://developer.apple.com/videos/play/wwdc2026/241/ <br>
Explore what's new in the Foundation Models framework. Learn how to access Private Cloud Compute, integrate third-party and open source models, and work with vision capabilities. Discover context management APIs, built-in semantic search, and powerful primitives for creating agentic experiences in your apps.

- Faoundation Framework utilities
- Dynamic Profiles
- Evaluations Framework (integration with Foundation Framework)

- Model updates
    - better logic and tool calling 
    - Cotext size and token counting
    - Improved guardrails
    - Vision capabilities 

- System Tools
    - Vision 2 native tools: BarcodeReaderTool, OCRTool (read text on images)
    - SpotlightSearchTool: Retrieval-Augmented Generation 

- Dynamic profiles| build agentic experiences 
    - Declarative API
    ```
    struct CraftProfile: LanguageModelSession.DynamicProfile {
        var body: some DynmaicProfile {
            switch states.mode { 
                case .craftAnalysis: 
                    Profile {
                        Instructions {
                            """
                            You are an expert craftig assistant. \ Record craft profject image analyses | using the recordImageAnalysis tool
                            """
                        }
                        RecordImageAnalysisTool()
                    }
                case .brainstorm:
                    Profile {
                        Instructions {...}
                        BrainstromRecordTool()
                    }
                        .model(states.privateCloudCompute)
                        .reasoningLevel(.deep)
            }            
        }
    }
    ```
- Evaluations
    - Measures quality of inteligence framework 
    - Prompt hill climbing 

- Tooling  
    - FMCLI can access ondevice model and PCC from terminal via fm <command>
    - fm shell scripts can even summarize documents, describe information or generate content
    - i.e. renaming image file name based on picture: 
        ```
        $ fm respond  \ 
        --image IMG_1234.jpg \
        --schema "$(fm schema object --name FileRename --string name)" \
        | jq .name | xargs -I {} mv IMG_1234.jpeg ().jpeg
        ```
    - Ideal for Python as well: 
    ```
    # Foundation Models SDK for Python
    import apple_fm_sdk as fm
    model = fm.SystemLanguageModel()
    
    # Check the model's availability
    is_available, reason = model.is_available()

    if is_available: 
        # Create a session 
        session = fm.LanguageModelSession(model=model)

        # Generate a response
        response = await session.respond(prompt="Hello!")
        print(response)
    ```
    - Checkout: Superchargescripting Integrate with Python 

- Open Source | utilities package
    - Foundation Models framework utilities 
    - transcript management | skill integration | chat completions language model
    - [MLX] [Foundation Models] [Core AI] * Claude * Gemini

--- 
### Deprecations
Older APIs that Apple recommends replacing.



### Migration strategies
Steps for moving from old APIs to modern alternatives.

```swift
// Replace ObservableObject + @Published with @Observable gradually
```
### Complications
- Local models to use for xcode might be tricky with tocken setup