# prepareSendingSPLTokens(account:mintAddress:decimals:from:to:amount:feePayer:transferChecked:lamportsPerSignature:minRentExemption:)

``` swift
public func prepareSendingSPLTokens(
        account: Account,
        mintAddress: String,
        decimals: Decimals,
        from fromPublicKey: String,
        to destinationAddress: String,
        amount: UInt64,
        feePayer: PublicKey? = nil,
        transferChecked: Bool = false,
        lamportsPerSignature: Lamports? = nil,
        minRentExemption mre: Lamports? = nil
    )
```
