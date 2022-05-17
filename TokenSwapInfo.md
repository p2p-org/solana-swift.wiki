# TokenSwapInfo

``` swift
public struct TokenSwapInfo: BufferLayout, Equatable, Hashable, Encodable 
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
public static var BUFFER_LENGTH: UInt64 = 324
```

### `version`

``` swift
public let version: UInt8
```

### `isInitialized`

``` swift
public let isInitialized: Bool
```

### `nonce`

``` swift
public let nonce: UInt8
```

### `tokenProgramId`

``` swift
public let tokenProgramId: PublicKey
```

### `tokenAccountA`

``` swift
public var tokenAccountA: PublicKey
```

### `tokenAccountB`

``` swift
public var tokenAccountB: PublicKey
```

### `tokenPool`

``` swift
public let tokenPool: PublicKey
```

### `mintA`

``` swift
public var mintA: PublicKey
```

### `mintB`

``` swift
public var mintB: PublicKey
```

### `feeAccount`

``` swift
public let feeAccount: PublicKey
```

### `tradeFeeNumerator`

``` swift
public let tradeFeeNumerator: UInt64
```

### `tradeFeeDenominator`

``` swift
public let tradeFeeDenominator: UInt64
```

### `ownerTradeFeeNumerator`

``` swift
public let ownerTradeFeeNumerator: UInt64
```

### `ownerTradeFeeDenominator`

``` swift
public let ownerTradeFeeDenominator: UInt64
```

### `ownerWithdrawFeeNumerator`

``` swift
public let ownerWithdrawFeeNumerator: UInt64
```

### `ownerWithdrawFeeDenominator`

``` swift
public let ownerWithdrawFeeDenominator: UInt64
```

### `hostFeeNumerator`

``` swift
public let hostFeeNumerator: UInt64
```

### `hostFeeDenominator`

``` swift
public let hostFeeDenominator: UInt64
```

### `curveType`

``` swift
public let curveType: UInt8
```

### `payer`

``` swift
public let payer: PublicKey
```

## Methods

### `serialize(to:)`

``` swift
public func serialize(to writer: inout Data) throws 
```
