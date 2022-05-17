# RequestConfiguration

``` swift
public struct RequestConfiguration: Encodable 
```

## Inheritance

`Encodable`

## Initializers

### `init?(commitment:encoding:dataSlice:filters:limit:before:until:)`

``` swift
public init?(commitment: Commitment? = nil, encoding: String? = nil, dataSlice: DataSlice? = nil, filters: [[String: EncodableWrapper]]? = nil, limit: Int? = nil, before: String? = nil, until: String? = nil)
```

## Properties

### `commitment`

``` swift
public let commitment: Commitment?
```

### `encoding`

``` swift
public let encoding: String?
```

### `dataSlice`

``` swift
public let dataSlice: DataSlice?
```

### `filters`

``` swift
public let filters: [[String: EncodableWrapper]]?
```

### `limit`

``` swift
public let limit: Int?
```

### `before`

``` swift
public let before: String?
```

### `until`

``` swift
public let until: String?
```
