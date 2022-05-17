# AnyResponse

Class is used to wrap Entity to not be responsible from a concrete type

``` swift
public struct AnyResponse<Entity: Decodable>: APIClientResponse 
```

## Inheritance

[`APIClientResponse`](./APIClientResponse)

## Initializers

### `init(_:)`

``` swift
public init<T: APIClientResponse>(_ response: T) where T.Entity == Entity 
```

## Properties

### `result`

``` swift
public var result: Entity?
```

### `error`

``` swift
public var error: ResponseError?
```
