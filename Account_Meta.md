# Account.Meta

``` swift
struct Meta: Equatable, Codable, CustomDebugStringConvertible 
```

## Inheritance

`Codable`, `CustomDebugStringConvertible`, `Equatable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

### `init(publicKey:isSigner:isWritable:)`

``` swift
public init(publicKey: PublicKey, isSigner: Bool, isWritable: Bool) 
```

## Properties

### `publicKey`

``` swift
public let publicKey: PublicKey
```

### `isSigner`

``` swift
public var isSigner: Bool
```

### `isWritable`

``` swift
public var isWritable: Bool
```

### `debugDescription`

``` swift
public var debugDescription: String 
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```

### `readonly(publicKey:isSigner:)`

``` swift
public static func readonly(publicKey: PublicKey, isSigner: Bool) -> Self 
```

### `writable(publicKey:isSigner:)`

``` swift
public static func writable(publicKey: PublicKey, isSigner: Bool) -> Self 
```
