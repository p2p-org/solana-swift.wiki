# SocketMethod

``` swift
public struct SocketMethod: Equatable, RawRepresentable 
```

## Inheritance

`Equatable`, `RawRepresentable`

## Initializers

### `init(_:_:)`

``` swift
public init(_ entity: SocketEntity, _ action: SocketAction) 
```

### `init?(rawValue:)`

``` swift
public init?(rawValue: String) 
```

## Properties

### `entity`

``` swift
public let entity: SocketEntity
```

### `action`

``` swift
public let action: SocketAction
```

### `rawValue`

``` swift
public var rawValue: String 
```
