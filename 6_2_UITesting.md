# 6.2 UI Testing

UI testing validates app flows by interacting with the app like a user.

## Sample Topics

### XCUITest
Apple's framework for launching and controlling the app in tests.

```swift
let app = XCUIApplication(); app.launch()
```

### Accessibility identifiers
Stable identifiers that make UI elements easier to find in tests.

```swift
Button("Save") {}.accessibilityIdentifier("saveButton")
```


----
## Create Test: 
* File > New > target. (Search for “test”) > choose:  
* Unit#  Testing Bundle

### Tips: 
* Refrain from adding libraries to testing target  


```
import Testing

//struct SwiftUITestTutorialTests {
//
//    @Test func example() async throws {
//        // Write your test here and use APIs like `#expect(...)` to check expected conditions.
//    }
//
//}
//


import XCTest

//Make sure to add @testable when you import your app
@testable import SwiftUITestTutorial

final class SwiftUITestTutorialTests: XCTestCase {
    
    func testSuccessfulCalculation() {
        // Given (arrange)
        let enteredNumber1 = 100.00
        let tipSlider = 25.0
        
        let calculation = Calculation()
        
        // When (Act)
        let tip = calculation.calculateTip(of: enteredNumber1, with: tipSlider)
        
        // Then (Assert)
        XCTAssertEqual(tip, 25)
    }
    
    func testNegativeCalculation() {
        // Given (arrange)
        let enteredNumber1 = -100.00
        let tipSlider = 25.0
        
        let calculation = Calculation()
        
        // When (Act)
        let tip = calculation.calculateTip(of: enteredNumber1, with: tipSlider)
        
        // Then (Assert)
        XCTAssertNil(tip)
    }
}

```