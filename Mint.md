# Mint

``` swift
public struct Mint: BufferLayout, Equatable, Hashable, Encodable 
```

## Inheritance

`BorshCodable`, [`BufferLayout`](./BufferLayout), `Encodable`, `Equatable`, `Hashable`

## Initializers

### `init(from:)`

``` swift
public init(from reader: inout BinaryReader) throws 
```

## Properties

### `BUFFER_LENGTH`

``` swift
public static var BUFFER_LENGTH: UInt64 = 82
```

### `mintAuthorityOption`

``` swift
public let mintAuthorityOption: UInt32
```

### `mintAuthority`

``` swift
public let mintAuthority: PublicKey?
```

### `supply`

``` swift
public let supply: UInt64
```

### `decimals`

``` swift
public let decimals: UInt8
```

### `isInitialized`

``` swift
public let isInitialized: Bool
```

### `freezeAuthorityOption`

``` swift
public let freezeAuthorityOption: UInt32
```

### `freezeAuthority`

``` swift
public let freezeAuthority: PublicKey?
```

## Methods

### `serialize(to:)`

``` swift
public func serialize(to writer: inout Data) throws 
```
