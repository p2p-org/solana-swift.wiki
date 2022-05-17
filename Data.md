# Extensions on Data

## Initializers

### `init(hex:)`

``` swift
public init(hex: String) 
```

## Properties

### `decodedLength`

``` swift
var decodedLength: Int 
```

### `hexString`

Hexadecimal string representation of the underlying data

``` swift
public var hexString: String 
```

### `bytes`

``` swift
public var bytes: [UInt8] 
```

## Methods

### `decodeLength()`

``` swift
mutating func decodeLength() throws -> Int 
```

### `encodeLength(_:)`

``` swift
static func encodeLength(_ len: Int) -> Data 
```

### `ask_BTCHash160()`

``` swift
public func ask_BTCHash160() -> Data 
```

### `checksum()`

Two octet checksum as defined in RFC-4880. Sum of all octets, mod 65536

``` swift
public func checksum() -> UInt16 
```

### `toHexString()`

``` swift
public func toHexString() -> String 
```

### `sha256()`

``` swift
public func sha256() -> Data 
```
