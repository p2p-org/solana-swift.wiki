# SolanaError

``` swift
public enum SolanaError: Swift.Error, Equatable 
```

## Inheritance

`Equatable`, `Swift.Error`

## Enumeration Cases

### `unauthorized`

``` swift
case unauthorized
```

### `notFound`

``` swift
case notFound
```

### `assertionFailed`

``` swift
case assertionFailed
```

### `invalidRequest`

``` swift
case invalidRequest(reason: String? = nil)
```

### `invalidResponse`

``` swift
case invalidResponse(ResponseError)
```

### `transactionError`

``` swift
case transactionError(ErrorDetail, logs: [String])
```

### `socket`

``` swift
case socket(Swift.Error)
```

### `other`

``` swift
case other(String)
```

### `unknown`

``` swift
case unknown
```

## Properties

### `couldNotRetrieveAccountInfo`

``` swift
public static var couldNotRetrieveAccountInfo: Self 
```

### `couldNotRetrieveBuffer`

``` swift
public static var couldNotRetrieveBuffer: Self 
```

## Operators

### `==`

``` swift
public static func == (lhs: SolanaError, rhs: SolanaError) -> Bool 
```
