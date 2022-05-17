# AnyDecodable

``` swift
@frozen public struct AnyDecodable: Decodable 
```

## Inheritance

`CustomDebugStringConvertible`, `CustomStringConvertible`, `Decodable`, `Equatable`, `Hashable`

## Initializers

### `init(_:)`

``` swift
public init<T>(_ value: T?) 
```

## Properties

### `value`

``` swift
public let value: Any
```

### `description`

``` swift
public var description: String 
```

### `debugDescription`

``` swift
public var debugDescription: String 
```

## Methods

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher) 
```

## Operators

### `==`

``` swift
public static func == (lhs: AnyDecodable, rhs: AnyDecodable) -> Bool 
```
