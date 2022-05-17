# Network

``` swift
public enum Network: String, CaseIterable, Codable 
```

## Inheritance

`CaseIterable`, `Codable`, `String`

## Enumeration Cases

### `mainnetBeta`

``` swift
case mainnetBeta = "mainnet-beta"
```

### `devnet`

``` swift
case devnet = "devnet"
```

### `testnet`

``` swift
case testnet = "testnet"
```

## Properties

### `cluster`

``` swift
public var cluster: String 
```

### `isTestnet`

``` swift
public var isTestnet: Bool 
```
