# TransactionInstruction

``` swift
public struct TransactionInstruction: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(keys:programId:data:)`

``` swift
public init(keys: [Account.Meta], programId: PublicKey, data: [BytesEncodable])
```

## Properties

### `keys`

``` swift
public let keys: [Account.Meta]
```

### `programId`

``` swift
public let programId: PublicKey
```

### `data`

``` swift
public let data: [UInt8]
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
