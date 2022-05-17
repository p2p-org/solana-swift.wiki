# APIEndPoint

``` swift
public struct APIEndPoint: Hashable, Codable 
```

## Inheritance

`Codable`, `Hashable`

## Initializers

### `init(address:network:socketUrl:additionalQuery:)`

``` swift
public init(address: String, network: Network, socketUrl: String? = nil, additionalQuery: String? = nil) 
```

## Properties

### `address`

``` swift
public let address: String
```

### `network`

``` swift
public var network: Network
```

### `socketUrl`

``` swift
public var socketUrl: String
```

### `additionalQuery`

``` swift
public let additionalQuery: String?
```

### `defaultEndpoints`

``` swift
public static var defaultEndpoints: [Self] 
```

## Methods

### `getURL()`

``` swift
public func getURL() -> String 
```
