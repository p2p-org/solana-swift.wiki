# RIPEMD.Block

``` swift
public struct Block 
```

## Initializers

### `init()`

``` swift
public init() 
```

## Properties

### `hash`

``` swift
public var hash: [UInt32] 
```

## Methods

### `compress(_:)`

``` swift
public mutating func compress (_ message: [UInt32]) -> () 
```

### `f(_:)`

``` swift
public func f (_ j: Int) -> ((UInt32, UInt32, UInt32) -> UInt32) 
```
