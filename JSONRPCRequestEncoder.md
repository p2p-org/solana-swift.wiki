# JSONRPCRequestEncoder

JSONRPCRequestEncoder encodes requests of type RequestAPI according to JSONRPC rules

``` swift
public class JSONRPCRequestEncoder: APIClientRequestEncoder 
```

## Inheritance

[`APIClientRequestEncoder`](./APIClientRequestEncoder)

## Nested Type Aliases

### `RequestType`

``` swift
public typealias RequestType = JSONRPCAPIClientRequest<AnyDecodable>
```

## Initializers

### `init(request:)`

``` swift
required public init(request: RequestType) 
```

### `init(requests:)`

``` swift
required public init(requests: [RequestType]) 
```

## Methods

### `encoded()`

``` swift
public func encoded() throws -> Data 
```
