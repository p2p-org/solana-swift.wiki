# Keychain

``` swift
public class Keychain: NSObject 
```

## Inheritance

`NSObject`

## Initializers

### `init?(seedString:network:)`

``` swift
public convenience init?(seedString: String, network: String) throws 
```

### `init(hmac:)`

``` swift
public init(hmac: [UInt8]) 
```

## Properties

### `privateKey`

``` swift
public var privateKey: Data?
```

### `identifier`

``` swift
public lazy var identifier: Data? 
```

### `parentFingerprint`

``` swift
public var parentFingerprint: UInt32 = 0
```

### `fingerprint`

``` swift
public lazy var fingerprint: UInt32 
```

### `extendedPrivateKey`

``` swift
public lazy var extendedPrivateKey: String 
```

### `extendedPrivateKeyData`

``` swift
public lazy var extendedPrivateKeyData: Data 
```

### `extendedPublicKey`

``` swift
public lazy var extendedPublicKey: String 
```

### `extendedPublicKeyData`

``` swift
public lazy var extendedPublicKeyData: Data 
```

## Methods

### `derivedKeychain(at:)`

``` swift
public func derivedKeychain(at path: String) throws -> Keychain 
```

### `derivedKeychain(at:hardened:)`

``` swift
public func derivedKeychain(at index: UInt32, hardened: Bool = true) throws -> Keychain 
```
