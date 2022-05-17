# SignatureInfo

``` swift
public struct SignatureInfo: Decodable 
```

## Inheritance

`Decodable`

## Initializers

### `init(signature:)`

``` swift
public init(signature: String) 
```

## Properties

### `signature`

``` swift
public let signature: String
```

### `slot`

``` swift
public let slot: UInt64?
```

### `err`

``` swift
public let err: TransactionError?
```

### `memo`

``` swift
public let memo: String?
```

### `blockTime`

``` swift
public let blockTime: UInt64?
```
