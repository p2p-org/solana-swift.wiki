# BDouble

``` swift
public struct BDouble:
	ExpressibleByIntegerLiteral,
	ExpressibleByFloatLiteral,
	CustomStringConvertible,
	SignedNumeric,
	Comparable,
	Hashable
```

## Inheritance

`Comparable`, `CustomStringConvertible`, `ExpressibleByFloatLiteral`, `ExpressibleByIntegerLiteral`, `Hashable`, `SignedNumeric`

## Nested Type Aliases

### `Magnitude`

``` swift
public typealias Magnitude = Double
```

## Initializers

### `init?(exactly:)`

``` swift
public init?<T>(exactly source: T) where T : BinaryInteger 
```

### `init(_:)`

``` swift
public init(_ z: Int)
```

### `init(_:)`

``` swift
public init(_ d: Double)
```

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: Int)
```

### `init(floatLiteral:)`

``` swift
public init(floatLiteral value: Double)
```

## Properties

### `magnitude`

``` swift
public var magnitude: Double = 0.0
```

### `description`

``` swift
public var description: String
```

## Methods

### `decimalExpansion(precisionAfterComma:)`

``` swift
public func decimalExpansion(precisionAfterComma digits: Int) -> String
```

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher) 
```

### `rawData()`

``` swift
public func rawData() -> (sign: Bool, numerator: [UInt64], denominator: [UInt64])
```

### `isPositive()`

``` swift
public func isPositive() -> Bool 
```

### `isNegative()`

``` swift
public func isNegative() -> Bool 
```

### `isZero()`

``` swift
public func isZero() -> Bool 
```

### `negate()`

``` swift
public mutating func negate()
```

### `minimize()`

``` swift
public mutating func minimize()
```

## Operators

### `-=`

``` swift
public static func -=(lhs: inout BDouble, rhs: BDouble) 
```

### `+=`

``` swift
public static func +=(lhs: inout BDouble, rhs: BDouble) 
```

### `*=`

``` swift
public static func *=(lhs: inout BDouble, rhs: BDouble) 
```
