# EmptyInfo

``` swift
public struct EmptyInfo: BufferLayout 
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
public static var BUFFER_LENGTH: UInt64 = 0
```

## Methods

### `serialize(to:)`

``` swift
public func serialize(to writer: inout Data) throws 
```
