# TokenProgram

``` swift
public enum TokenProgram: SolanaBasicProgram 
```

## Inheritance

[`SolanaBasicProgram`](./SolanaBasicProgram)

## Properties

### `id`

``` swift
public static var id: PublicKey 
```

## Methods

### `initializeMintInstruction(mint:decimals:authority:freezeAuthority:)`

``` swift
public static func initializeMintInstruction(
        mint: PublicKey,
        decimals: UInt8,
        authority: PublicKey,
        freezeAuthority: PublicKey?
    ) -> TransactionInstruction 
```

### `initializeAccountInstruction(account:mint:owner:)`

``` swift
public static func initializeAccountInstruction(
        account: PublicKey,
        mint: PublicKey,
        owner: PublicKey
    ) -> TransactionInstruction 
```

### `transferInstruction(source:destination:owner:amount:)`

``` swift
public static func transferInstruction(
        source: PublicKey,
        destination: PublicKey,
        owner: PublicKey,
        amount: UInt64
    ) -> TransactionInstruction 
```

### `transferCheckedInstruction(source:mint:destination:owner:multiSigners:amount:decimals:)`

``` swift
public static func transferCheckedInstruction(
        source: PublicKey,
        mint: PublicKey,
        destination: PublicKey,
        owner: PublicKey,
        multiSigners: [PublicKey],
        amount: Lamports,
        decimals: Decimals
    ) -> TransactionInstruction 
```

### `burnCheckedInstruction(mint:account:owner:amount:decimals:)`

``` swift
public static func burnCheckedInstruction(
        mint: PublicKey,
        account: PublicKey,
        owner: PublicKey,
        amount: UInt64,
        decimals: UInt8
    ) -> TransactionInstruction 
```

### `approveInstruction(account:delegate:owner:multiSigners:amount:)`

``` swift
public static func approveInstruction(
        account: PublicKey,
        delegate: PublicKey,
        owner: PublicKey,
        multiSigners: [Account],
        amount: UInt64
    ) -> TransactionInstruction 
```

### `mintToInstruction(mint:destination:authority:amount:)`

``` swift
public static func mintToInstruction(
        mint: PublicKey,
        destination: PublicKey,
        authority: PublicKey,
        amount: UInt64
    ) -> TransactionInstruction 
```

### `closeAccountInstruction(account:destination:owner:)`

``` swift
public static func closeAccountInstruction(
        account: PublicKey,
        destination: PublicKey,
        owner: PublicKey
    ) -> TransactionInstruction 
```

### `closeAccountInstruction(account:destination:owner:signers:)`

``` swift
public static func closeAccountInstruction(
        account: PublicKey,
        destination: PublicKey,
        owner: PublicKey,
        signers: [PublicKey]
    ) -> TransactionInstruction 
```
