# PublicKey

``` swift
public struct PublicKey: Codable, Equatable, CustomStringConvertible, Hashable 
```

## Inheritance

`BorshCodable`, `Codable`, `CustomStringConvertible`, `Equatable`, `ExpressibleByExtendedGraphemeClusterLiteral`, `ExpressibleByStringLiteral`, `ExpressibleByUnicodeScalarLiteral`, `Hashable`

## Initializers

### `init(stringLiteral:)`

``` swift
public init(stringLiteral value: String) 
```

### `init(unicodeScalarLiteral:)`

``` swift
public init(unicodeScalarLiteral value: String) 
```

### `init(extendedGraphemeClusterLiteral:)`

``` swift
public init(extendedGraphemeClusterLiteral value: String) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

### `init(string:)`

``` swift
public init(string: String?) throws 
```

### `init(data:)`

``` swift
public init(data: Data) throws 
```

### `init(bytes:)`

``` swift
public init(bytes: [UInt8]?) throws 
```

### `init(from:)`

``` swift
public init(from reader: inout BinaryReader) throws 
```

## Properties

### `NULL_PUBLICKEY_BYTES`

``` swift
public static let NULL_PUBLICKEY_BYTES: [UInt8] 
```

### `numberOfBytes`

``` swift
public static let numberOfBytes = 32
```

### `bytes`

``` swift
public let bytes: [UInt8]
```

### `base58EncodedString`

``` swift
public var base58EncodedString: String 
```

### `data`

``` swift
public var data: Data 
```

### `description`

``` swift
public var description: String 
```

### `tokenProgramId`

``` swift
@available(*, deprecated, renamed: "TokenProgram.id")
    static var tokenProgramId: PublicKey 
```

### `sysvarRent`

``` swift
static var sysvarRent: PublicKey 
```

### `programId`

``` swift
@available(*, deprecated, renamed: "SystemProgram.id")
    static var programId: PublicKey 
```

### `wrappedSOLMint`

``` swift
static var wrappedSOLMint: PublicKey 
```

### `solMint`

``` swift
static var solMint: PublicKey 
```

### `swapHostFeeAddress`

``` swift
static var swapHostFeeAddress: PublicKey 
```

### `splAssociatedTokenAccountProgramId`

``` swift
@available(*, deprecated, renamed: "AssociatedTokenProgram.id")
    static var splAssociatedTokenAccountProgramId: PublicKey 
```

### `renBTCMint`

``` swift
static var renBTCMint: PublicKey 
```

### `renBTCMintDevnet`

``` swift
static var renBTCMintDevnet: PublicKey 
```

### `fake`

``` swift
static var fake: PublicKey 
```

### `usdcMint`

``` swift
static var usdcMint: PublicKey 
```

### `usdtMint`

``` swift
static var usdtMint: PublicKey 
```

### `dexPID`

``` swift
static var dexPID: PublicKey 
```

### `serumSwapPID`

``` swift
static var serumSwapPID: PublicKey 
```

### `isUsdx`

``` swift
var isUsdx: Bool 
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```

### `short(numOfSymbolsRevealed:)`

``` swift
public func short(numOfSymbolsRevealed: Int = 4) -> String 
```

### `hash(into:)`

``` swift
public func hash(into hasher: inout Hasher) 
```

### `associatedTokenAddress(walletAddress:tokenMintAddress:)`

``` swift
public static func associatedTokenAddress(
        walletAddress: PublicKey,
        tokenMintAddress: PublicKey
    ) throws -> PublicKey 
```

### `findProgramAddress(seeds:programId:)`

``` swift
public static func findProgramAddress(
        seeds: [Data],
        programId: Self
    ) throws -> (Self, UInt8) 
```

### `createProgramAddress(seeds:programId:)`

``` swift
public static func createProgramAddress(
        seeds: [Data],
        programId: PublicKey
    ) throws -> PublicKey 
```

### `createWithSeed(fromPublicKey:seed:programId:)`

``` swift
public static func createWithSeed(
        fromPublicKey: PublicKey,
        seed: String,
        programId: PublicKey
    ) throws -> PublicKey 
```

### `orcaSwapId(version:)`

``` swift
static func orcaSwapId(version: Int = 2) -> PublicKey 
```

### `serialize(to:)`

``` swift
public func serialize(to writer: inout Data) throws 
```

## Operators

### `==`

``` swift
public static func == (lhs: PublicKey, rhs: PublicKey) -> Bool 
```
