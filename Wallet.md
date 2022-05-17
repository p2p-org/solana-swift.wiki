# Wallet

``` swift
public struct Wallet: Hashable 
```

## Inheritance

`Hashable`

## Initializers

### `init(pubkey:lamports:token:)`

``` swift
public init(pubkey: String? = nil, lamports: UInt64? = nil, token: Token) 
```

## Properties

### `pubkey`

``` swift
public var pubkey: String?
```

### `lamports`

``` swift
public var lamports: UInt64?
```

### `token`

``` swift
public var token: Token
```

### `userInfo`

``` swift
public var userInfo: AnyHashable?
```

### `isNativeSOL`

``` swift
public var isNativeSOL: Bool 
```

### `amount`

``` swift
public var amount: Double? 
```

## Methods

### `nativeSolana(pubkey:lamport:)`

``` swift
public static func nativeSolana(
        pubkey: String?,
        lamport: UInt64?
    ) -> Wallet 
```
