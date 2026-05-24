# 7.4 Release Engineering

Release engineering makes shipping repeatable, safe, and automated.

## Sample Topics

### CI/CD
Automated build, test, and release pipelines.

```swift
xcodebuild test -scheme MyApp
```

### Fastlane
A tool often used to automate iOS release tasks.

```ruby
lane :beta do
  build_app
  upload_to_testflight
end
```

### TestFlight
Apple's beta distribution platform.

```swift
// Upload build to TestFlight for beta review
```

### App Store deployment
The process of signing, submitting, reviewing, and releasing apps.

```swift
// Archive -> Validate -> Distribute App
```
