# APIClientRequest

``` swift
public protocol APIClientRequest: Encodable 
```

## Inheritance

`Encodable`

## Requirements

### Entity

Expected entity with this request. Used to decode response to
Can use AnyDecodable

``` swift
associatedtype Entity: Decodable
```

### init(method:​params:​)

``` swift
init(method: String, params: [Encodable])
```
