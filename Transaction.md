# Transaction

``` swift
public struct Transaction: Encodable 
```

## Inheritance

`Encodable`

## Initializers

### `init()`

``` swift
public init() 
```

### `init(instructions:recentBlockhash:feePayer:)`

``` swift
public init(
        instructions: [TransactionInstruction],
        recentBlockhash: String?,
        feePayer: PublicKey
    ) 
```

## Properties

### `signatures`

``` swift
public var signatures 
```

### `feePayer`

``` swift
public var feePayer: PublicKey?
```

### `instructions`

``` swift
public var instructions 
```

### `recentBlockhash`

``` swift
public var recentBlockhash: String?
```

## Methods

### `sign(signers:)`

``` swift
public mutating func sign(signers: [Account]) throws 
```

### `calculateTransactionFee(lamportsPerSignatures:)`

``` swift
public func calculateTransactionFee(lamportsPerSignatures: UInt64) throws -> UInt64 
```

### `serialize(requiredAllSignatures:verifySignatures:)`

``` swift
public mutating func serialize(
        requiredAllSignatures: Bool = true,
        verifySignatures: Bool = false
    ) throws -> Data 
```

### `addSignature(_:)`

``` swift
public mutating func addSignature(_ signature: Signature) throws 
```

### `findSignature(pubkey:)`

``` swift
public func findSignature(pubkey: PublicKey) -> Signature? 
```

### `compileMessage()`

``` swift
public func compileMessage() throws -> Message 
```

### `from(data:)`

``` swift
static public func from(data: Data) throws -> Transaction 
```
