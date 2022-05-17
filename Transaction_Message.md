# Transaction.Message

``` swift
public struct Message 
```

## Properties

### `header`

``` swift
public internal(set) var header: Header
```

### `accountKeys`

``` swift
public internal(set) var accountKeys: [PublicKey]
```

### `instructions`

``` swift
public internal(set) var instructions: [CompiledInstruction]
```

## Methods

### `isAccountWritable(index:)`

``` swift
public func isAccountWritable(index: Int) -> Bool 
```

### `isAccountSigner(index:)`

``` swift
public func isAccountSigner(index: Int) -> Bool 
```
