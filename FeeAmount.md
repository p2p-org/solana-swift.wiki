# FeeAmount

``` swift
public struct FeeAmount: Equatable, Hashable 
```

## Inheritance

`Equatable`, `Hashable`

## Initializers

### `init(transaction:accountBalances:deposit:others:)`

``` swift
public init(transaction: UInt64, accountBalances: UInt64, deposit: UInt64 = 0, others: [OtherFee]? = nil) 
```

## Properties

### `transaction`

``` swift
public var transaction: UInt64
```

### `accountBalances`

``` swift
public var accountBalances: UInt64
```

### `deposit`

``` swift
public var deposit: UInt64
```

### `others`

``` swift
public var others: [OtherFee]?
```

### `total`

``` swift
public var total: UInt64 
```

### `zero`

``` swift
public static var zero: Self 
```
