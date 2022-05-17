# APIClientResponse

``` swift
public protocol APIClientResponse: Decodable 
```

## Inheritance

`Decodable`

## Requirements

### Entity

``` swift
associatedtype Entity: Decodable
```

### result

``` swift
var result: Entity? 
```

### error

``` swift
var error: ResponseError? 
```
