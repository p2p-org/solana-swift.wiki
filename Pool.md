# Pool

``` swift
public struct Pool: Hashable, Codable 
```

## Inheritance

`Codable`, `Hashable`

## Properties

### `feeCompensationPoolDefaultSlippage`

``` swift
public static var feeCompensationPoolDefaultSlippage: Double = 0.01
```

### `address`

``` swift
public let address: PublicKey
```

### `tokenAInfo`

``` swift
public var tokenAInfo: Mint
```

### `tokenBInfo`

``` swift
public var tokenBInfo: Mint
```

### `poolTokenMint`

``` swift
public let poolTokenMint: Mint
```

### `swapData`

``` swift
public var swapData: TokenSwapInfo
```

### `tokenABalance`

``` swift
public var tokenABalance: TokenAccountBalance?
```

### `tokenBBalance`

``` swift
public var tokenBBalance: TokenAccountBalance?
```

### `authority`

``` swift
public var authority: PublicKey? 
```

### `isValid`

``` swift
public var isValid: Bool 
```

## Methods

### `estimatedAmount(forInputAmount:includeFees:)`

``` swift
public func estimatedAmount(
        forInputAmount inputAmount: Lamports,
        includeFees: Bool
    ) -> Lamports? 
```

### `inputAmount(forEstimatedAmount:includeFees:)`

``` swift
public func inputAmount(
        forEstimatedAmount estimatedAmount: Lamports,
        includeFees: Bool
    ) -> Lamports? 
```

### `inputAmount(forMinimumReceiveAmount:slippage:roundRules:includeFees:replaceZeroWithMinimum:)`

``` swift
public func inputAmount(
        forMinimumReceiveAmount minimumReceiveAmount: Lamports,
        slippage: Double,
        roundRules: FloatingPointRoundingRule? = nil,
        includeFees: Bool,
        replaceZeroWithMinimum: Bool = false
    ) -> Lamports? 
```

### `minimumReceiveAmount(fromInputAmount:slippage:includesFees:)`

``` swift
public func minimumReceiveAmount(
        fromInputAmount inputAmount: Lamports,
        slippage: Double,
        includesFees: Bool
    ) -> Lamports? 
```

### `fee(forInputAmount:)`

``` swift
public func fee(forInputAmount inputAmount: Double) -> Double? 
```
