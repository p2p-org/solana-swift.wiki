# Transaction.Message.Header

``` swift
struct Header: Decodable 
```

## Inheritance

`Decodable`

## Properties

### `LENGTH`

``` swift
static let LENGTH = 3
```

### `numRequiredSignatures`

``` swift
var numRequiredSignatures: Int = 0
```

### `numReadonlySignedAccounts`

``` swift
var numReadonlySignedAccounts: Int = 0
```

### `numReadonlyUnsignedAccounts`

``` swift
var numReadonlyUnsignedAccounts: Int = 0
```

### `bytes`

``` swift
var bytes: [UInt8] 
```
