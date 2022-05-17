# Types

  - [JSONRPCRequestEncoder](./JSONRPCRequestEncoder):
    JSONRPCRequestEncoder encodes requests of type RequestAPI according to JSONRPC rules
  - [JSONRPCResponseDecoder](./JSONRPCResponseDecoder)
  - [DefaultFeeCalculator](./DefaultFeeCalculator)
  - [Keychain](./Keychain)
  - [BIntMath](./BIntMath)
  - [Mnemonic](./Mnemonic)
  - [Int2XConfig](./Int2XConfig)
  - [APIClientError](./APIClientError)
  - [Keychain.KeyDerivationError](./Keychain_KeyDerivationError)
  - [RIPEMD.Block.K](./RIPEMD_Block_K)
  - [RIPEMD.Block.r](./RIPEMD_Block_r)
  - [RIPEMD.Block.s](./RIPEMD_Block_s)
  - [Mnemonic.Error](./Mnemonic_Error)
  - [BorshDecodingError](./BorshDecodingError)
  - [Ed25519HDKey.Error](./Ed25519HDKey_Error)
  - [Account.Meta.CodingKeys](./Account_Meta_CodingKeys)
  - [BufferLayoutError](./BufferLayoutError)
  - [DerivablePath.DerivableType](./DerivablePath_DerivableType)
  - [Network](./Network)
  - [SolanaError](./SolanaError)
  - [WrappingToken](./WrappingToken)
  - [TransactionStatus](./TransactionStatus)
  - [AssociatedTokenProgram](./AssociatedTokenProgram)
  - [OwnerValidationProgram](./OwnerValidationProgram)
  - [SystemProgram](./SystemProgram)
  - [TokenProgram](./TokenProgram)
  - [TokenSwapProgram](./TokenSwapProgram)
  - [SocketError](./SocketError)
  - [SocketEntity](./SocketEntity)
  - [SocketAction](./SocketAction)
  - [TokensListParserError](./TokensListParserError)
  - [JSONRPCAPIClientRequest](./JSONRPCAPIClientRequest)
  - [AnyResponse](./AnyResponse):
    Class is used to wrap Entity to not be responsible from a concrete type
  - [JSONRPCResponse](./JSONRPCResponse)
  - [RIPEMD.Block](./RIPEMD_Block)
  - [RIPEMD](./RIPEMD)
  - [BInt](./BInt):
    BInt is an arbitrary precision integer value type. It stores a number in base 2^64 notation
    as an array. Each element of the array is called a limb, which is of type UInt64, the whole
    array is called limbs and has the type \[UInt64\]. A boolean sign variable determines if the
    number is positive or negative. If sign == true, then the number is smaller than 0,
    otherwise it is greater or equal to 0. It stores the 64 bit digits in little endian, that
    is, the least significant digit is stored in the array index 0:
  - [BDouble](./BDouble)
  - [Wordlists](./Wordlists)
  - [Base58](./Base58)
  - [BinaryReader](./BinaryReader)
  - [Ed25519HDKey](./Ed25519HDKey)
  - [Ed25519HDKey.Keys](./Ed25519HDKey_Keys)
  - [Int2X](./Int2X)
  - [UInt2X](./UInt2X)
  - [AnyDecodable](./AnyDecodable)
  - [AnyEncodable](./AnyEncodable):
    A type-erased `Encodable` value.
  - [APIEndPoint](./APIEndPoint)
  - [Account.Meta](./Account_Meta)
  - [AccountInstructions](./AccountInstructions)
  - [AccountInfo](./AccountInfo)
  - [EmptyInfo](./EmptyInfo)
  - [Mint](./Mint)
  - [TokenSwapInfo](./TokenSwapInfo)
  - [ConfirmedTransaction](./ConfirmedTransaction)
  - [ConfirmedTransaction.Message](./ConfirmedTransaction_Message)
  - [ParsedInstruction](./ParsedInstruction)
  - [DerivablePath](./DerivablePath)
  - [FeeAmount](./FeeAmount)
  - [FeeAmount.OtherFee](./FeeAmount_OtherFee)
  - [Response](./Response)
  - [SocketParams](./SocketParams)
  - [ResponseError](./ResponseError)
  - [ResponseErrorData](./ResponseErrorData)
  - [Rpc](./Rpc)
  - [Context](./Context)
  - [BlockCommitment](./BlockCommitment)
  - [ClusterNodes](./ClusterNodes)
  - [ConfirmedBlock](./ConfirmedBlock)
  - [Reward](./Reward)
  - [EpochInfo](./EpochInfo)
  - [EpochSchedule](./EpochSchedule)
  - [Fee](./Fee)
  - [FeeCalculatorResponse](./FeeCalculatorResponse)
  - [FeeRateGovernor](./FeeRateGovernor)
  - [Identity](./Identity)
  - [InflationGovernor](./InflationGovernor)
  - [InflationRate](./InflationRate)
  - [LargestAccount](./LargestAccount)
  - [ProgramAccounts](./ProgramAccounts)
  - [ProgramAccount](./ProgramAccount)
  - [BufferInfo](./BufferInfo)
  - [BufferInfoParsed](./BufferInfoParsed)
  - [PerformanceSample](./PerformanceSample)
  - [SignatureInfo](./SignatureInfo)
  - [SignatureStatus](./SignatureStatus)
  - [TransactionInfo](./TransactionInfo)
  - [TransactionMeta](./TransactionMeta)
  - [ErrorDetail](./ErrorDetail)
  - [InnerInstruction](./InnerInstruction)
  - [TokenBalance](./TokenBalance)
  - [SimulationResult](./SimulationResult)
  - [StakeActivation](./StakeActivation)
  - [Supply](./Supply)
  - [TokenAccountBalance](./TokenAccountBalance)
  - [TokenAccount](./TokenAccount)
  - [TokenAmount](./TokenAmount)
  - [Version](./Version)
  - [VoteAccounts](./VoteAccounts)
  - [VoteAccount](./VoteAccount)
  - [Pool](./Pool)
  - [PreparedTransaction](./PreparedTransaction)
  - [PublicKey](./PublicKey)
  - [EncodableWrapper](./EncodableWrapper)
  - [RequestAPI](./RequestAPI)
  - [Transfer](./Transfer)
  - [OwnerInfoParams](./OwnerInfoParams)
  - [RequestConfiguration](./RequestConfiguration)
  - [DataSlice](./DataSlice)
  - [Transaction.Message](./Transaction_Message)
  - [Transaction.Message.Header](./Transaction_Message_Header)
  - [Transaction.Message.CompiledInstruction](./Transaction_Message_CompiledInstruction)
  - [Transaction](./Transaction)
  - [Transaction.Signature](./Transaction_Signature)
  - [SwapResponse](./SwapResponse)
  - [Throwable](./Throwable)
  - [TokenTag](./TokenTag)
  - [Token](./Token)
  - [TokenExtensions](./TokenExtensions)
  - [TransactionInstruction](./TransactionInstruction)
  - [Wallet](./Wallet)
  - [SystemProgram.Index](./SystemProgram_Index)
  - [TokenProgram.Index](./TokenProgram_Index)
  - [SocketLogsNotificationData](./SocketLogsNotificationData)
  - [SocketMethod](./SocketMethod)
  - [SocketSignatureNotificationData](./SocketSignatureNotificationData)
  - [SocketTokenAccountNotificationData](./SocketTokenAccountNotificationData)
  - [SocketTokenAccountNotificationDataParsed](./SocketTokenAccountNotificationDataParsed)
  - [SocketTokenAccountNotificationDataInfo](./SocketTokenAccountNotificationDataInfo)

# Protocols

  - [APIClientRequest](./APIClientRequest)
  - [APIClientRequestEncoder](./APIClientRequestEncoder):
    Encoder used to encode request in able to use with the transport
  - [APIClientResponse](./APIClientResponse)
  - [SolanaAccountStorage](./SolanaAccountStorage)
  - [FeeCalculator](./FeeCalculator)
  - [BorshDeserializable](./BorshDeserializable)
  - [BorshSerializable](./BorshSerializable)
  - [BytesEncodable](./BytesEncodable)
  - [BufferLayout](./BufferLayout)
  - [SolanaBasicProgram](./SolanaBasicProgram)
  - [WebSocketTaskProvider](./WebSocketTaskProvider):
    The abstract websocket task provider, default is URLSession
  - [SolanaSocketEventsDelegate](./SolanaSocketEventsDelegate):
    Delegate for listening socket's events

# Global Typealiases

  - [ResponseDecoder](./ResponseDecoder)
  - [RequestEncoder](./RequestEncoder)
  - [Bignum](./Bignum):
    Bignum compatibility alias for BInt
  - [BorshCodable](./BorshCodable)
  - [Int1X](./Int1X)
  - [Int128](./Int128)
  - [Int256](./Int256)
  - [Int512](./Int512)
  - [Int1024](./Int1024)
  - [UInt1X](./UInt1X)
  - [UInt128](./UInt128)
  - [UInt256](./UInt256)
  - [UInt512](./UInt512)
  - [UInt1024](./UInt1024)
  - [TransactionID](./TransactionID)
  - [Lamports](./Lamports)
  - [Decimals](./Decimals)
  - [TransactionError](./TransactionError)
  - [Commitment](./Commitment)
  - [SPLTokenDestinationAddress](./SPLTokenDestinationAddress)
  - [SocketLogsNotification](./SocketLogsNotification)
  - [SocketNativeAccountNotification](./SocketNativeAccountNotification)
  - [SocketProgramAccountNotification](./SocketProgramAccountNotification)
  - [SocketSignatureNotification](./SocketSignatureNotification)
  - [SocketSubscriptionResponse](./SocketSubscriptionResponse)
  - [SocketTokenAccountNotification](./SocketTokenAccountNotification)
  - [SocketUnsubscriptionResponse](./SocketUnsubscriptionResponse)

# Global Functions

  - [getMinimumBalanceForRentExemption(span:​)](./getMinimumBalanceForRentExemption\(span_\))
  - [getRecentBlockhash()](./getRecentBlockhash\(\))
  - [observeSignatureStatus(signature:​)](./observeSignatureStatus\(signature_\))
  - [getMultipleMintDatas(mintAddresses:​programId:​)](./getMultipleMintDatas\(mintAddresses_programId_\))
  - [checkIfAssociatedTokenAccountExists(owner:​mint:​)](./checkIfAssociatedTokenAccountExists\(owner_mint_\))
  - [checkAccountValidation(account:​)](./checkAccountValidation\(account_\)):
    Method checks account validation
  - [findSPLTokenDestinationAddress(mintAddress:​destinationAddress:​)](./findSPLTokenDestinationAddress\(mintAddress_destinationAddress_\))
  - [getTokenWallets(account:​tokensRepository:​)](./getTokenWallets\(account_tokensRepository_\)):
    Method retrieves token wallets
  - [getAccountInfo(account:​)](./getAccountInfo\(account_\))
  - [getBlockHeight()](./getBlockHeight\(\))
  - [getConfirmedBlocksWithLimit(startSlot:​limit:​)](./getConfirmedBlocksWithLimit\(startSlot_limit_\))
  - [getBalance(account:​commitment:​)](./getBalance\(account_commitment_\))
  - [getBlockCommitment(block:​)](./getBlockCommitment\(block_\))
  - [getBlockTime(block:​)](./getBlockTime\(block_\))
  - [getClusterNodes()](./getClusterNodes\(\))
  - [getConfirmedBlock(slot:​encoding:​)](./getConfirmedBlock\(slot_encoding_\))
  - [getConfirmedSignaturesForAddress(account:​startSlot:​endSlot:​)](./getConfirmedSignaturesForAddress\(account_startSlot_endSlot_\))
  - [getTransaction(transactionSignature:​)](./getTransaction\(transactionSignature_\))
  - [getEpochInfo(commitment:​)](./getEpochInfo\(commitment_\))
  - [getFees(commitment:​)](./getFees\(commitment_\))
  - [getMinimumBalanceForRentExemption(dataLength:​commitment:​)](./getMinimumBalanceForRentExemption\(dataLength_commitment_\))
  - [getRecentBlockhash(commitment:​)](./getRecentBlockhash\(commitment_\))
  - [getSignatureStatuses(signatures:​configs:​)](./getSignatureStatuses\(signatures_configs_\))
  - [getSignatureStatus(signature:​configs:​)](./getSignatureStatus\(signature_configs_\))
  - [getTokenAccountBalance(pubkey:​commitment:​)](./getTokenAccountBalance\(pubkey_commitment_\))
  - [getTokenAccountsByDelegate(pubkey:​mint:​programId:​configs:​)](./getTokenAccountsByDelegate\(pubkey_mint_programId_configs_\))
  - [getTokenAccountsByOwner(pubkey:​params:​configs:​)](./getTokenAccountsByOwner\(pubkey_params_configs_\))
  - [getTokenLargestAccounts(pubkey:​commitment:​)](./getTokenLargestAccounts\(pubkey_commitment_\))
  - [getTokenSupply(pubkey:​commitment:​)](./getTokenSupply\(pubkey_commitment_\))
  - [getVersion()](./getVersion\(\))
  - [getVoteAccounts(commitment:​)](./getVoteAccounts\(commitment_\))
  - [minimumLedgerSlot()](./minimumLedgerSlot\(\))
  - [requestAirdrop(account:​lamports:​commitment:​)](./requestAirdrop\(account_lamports_commitment_\))
  - [sendTransaction(transaction:​configs:​)](./sendTransaction\(transaction_configs_\))
  - [simulateTransaction(transaction:​configs:​)](./simulateTransaction\(transaction_configs_\))
  - [observeSignatureStatus(signature:​timeout:​delay:​)](./observeSignatureStatus\(signature_timeout_delay_\))
  - [setLogFilter(filter:​)](./setLogFilter\(filter_\))
  - [validatorExit()](./validatorExit\(\))
  - [getMultipleAccounts(pubkeys:​)](./getMultipleAccounts\(pubkeys_\))
  - [request(with:​)](./request\(with_\))
  - [request(with:​)](./request\(with_\))
  - [prepareCreatingWSOLAccountAndCloseWhenDone(from:​amount:​payer:​minRentExemption:​)](./prepareCreatingWSOLAccountAndCloseWhenDone\(from_amount_payer_minRentExemption_\)):
    Prepare instructions for creating WSOL account and close it after finishing transaction
    to return funds back to native SOL account
  - [prepareForCreatingAssociatedTokenAccount(owner:​mint:​feePayer:​closeAfterward:​)](./prepareForCreatingAssociatedTokenAccount\(owner_mint_feePayer_closeAfterward_\)):
    Prepare instructions for creating associated token account and close if needed
  - [prepareTransaction(instructions:​signers:​feePayer:​feeCalculator:​)](./prepareTransaction\(instructions_signers_feePayer_feeCalculator_\))
  - [prepareSendingNativeSOL(from:​to:​amount:​feePayer:​)](./prepareSendingNativeSOL\(from_to_amount_feePayer_\)):
    Create prepared transaction for sending SOL
  - [prepareSendingSPLTokens(account:​mintAddress:​decimals:​from:​to:​amount:​feePayer:​transferChecked:​lamportsPerSignature:​minRentExemption:​)](./prepareSendingSPLTokens\(account_mintAddress_decimals_from_to_amount_feePayer_transferChecked_lamportsPerSignature_minRentExemption_\))
  - [abs(\_:​)](./abs\(__\))
  - [sha256(data:​)](./sha256\(data_\))
  - [sendTransaction(preparedTransaction:​)](./sendTransaction\(preparedTransaction_\))
  - [simulateTransaction(preparedTransaction:​)](./simulateTransaction\(preparedTransaction_\))
  - [requestData(request:​)](./requestData\(request_\))
  - [connect()](./connect\(\)):
    Connect to socket
  - [disconnect()](./disconnect\(\)):
    Disconnect from socket
  - [subscribe(type:​params:​commitment:​)](./subscribe\(type_params_commitment_\)):
    Subscribe to an entity ('account', 'program', 'signature', for example)
  - [unsubscribe(type:​socketId:​)](./unsubscribe\(type_socketId_\)):
    Unsubscribe to an entity ('account', 'program', 'signature', for example)
  - [parse(network:​)](./parse\(network_\))
  - [getTokensList(useCache:​)](./getTokensList\(useCache_\)):
    Returns all tokens

# Global Variables

  - [endpoint](./endpoint)
  - [apiClient](./apiClient)
  - [phrase](./phrase)
  - [publicKey](./publicKey)
  - [secretKey](./secretKey)
  - [isConnected](./isConnected):
    Connection status of the socket
  - [delegate](./delegate):
    Delegation

# Operators

  - [~\<\<](./~__)
  - [?\!](./_!)
  - [\>\>\>](./___)
  - [\*\*](./__)

# Extensions

  - [Account](./Account)
  - [Array](./Array)
  - [Bool](./Bool)
  - [Data](./Data)
  - [Dictionary](./Dictionary)
  - [Double](./Double)
  - [Error](./Error)
  - [FixedWidthInteger](./FixedWidthInteger)
  - [Float32](./Float32)
  - [Float64](./Float64)
  - [Int](./Int)
  - [NSRegularExpression](./NSRegularExpression)
  - [RawRepresentable](./RawRepresentable)
  - [Set](./Set)
  - [Socket](./Socket)
  - [SocketLogsNotification](./SocketLogsNotification)
  - [SocketNativeAccountNotification](./SocketNativeAccountNotification)
  - [SocketProgramAccountNotification](./SocketProgramAccountNotification)
  - [SocketSignatureNotification](./SocketSignatureNotification)
  - [SocketTokenAccountNotification](./SocketTokenAccountNotification)
  - [String](./String)
  - [StringProtocol](./StringProtocol)
  - [UInt32](./UInt32)
  - [UInt64](./UInt64)
  - [UInt8](./UInt8)
  - [URLRequest](./URLRequest)
  - [URLSession](./URLSession)
