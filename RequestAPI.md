# RequestAPI

``` swift
public struct RequestAPI: Encodable 
```

## Inheritance

`Encodable`

## Initializers

### `init(method:params:)`

``` swift
public init(method: String, params: [Encodable]) 
```

## Properties

### `id`

``` swift
public let id = UUID().uuidString
```

### `method`

``` swift
public let method: String
```

### `jsonrpc`

``` swift
public let jsonrpc: String = "2.0"
```

### `params`

``` swift
public let params: [Encodable]
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
