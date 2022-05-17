# DefaultFeeCalculator

``` swift
public class DefaultFeeCalculator: FeeCalculator 
```

## Inheritance

[`FeeCalculator`](./FeeCalculator)

## Initializers

### `init(lamportsPerSignature:minRentExemption:)`

``` swift
public init(lamportsPerSignature: Lamports, minRentExemption: Lamports) 
```

## Methods

### `calculateNetworkFee(transaction:)`

``` swift
public func calculateNetworkFee(transaction: Transaction) throws -> FeeAmount 
```
