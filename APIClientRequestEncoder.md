# APIClientRequestEncoder

Encoder used to encode request in able to use with the transport

``` swift
public protocol APIClientRequestEncoder 
```

## Requirements

### RequestType

``` swift
associatedtype RequestType: APIClientRequest
```

### init(request:​)

``` swift
init(request: RequestType)
```

### init(requests:​)

``` swift
init(requests: [RequestType])
```

### encoded()

``` swift
func encoded() throws -> Data
```
