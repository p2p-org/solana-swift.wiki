# AccountInfo

``` swift
public struct AccountInfo: BufferLayout 
```

## Inheritance

`BorshCodable`, [`BufferLayout`](./BufferLayout)

## Initializers

### `init(from:)`

``` swift
public init(from reader: inout BinaryReader) throws 
```

## Properties

### `BUFFER_LENGTH`

``` swift
public static let BUFFER_LENGTH: UInt64 = 165
```

### `mint`

``` swift
public let mint: PublicKey
```

### `owner`

``` swift
public let owner: PublicKey
```

### `lamports`

``` swift
public let lamports: UInt64
```

### `delegateOption`

``` swift
public let delegateOption: UInt32
```

### `delegate`

``` swift
public var delegate: PublicKey?
```

### `isInitialized`

``` swift
public let isInitialized: Bool
```

### `isFrozen`

``` swift
public let isFrozen: Bool
```

### `state`

``` swift
public let state: UInt8
```

### `isNativeOption`

``` swift
public let isNativeOption: UInt32
```

### `rentExemptReserve`

``` swift
public let rentExemptReserve: UInt64?
```

### `isNativeRaw`

``` swift
public let isNativeRaw: UInt64
```

### `isNative`

``` swift
public let isNative: Bool
```

### `delegatedAmount`

``` swift
public var delegatedAmount: UInt64
```

### `closeAuthorityOption`

``` swift
public let closeAuthorityOption: UInt32
```

### `closeAuthority`

``` swift
public var closeAuthority: PublicKey?
```

## Methods

### `serialize(to:)`

``` swift
public func serialize(to writer: inout Data) throws 
```
