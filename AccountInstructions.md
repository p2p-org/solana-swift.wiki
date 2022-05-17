# AccountInstructions

``` swift
public struct AccountInstructions 
```

## Initializers

### `init(account:instructions:cleanupInstructions:signers:newWalletPubkey:secretKey:)`

``` swift
public init(
        account: PublicKey,
        instructions: [TransactionInstruction] = [],
        cleanupInstructions: [TransactionInstruction] = [],
        signers: [Account] = [],
        newWalletPubkey: String? = nil,
        secretKey: Data? = nil
    ) 
```

## Properties

### `account`

``` swift
public let account: PublicKey
```

### `instructions`

``` swift
public var instructions: [TransactionInstruction]
```

### `cleanupInstructions`

``` swift
public var cleanupInstructions: [TransactionInstruction]
```

### `signers`

``` swift
public let signers: [Account]
```
