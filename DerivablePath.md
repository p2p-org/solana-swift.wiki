# DerivablePath

``` swift
public struct DerivablePath: Hashable, Codable 
```

## Inheritance

`Codable`, `Hashable`

## Initializers

### `init(type:walletIndex:accountIndex:)`

``` swift
public init(type: DerivablePath.DerivableType, walletIndex: Int, accountIndex: Int? = nil) 
```

## Properties

### `type`

``` swift
public let type: DerivableType
```

### `walletIndex`

``` swift
public let walletIndex: Int
```

### `accountIndex`

``` swift
public let accountIndex: Int?
```

### `` `default` ``

``` swift
public static var `default`: Self 
```

### `rawValue`

``` swift
public var rawValue: String 
```
