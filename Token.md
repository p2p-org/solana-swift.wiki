# Token

``` swift
public struct Token: Hashable, Decodable 
```

## Inheritance

`Decodable`, `Hashable`

## Initializers

### `init(_tags:chainId:address:symbol:name:decimals:logoURI:tags:extensions:isNative:)`

``` swift
public init(_tags: [String]?, chainId: Int, address: String, symbol: String, name: String, decimals: Decimals, logoURI: String?, tags: [TokenTag] = [], extensions: TokenExtensions?, isNative: Bool = false) 
```

## Properties

### `chainId`

``` swift
public let chainId: Int
```

### `address`

``` swift
public let address: String
```

### `symbol`

``` swift
public let symbol: String
```

### `name`

``` swift
public let name: String
```

### `decimals`

``` swift
public let decimals: Decimals
```

### `logoURI`

``` swift
public let logoURI: String?
```

### `tags`

``` swift
public var tags: [TokenTag] = []
```

### `extensions`

``` swift
public let extensions: TokenExtensions?
```

### `isNative`

``` swift
public private(set) var isNative = false
```

### `nativeSolana`

``` swift
public static var nativeSolana: Self 
```

### `renBTC`

``` swift
public static var renBTC: Self 
```

### `wrappedBy`

``` swift
public var wrappedBy: WrappingToken? 
```

### `isLiquidity`

``` swift
public var isLiquidity: Bool 
```

### `isUndefined`

``` swift
public var isUndefined: Bool 
```

### `isNativeSOL`

``` swift
public var isNativeSOL: Bool 
```

### `isRenBTC`

``` swift
public var isRenBTC: Bool 
```

## Methods

### `unsupported(mint:decimals:symbol:)`

``` swift
public static func unsupported(
        mint: String?,
        decimals: Decimals = 0,
        symbol: String = ""
    ) -> Token 
```
