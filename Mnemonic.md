# Mnemonic

``` swift
public class Mnemonic 
```

## Inheritance

`Equatable`

## Initializers

### `init(strength:wordlist:)`

``` swift
public init(strength: Int = 256, wordlist: [String] = Wordlists.english) 
```

### `init(phrase:passphrase:)`

``` swift
public init(phrase: [String], passphrase: String = "") throws 
```

### `init(entropy:wordlist:)`

``` swift
public init(entropy: [UInt8], wordlist: [String] = Wordlists.english) throws 
```

## Properties

### `phrase`

``` swift
public let phrase: [String]
```

### `seed`

``` swift
public var seed: [UInt8] 
```

## Methods

### `toMnemonic(_:wordlist:)`

``` swift
public static func toMnemonic(_ bytes: [UInt8], wordlist: [String] = Wordlists.english) throws -> [String] 
```

### `toEntropy(_:wordlist:)`

``` swift
public static func toEntropy(_ phrase: [String], wordlist: [String] = Wordlists.english) throws -> [UInt8] 
```

### `isValid(phrase:wordlist:)`

``` swift
public static func isValid(phrase: [String], wordlist: [String] = Wordlists.english) -> Bool 
```

### `deriveChecksumBits(_:)`

``` swift
public static func deriveChecksumBits(_ bytes: [UInt8]) -> String 
```

## Operators

### `==`

``` swift
public static func == (lhs: Mnemonic, rhs: Mnemonic) -> Bool 
```
