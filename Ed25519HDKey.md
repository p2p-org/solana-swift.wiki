# Ed25519HDKey

``` swift
public struct Ed25519HDKey 
```

## Nested Type Aliases

### `Hex`

``` swift
public typealias Hex = String
```

### `Path`

``` swift
public typealias Path = String
```

## Properties

### `hardenedOffset`

``` swift
public static let hardenedOffset = 0x80000000
```

## Methods

### `getMasterKeyFromSeed(_:)`

``` swift
public static func getMasterKeyFromSeed(_ seed: Hex) -> Result<Keys, Error> 
```

### `getPublicKey(privateKey:withZeroBytes:)`

``` swift
public static func getPublicKey(privateKey: Data, withZeroBytes: Bool = true) throws -> Data 
```

### `derivePath(_:seed:offSet:)`

``` swift
public static func derivePath(_ path: Path, seed: Hex, offSet: Int = hardenedOffset) -> Result<Keys, Error> 
```
