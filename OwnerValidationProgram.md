# OwnerValidationProgram

``` swift
public enum OwnerValidationProgram: SolanaBasicProgram 
```

## Inheritance

[`SolanaBasicProgram`](./SolanaBasicProgram)

## Properties

### `id`

``` swift
public static var id: PublicKey 
```

## Methods

### `assertOwnerInstruction(account:programId:)`

``` swift
public static func assertOwnerInstruction(
        account: PublicKey,
        programId: PublicKey
    ) -> TransactionInstruction 
```
