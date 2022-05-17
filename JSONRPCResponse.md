# JSONRPCResponse

``` swift
public struct JSONRPCResponse<Entity: Decodable>: APIClientResponse 
```

## Inheritance

[`APIClientResponse`](./APIClientResponse)

## Initializers

### `init(id:result:error:method:)`

``` swift
public init(id: String? = nil, result: Entity? = nil, error: ResponseError? = nil, method: String? = nil) 
```

## Properties

### `jsonrpc`

``` swift
public let jsonrpc: String
```

### `id`

``` swift
public let id: String?
```

### `result`

``` swift
public let result: Entity?
```

### `error`

``` swift
public let error: ResponseError?
```

### `method`

``` swift
public let method: String?
```
