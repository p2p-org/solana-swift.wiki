# Int2X

``` swift
public struct Int2X<Word:UInt1X>: Hashable, Codable 
```

## Inheritance

`BinaryInteger`, `Codable`, `Comparable`, `CustomDebugStringConvertible`, `CustomStringConvertible`, `ExpressibleByIntegerLiteral`, `ExpressibleByStringLiteral`, `FixedWidthInteger`, `Hashable`, `Numeric`, `Strideable`

## Nested Type Aliases

### `IntegerLiteralType`

``` swift
public typealias IntegerLiteralType = UInt64
```

### `Magnitude`

``` swift
public typealias Magnitude = UInt2X<Word>
```

### `Words`

``` swift
public typealias Words = [Word.Words.Element]
```

### `Stride`

``` swift
public typealias Stride = Int
```

## Initializers

### `init(rawValue:)`

``` swift
public init(rawValue:Magnitude)
```

### `init(_:)`

``` swift
public init(_ source:Int2X) 
```

### `init()`

``` swift
public init() 
```

### `init?(exactly:)`

``` swift
public init?<T>(exactly source: T) where T : BinaryInteger 
```

### `init(_:)`

``` swift
public init<T>(_ source: T) where T : BinaryInteger 
```

### `init?(exactly:)`

``` swift
public init?<T>(exactly source: T) where T : BinaryFloatingPoint 
```

### `init(_:)`

``` swift
public init<T>(_ source: T) where T : BinaryFloatingPoint 
```

### `init(truncatingIfNeeded:)`

``` swift
public init<T:BinaryInteger>(truncatingIfNeeded source: T) 
```

### `init(clamping:)`

``` swift
public init<T:BinaryInteger>(clamping source: T) 
```

### `init(integerLiteral:)`

``` swift
public init(integerLiteral value: IntegerLiteralType) 
```

### `init(stringLiteral:)`

``` swift
public init(stringLiteral value: StringLiteralType) 
```

### `init(_truncatingBits:)`

``` swift
public init(_truncatingBits bits: UInt) 
```

## Properties

### `rawValue`

``` swift
public var rawValue:Magnitude = 0
```

### `isSigned`

``` swift
public static var isSigned: Bool 
```

### `bitWidth`

``` swift
public static var bitWidth: Int 
```

### `max`

``` swift
public static var max:Int2X 
```

### `min`

``` swift
public static var min:Int2X 
```

### `magnitude`

``` swift
public var magnitude:Magnitude 
```

### `description`

``` swift
public var description:String 
```

### `debugDescription`

``` swift
public var debugDescription:String 
```

### `bitWidth`

``` swift
public var bitWidth: Int 
```

### `words`

``` swift
public var words: Words 
```

### `trailingZeroBitCount`

``` swift
public var trailingZeroBitCount: Int 
```

### `nonzeroBitCount`

``` swift
public var nonzeroBitCount: Int 
```

### `leadingZeroBitCount`

``` swift
public var leadingZeroBitCount: Int 
```

### `byteSwapped`

``` swift
public var byteSwapped: Int2X 
```

## Methods

### `addingReportingOverflow(_:)`

``` swift
public func addingReportingOverflow(_ other: Int2X) -> (partialValue: Int2X, overflow: Bool) 
```

### `subtractingReportingOverflow(_:)`

``` swift
public func subtractingReportingOverflow(_ other: Int2X) -> (partialValue: Int2X, overflow: Bool) 
```

### `multipliedFullWidth(by:)`

``` swift
public func multipliedFullWidth(by other: Int2X) -> (high: Int2X, low: Magnitude) 
```

### `multipliedReportingOverflow(by:)`

``` swift
public func multipliedReportingOverflow(by other: Int2X) -> (partialValue: Int2X, overflow: Bool) 
```

### `quotientAndRemainder(dividingBy:)`

``` swift
public func quotientAndRemainder(dividingBy other: Int2X) -> (quotient: Int2X, remainder: Int2X) 
```

### `dividedReportingOverflow(by:)`

``` swift
public func dividedReportingOverflow(by other :Int2X) -> (partialValue: Int2X, overflow:Bool) 
```

### `remainderReportingOverflow(dividingBy:)`

``` swift
public func remainderReportingOverflow(dividingBy other :Int2X) -> (partialValue: Int2X, overflow:Bool) 
```

### `dividingFullWidth(_:)`

``` swift
public func dividingFullWidth(_ dividend: (high: Int2X, low: Magnitude)) -> (quotient: Int2X, remainder: Int2X) 
```

### `toString(radix:uppercase:)`

``` swift
public func toString(radix:Int=10, uppercase:Bool=false) -> String 
```

### `distance(to:)`

``` swift
public func distance(to other: Int2X) -> Int 
```

### `advanced(by:)`

``` swift
public func advanced(by n: Int) -> Int2X 
```

## Operators

### `==`

``` swift
public static func == (_ lhs: Int2X, _ rhs: Int2X)->Bool 
```

### `<`

``` swift
public static func < (lhs: Int2X, rhs: Int2X) -> Bool 
```

### `~`

``` swift
public static prefix func ~(_ value:Int2X)->Int2X 
```

### `+`

``` swift
public static prefix func +(_ value:Int2X)->Int2X 
```

### `-`

``` swift
public static prefix func -(_ value:Int2X)->Int2X 
```

### `&+`

``` swift
public static func &+(_ lhs:Int2X, _ rhs:Int2X)->Int2X 
```

### `+`

``` swift
public static func +(_ lhs:Int2X, _ rhs:Int2X)->Int2X 
```

### `+=`

``` swift
public static func += (lhs: inout Int2X, rhs: Int2X) 
```

### `&-`

``` swift
public static func &-(_ lhs:Int2X, _ rhs:Int2X)->Int2X 
```

### `-`

``` swift
public static func -(_ lhs:Int2X, _ rhs:Int2X)->Int2X 
```

### `-=`

``` swift
public static func -= (lhs: inout Int2X, rhs: Int2X) 
```

### `&*`

``` swift
public static func &*(lhs: Int2X, rhs: Int2X) -> Int2X 
```

### `*`

``` swift
public static func *(lhs: Int2X, rhs: Int2X) -> Int2X 
```

### `*=`

``` swift
public static func *= (lhs: inout Int2X, rhs: Int2X) 
```

### `&>>`

``` swift
public static func &>>(_ lhs:Int2X, _ rhs:Int2X)->Int2X 
```

### `&<<`

``` swift
public static func &<<(_ lhs:Int2X, _ rhs:Int2X)->Int2X 
```

### `&>>=`

``` swift
public static func &>>=(_ lhs:inout Int2X, _ rhs:Int2X) 
```

### `&<<=`

``` swift
public static func &<<=(_ lhs:inout Int2X, _ rhs:Int2X) 
```

### `/`

``` swift
public static func / (_ lhs:Int2X, rhs:Int2X)->Int2X 
```

### `/=`

``` swift
public static func /= (_ lhs:inout Int2X, rhs:Int2X) 
```

### `%`

``` swift
public static func % (_ lhs:Int2X, rhs:Int2X)->Int2X 
```

### `%=`

``` swift
public static func %= (_ lhs:inout Int2X, rhs:Int2X) 
```

### `&=`

``` swift
public static func &= (lhs: inout Int2X, rhs: Int2X) 
```

### `|=`

``` swift
public static func |= (lhs: inout Int2X, rhs: Int2X) 
```

### `^=`

``` swift
public static func ^= (lhs: inout Int2X, rhs: Int2X) 
```

### `<<=`

``` swift
public static func <<= <RHS>(lhs: inout Int2X, rhs: RHS) where RHS : BinaryInteger 
```

### `>>=`

``` swift
public static func >>= <RHS>(lhs: inout Int2X, rhs: RHS) where RHS : BinaryInteger 
```
