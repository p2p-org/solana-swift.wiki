# PreparedTransaction

``` swift
public struct PreparedTransaction 
```

## Initializers

### `init(transaction:signers:expectedFee:)`

``` swift
public init(transaction: Transaction, signers: [Account], expectedFee: FeeAmount) 
```

## Properties

### `transaction`

``` swift
public var transaction: Transaction
```

### `signers`

``` swift
public var signers: [Account]
```

### `expectedFee`

``` swift
public var expectedFee: FeeAmount
```

## Methods

### `sign()`

``` swift
public mutating func sign() throws 
```

### `serialize()`

``` swift
public func serialize() throws -> String 
```

### `findSignature(publicKey:)`

``` swift
public func findSignature(publicKey: PublicKey) throws -> String 
```
