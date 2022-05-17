# JSONRPCAPIClientRequest

``` swift
public struct JSONRPCAPIClientRequest<Entity: Decodable>: APIClientRequest 
```

## Inheritance

[`APIClientRequest`](./APIClientRequest)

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
public let jsonrpc = "2.0"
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
