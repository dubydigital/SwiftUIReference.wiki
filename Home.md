# Welcome

# iOS Development Knowledge Base

---

# 1. Swift Language Fundamentals

> The most important long-term category.

## 1.1 Syntax & Basics

- Variables (`var`, `let`)
- Types
- Type inference
- Operators
- Control flow
- Functions
- Closures
- Optionals
- Error handling

---

## 1.2 Value vs Reference Semantics

- Structs
- Classes
- Copy behavior
- Mutability
- Identity vs equality

---

## 1.3 Memory Management

- ARC
- Strong / weak / unowned
- Retain cycles
- Closure capture lists

---

## 1.4 Protocol-Oriented Programming

- Protocols
- Extensions
- Associated types
- Protocol composition
- Default implementations

---

## 1.5 Generics

- Generic functions
- Generic types
- Constraints
- `where` clauses

---

## 1.6 Functional Concepts

- `map`
- `compactMap`
- `flatMap`
- `reduce`
- Immutability
- Chaining transformations

---

## 1.7 Concurrency

- `async/await`
- Tasks
- Actors
- `MainActor`
- Structured concurrency
- Cancellation

---

## 1.8 Swift Type System

- Existentials
- Opaque types (`some`)
- `any`
- Type erasure
- Result builders

---

# 2. Core iOS Foundations

> Concepts that apply whether using SwiftUI or UIKit.

## 2.1 App Lifecycle

- Scene lifecycle
- App states
- Background execution
- State restoration

---

## 2.2 Threading & Main Thread

- UI thread rules
- Background work
- Task scheduling

---

## 2.3 Persistence

- UserDefaults
- FileManager
- Keychain
- Core Data
- SwiftData
- SQLite basics

---

## 2.4 Networking

- URLSession
- REST
- JSON
- Codable
- Authentication
- Retry logic
- Caching

---

## 2.5 Dependency Injection

- Constructor injection
- Environment injection
- Service containers

---

## 2.6 Notifications & Communication

- Delegates
- Combine
- AsyncSequence
- NotificationCenter
- Closures

---

## 2.7 Security

- Keychain
- App Transport Security
- Secure Enclave
- Biometrics
- Certificate pinning

---

# 3. SwiftUI Foundations

> Separate “how SwiftUI works” from “specific views.”

## 3.1 SwiftUI Mental Model

- Declarative UI
- State drives rendering
- Diffing
- Identity
- View lifecycle

---

## 3.2 State Management

- `@State`
- `@Binding`
- `@ObservedObject`
- `@StateObject`
- `@EnvironmentObject`
- `@Observable`
- Data flow patterns

---

## 3.3 Layout System

- VStack / HStack / ZStack
- Spacer
- Frames
- Alignment
- GeometryReader
- Preference keys
- Custom layouts

### Lazy Containers

- LazyVStack
- LazyHStack
- LazyVGrid
- LazyHGrid

---

## 3.4 Navigation

- NavigationStack
- Routing
- Deep linking
- Coordinators

---

## 3.5 Lists & Data Rendering

- ForEach
- Lazy stacks
- Diffing
- Performance
- Cell identity

---

## 3.6 Animations

- Implicit animations
- Explicit animations
- Transitions
- Matched geometry

---

## 3.7 Interoperability

- UIKit bridging
- UIViewRepresentable
- UIViewControllerRepresentable

---

## 3.8 Performance

- Rendering costs
- Body recalculation
- Instruments
- Memory usage
- Lazy loading

---

# 4. Architecture

> Critical for professional iOS engineering.

## 4.1 Design Patterns

- MVC
- MVVM
- Coordinator
- Redux / TCA
- Clean Architecture

---

## 4.2 Feature Organization

- Modularization
- Feature folders
- Shared components

---

## 4.3 State Architecture

- Single source of truth
- Unidirectional data flow
- Reactive systems

---

## 4.4 Dependency Management

- Swift Package Manager
- Internal packages
- DI containers

---

# 5. Data Layer

## 5.1 API Layer

- Request building
- Middleware
- Error handling
- Pagination

---

## 5.2 Local Persistence

- Core Data
- SwiftData
- Syncing
- Offline-first architecture

---

## 5.3 Caching

- Memory caching
- Disk caching
- Image caching

---

# 6. Testing

## 6.1 Unit Testing

- XCTest
- Mocking
- Dependency injection

---

## 6.2 UI Testing

- XCUITest
- Accessibility identifiers

---

## 6.3 Snapshot Testing

- Visual regression testing

---

## 6.4 Performance Testing

- Memory leaks
- Launch time
- Scroll performance

---

# 7. Performance & Production Engineering

## 7.1 Instruments

- Time profiler
- Leaks
- Allocations

---

## 7.2 App Optimization

- Startup time
- Rendering
- Battery
- Network efficiency

---

## 7.3 Crash Debugging

- Symbolication
- Crash logs
- Analytics

---

## 7.4 Release Engineering

- CI/CD
- Fastlane
- TestFlight
- App Store deployment

---

# 8. Apple Frameworks

> Keep framework-specific notes separate from fundamentals.

## 8.1 Combine

## 8.2 Core Animation

## 8.3 Core ML

## 8.4 Vision

## 8.5 AVFoundation

## 8.6 MapKit

## 8.7 WidgetKit

## 8.8 ActivityKit

## 8.9 CloudKit

---

# 9. System Design for iOS

> Where senior-level understanding grows.

## 9.1 Offline-first apps

## 9.2 Sync engines

## 9.3 Large-scale architecture

## 9.4 Modular apps

## 9.5 Multi-platform apps

## 9.6 Feature flagging

## 9.7 Analytics pipelines

---

# 10. Real-World Engineering Notes

> Extremely valuable over time.

## 10.1 Debugging Journal

- Weird SwiftUI bugs
- Rendering issues
- Concurrency race conditions

---

## 10.2 Reusable Snippets

- Networking templates
- Async utilities
- View modifiers

---

## 10.3 Interview Notes

- ARC questions
- Concurrency questions
- Architecture tradeoffs

---

## 10.4 WWDC Notes

- New APIs
- Deprecations
- Migration strategies

---

# Suggested Folder Structure

```text
iOS Development/
├── Swift Language/
├── Core iOS/
├── SwiftUI/
├── UIKit/
├── Architecture/
├── Data Layer/
├── Networking/
├── Persistence/
├── Testing/
├── Performance/
├── Apple Frameworks/
├── System Design/
├── Debugging Notes/
├── Interview Prep/
└── WWDC Notes/
```

---

# Best Practice: Organize by Mental Models

The highest-value notes focus on:

- WHY something works
- Tradeoffs
- Common pitfalls
- Internal mechanics
- Performance implications

Avoid notes that only describe syntax.

Prefer:

```swift
@State stores source-of-truth value owned by a view identity.
Changes trigger invalidation + body recomputation.
State survives body recreation but not identity destruction.
```

Instead of:

```swift
@State = local state
```

---

# Recommended Learning Order

1. Swift fundamentals
2. Value vs reference semantics
3. Memory management
4. Concurrency
5. SwiftUI rendering model
6. State management
7. Architecture
8. Performance
9. System design
