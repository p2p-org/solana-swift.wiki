# ConfirmedBlock

``` swift
public struct ConfirmedBlock: Decodable 
```

## Inheritance

`Decodable`

## Properties

### `blockhash`

``` swift
public let blockhash: String
```

### `previousBlockhash`

``` swift
public let previousBlockhash: String
```

### `parentSlot`

``` swift
public let parentSlot: UInt64
```

### `transactions`

``` swift
public let transactions: [TransactionInfo]
```

### `rewards`

``` swift
public let rewards: [Reward]
```

### `blockTime`

``` swift
public let blockTime: UInt64?
```
