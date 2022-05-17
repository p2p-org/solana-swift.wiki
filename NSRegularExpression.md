# Extensions on NSRegularExpression

## Properties

### `publicKey`

``` swift
public static let publicKey = try! NSRegularExpression(pattern: #"^[1-9A-HJ-NP-Za-km-z]{32,44}$"#)
```

## Methods

### `matches(_:)`

``` swift
public func matches(_ string: String) -> Bool 
```
