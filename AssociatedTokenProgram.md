# AssociatedTokenProgram

``` swift
public enum AssociatedTokenProgram: SolanaBasicProgram 
```

## Inheritance

[`SolanaBasicProgram`](./SolanaBasicProgram)

## Properties

### `id`

``` swift
public static var id: PublicKey 
```

## Methods

### `createAssociatedTokenAccountInstruction(mint:owner:payer:)`

``` swift
public static func createAssociatedTokenAccountInstruction(
        mint: PublicKey,
        owner: PublicKey,
        payer: PublicKey
    ) throws -> TransactionInstruction 
```
