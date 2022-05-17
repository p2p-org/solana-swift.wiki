# UInt2X

``` swift
public struct UInt2X<Word:UInt1X>: Hashable, Codable 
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
public typealias Magnitude = UInt2X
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

### `init(hi:lo:)`

``` swift
public init(hi:Word, lo:Word) 
```

### `init(_:)`

``` swift
public init(_ source:UInt2X)
```

### `init(_:)`

``` swift
public init(_ source: Word) 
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

### `lo`

``` swift
public var lo:Word = 0
```

### `hi`

``` swift
public var hi:Word = 0
```

### `isSigned`

``` swift
public static var isSigned: Bool 
```

### `bitWidth`

``` swift
public static var bitWidth: Int 
```

### `min`

``` swift
public static var min:UInt2X 
```

### `max`

``` swift
public static var max:UInt2X 
```

### `magnitude`

``` swift
public var magnitude: UInt2X 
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
public var byteSwapped: UInt2X 
```

## Methods

### `addingReportingOverflow(_:)`

``` swift
public func addingReportingOverflow(_ other: UInt2X) -> (partialValue: UInt2X, overflow: Bool) 
```

### `addingReportingOverflow(_:)`

``` swift
public func addingReportingOverflow(_ other: Word) -> (partialValue: UInt2X, overflow: Bool) 
```

### `subtractingReportingOverflow(_:)`

``` swift
public func subtractingReportingOverflow(_ other: UInt2X) -> (partialValue: UInt2X, overflow: Bool) 
```

### `subtractingReportingOverflow(_:)`

``` swift
public func subtractingReportingOverflow(_ other: Word) -> (partialValue: UInt2X, overflow: Bool) 
```

### `multipliedHalfWidth(by:)`

``` swift
public func multipliedHalfWidth(by other: Word) -> (high: UInt2X, low: Magnitude) 
```

### `multipliedFullWidth(by:)`

``` swift
public func multipliedFullWidth(by other: UInt2X) -> (high: UInt2X, low: Magnitude) 
```

### `multipliedReportingOverflow(by:)`

``` swift
public func multipliedReportingOverflow(by other: UInt2X) -> (partialValue: UInt2X, overflow: Bool) 
```

### `rShifted(_:)`

``` swift
public func rShifted(_ width:Int)->UInt2X 
```

### `lShifted(_:)`

``` swift
public func lShifted(_ width:Int)->UInt2X 
```

### `quotientAndRemainder(dividingBy:)`

``` swift
public func quotientAndRemainder(dividingBy other: Word) -> (quotient: UInt2X, remainder: UInt2X) 
```

### `quotientAndRemainder(dividingBy:)`

``` swift
public func quotientAndRemainder(dividingBy other: UInt2X) -> (quotient: UInt2X, remainder: UInt2X) 
```

### `dividedReportingOverflow(by:)`

``` swift
public func dividedReportingOverflow(by other :UInt2X) -> (partialValue: UInt2X, overflow:Bool) 
```

### `remainderReportingOverflow(dividingBy:)`

``` swift
public func remainderReportingOverflow(dividingBy other :UInt2X) -> (partialValue: UInt2X, overflow:Bool) 
```

### `dividingFullWidth(_:)`

``` swift
public func dividingFullWidth(_ dividend: (high: UInt2X, low: Magnitude)) -> (quotient: UInt2X, remainder: UInt2X) 
```

### `toString(radix:uppercase:)`

``` swift
public func toString(radix:Int=10, uppercase:Bool=false) -> String 
```

### `distance(to:)`

``` swift
public func distance(to other: UInt2X) -> Int 
```

### `advanced(by:)`

``` swift
public func advanced(by n: Int) -> UInt2X 
```

## Operators

### `==`

``` swift
public static func == (_ lhs: UInt2X, _ rhs: UInt2X)->Bool 
```

### `<`

``` swift
public static func < (lhs: UInt2X, rhs: UInt2X) -> Bool 
```

### `~`

``` swift
public static prefix func ~(_ value:UInt2X)->UInt2X 
```

### `+`

``` swift
public static prefix func +(_ value:UInt2X)->UInt2X 
```

### `-`

``` swift
public static prefix func -(_ value:UInt2X)->UInt2X 
```

### `&+`

``` swift
public static func &+(_ lhs:UInt2X, _ rhs:UInt2X)->UInt2X 
```

### `+`

``` swift
public static func +(_ lhs:UInt2X, _ rhs:UInt2X)->UInt2X 
```

### `+`

``` swift
public static func +(_ lhs:UInt2X, _ rhs:Word)->UInt2X 
```

### `+`

``` swift
public static func +(_ lhs:Word, _ rhs:UInt2X)->UInt2X 
```

### `+=`

``` swift
public static func += (lhs: inout UInt2X, rhs: UInt2X) 
```

### `+=`

``` swift
public static func += (lhs: inout UInt2X, rhs: Word) 
```

### `&-`

``` swift
public static func &-(_ lhs:UInt2X, _ rhs:UInt2X)->UInt2X 
```

### `-`

``` swift
public static func -(_ lhs:UInt2X, _ rhs:UInt2X)->UInt2X 
```

### `-`

``` swift
public static func -(_ lhs:UInt2X, _ rhs:Word)->UInt2X 
```

### `-`

``` swift
public static func -(_ lhs:Word, _ rhs:UInt2X)->UInt2X 
```

### `-=`

``` swift
public static func -= (lhs: inout UInt2X, rhs: UInt2X) 
```

### `-=`

``` swift
public static func -= (lhs: inout UInt2X, rhs: Word) 
```

### `&*`

``` swift
public static func &*(lhs: UInt2X, rhs: UInt2X) -> UInt2X 
```

### `&*`

``` swift
public static func &*(lhs: UInt2X, rhs: Word) -> UInt2X 
```

### `&*`

``` swift
public static func &*(lhs: Word, rhs: UInt2X) -> UInt2X 
```

### `*`

``` swift
public static func *(lhs: UInt2X, rhs: UInt2X) -> UInt2X 
```

### `*`

``` swift
public static func *(lhs: UInt2X, rhs: Word) -> UInt2X 
```

### `*`

``` swift
public static func *(lhs: Word, rhs: UInt2X) -> UInt2X 
```

### `*=`

``` swift
public static func *= (lhs: inout UInt2X, rhs: UInt2X) 
```

### `*=`

``` swift
public static func *= (lhs: inout UInt2X, rhs: Word) 
```

### `&>>`

``` swift
public static func &>>(_ lhs:UInt2X, _ rhs:UInt2X)->UInt2X 
```

### `&>>=`

``` swift
public static func &>>=(_ lhs:inout UInt2X, _ rhs:UInt2X) 
```

### `&<<`

``` swift
public static func &<<(_ lhs:UInt2X, _ rhs:UInt2X)->UInt2X 
```

### `&<<=`

``` swift
public static func &<<=(_ lhs:inout UInt2X, _ rhs:UInt2X) 
```

### `/`

``` swift
public static func / (_ lhs:UInt2X, rhs:UInt2X)->UInt2X 
```

### `/=`

``` swift
public static func /= (_ lhs:inout UInt2X, rhs:UInt2X) 
```

### `%`

``` swift
public static func % (_ lhs:UInt2X, rhs:UInt2X)->UInt2X 
```

### `%=`

``` swift
public static func %= (_ lhs:inout UInt2X, rhs:UInt2X) 
```

### `&=`

``` swift
public static func &= (lhs: inout UInt2X, rhs: UInt2X) 
```

### `|=`

``` swift
public static func |= (lhs: inout UInt2X, rhs: UInt2X) 
```

### `^=`

``` swift
public static func ^= (lhs: inout UInt2X<Word>, rhs: UInt2X<Word>) 
```

### `<<=`

``` swift
public static func <<= <RHS>(lhs: inout UInt2X<Word>, rhs: RHS) where RHS : BinaryInteger 
```

### `>>=`

``` swift
public static func >>= <RHS>(lhs: inout UInt2X, rhs: RHS) where RHS : BinaryInteger 
```
