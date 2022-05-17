# SystemProgram

``` swift
public enum SystemProgram: SolanaBasicProgram 
```

## Inheritance

[`SolanaBasicProgram`](./SolanaBasicProgram)

## Properties

### `id`

``` swift
public static var id: PublicKey 
```

## Methods

### `createAccountInstruction(from:toNewPubkey:lamports:space:programId:)`

``` swift
public static func createAccountInstruction(
        from fromPublicKey: PublicKey,
        toNewPubkey newPubkey: PublicKey,
        lamports: UInt64,
        space: UInt64,
        programId: PublicKey
    ) -> TransactionInstruction 
```

### `transferInstruction(from:to:lamports:)`

``` swift
public static func transferInstruction(
        from fromPublicKey: PublicKey,
        to toPublicKey: PublicKey,
        lamports: UInt64
    ) -> TransactionInstruction 
```
