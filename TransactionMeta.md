# TransactionMeta

``` swift
public struct TransactionMeta: Decodable 
```

## Inheritance

`Decodable`

## Properties

### `err`

``` swift
public let err: TransactionError?
```

### `fee`

``` swift
public let fee: Lamports?
```

### `innerInstructions`

``` swift
public let innerInstructions: [InnerInstruction]?
```

### `logMessages`

``` swift
public let logMessages: [String]?
```

### `postBalances`

``` swift
public let postBalances: [Lamports]?
```

### `postTokenBalances`

``` swift
public let postTokenBalances: [TokenBalance]?
```

### `preBalances`

``` swift
public let preBalances: [Lamports]?
```

### `preTokenBalances`

``` swift
public let preTokenBalances: [TokenBalance]?
```
