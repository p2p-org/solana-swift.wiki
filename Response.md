# Response

``` swift
public struct Response<T: Decodable>: Decodable 
```

## Inheritance

`Decodable`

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
public let result: T?
```

### `error`

``` swift
public let error: ResponseError?
```

### `method`

``` swift
public let method: String?
```

### `params`

``` swift
public let params: SocketParams<T>?
```
