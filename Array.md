# Extensions on Array

## Initializers

### `init(hex:)`

``` swift
public init(hex: String) 
```

### `init(base64:)`

``` swift
init(base64: String) 
```

### `init(from:)`

``` swift
public init(from reader: inout BinaryReader) throws 
```

## Properties

### `bytes`

``` swift
public var bytes: [UInt8] 
```

## Methods

### `getMatchedPools(sourceMint:destinationMint:)`

``` swift
public func getMatchedPools(sourceMint: String?, destinationMint: String?) -> [Pool] 
```

### `getPools(mintA:)`

``` swift
public func getPools(mintA: String) -> [Pool] 
```

### `getPools(mintB:)`

``` swift
public func getPools(mintB: String) -> [Pool] 
```

### `excludingSpecialTokens()`

``` swift
public func excludingSpecialTokens() -> Self 
```

### `toUInt32()`

``` swift
func toUInt32() -> UInt32? 
```

### `toUInt64()`

``` swift
func toUInt64() -> UInt64? 
```

### `toInt()`

``` swift
func toInt() -> Int 
```

### `toHexString()`

``` swift
public func toHexString() -> String 
```

### `toBase64()`

``` swift
func toBase64() -> String 
```

### `serialize(to:)`

``` swift
public func serialize(to writer: inout Data) throws 
```
