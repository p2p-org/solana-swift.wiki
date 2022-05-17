# RIPEMD

``` swift
public struct RIPEMD 
```

## Methods

### `digest(_:bitlength:)`

``` swift
public static func digest (_ input : Data, bitlength:Int = 160) -> Data 
```

### `pad(_:)`

``` swift
public static func pad(_ data: Data) -> Data 
```

### `getWordsInSection(_:_:)`

``` swift
public static func getWordsInSection(_ data: Data, _ section: Int) -> [UInt32] 
```

### `encodeWords(_:)`

``` swift
public static func encodeWords(_ input: [UInt32]) -> Data 
```

### `digest(_:bitlength:)`

``` swift
public static func digest (_ input : Data, bitlength:Int = 160) -> String 
```

### `hexStringDigest(_:bitlength:)`

``` swift
public static func hexStringDigest (_ input : String, bitlength:Int = 160) -> Data 
```

### `hexStringDigest(_:bitlength:)`

``` swift
public static func hexStringDigest (_ input : String, bitlength:Int = 160) -> String 
```

### `asciiDigest(_:bitlength:)`

``` swift
public static func asciiDigest (_ input : String, bitlength:Int = 160) -> Data 
```

### `asciiDigest(_:bitlength:)`

``` swift
public static func asciiDigest (_ input : String, bitlength:Int = 160) -> String 
```
