# 2.7 Security

Security protects user data and reduces risk from unsafe storage or network behavior.

## Sample Topics

### Keychain
Secure storage for passwords, tokens, and secrets.

```swift
// Keychain is appropriate for authToken
```

### App Transport Security
ATS encourages secure HTTPS connections.

```swift
let url = URL(string: "https://example.com")!
```

### Secure Enclave
Hardware-backed security for cryptographic operations.

```swift
// Use Secure Enclave for hardware-backed keys
```

### Biometrics
Face ID and Touch ID can protect sensitive flows.

```swift
context.evaluatePolicy(.deviceOwnerAuthenticationWithBiometrics, localizedReason: "Unlock") { _, _ in }
```

### Certificate pinning
Pinning restricts connections to expected server certificates.

```swift
// Validate server certificate/public key in URLSessionDelegate
```
