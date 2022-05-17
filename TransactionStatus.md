# TransactionStatus

``` swift
public enum TransactionStatus: Equatable, Hashable 
```

## Inheritance

`Equatable`, `Hashable`

## Enumeration Cases

### `sending`

``` swift
case sending
```

### `confirmed`

``` swift
case confirmed(numberOfConfirmations: UInt64)
```

### `finalized`

``` swift
case finalized
```

### `error`

``` swift
case error(String?)
```
