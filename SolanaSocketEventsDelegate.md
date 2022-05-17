# SolanaSocketEventsDelegate

Delegate for listening socket's events

``` swift
public protocol SolanaSocketEventsDelegate: AnyObject 
```

## Inheritance

`AnyObject`

## Requirements

### connected()

``` swift
func connected()
```

### nativeAccountNotification(notification:​)

``` swift
func nativeAccountNotification(notification: SocketNativeAccountNotification)
```

### tokenAccountNotification(notification:​)

``` swift
func tokenAccountNotification(notification: SocketTokenAccountNotification)
```

### programNotification(notification:​)

``` swift
func programNotification(notification: SocketProgramAccountNotification)
```

### signatureNotification(notification:​)

``` swift
func signatureNotification(notification: SocketSignatureNotification)
```

### logsNotification(notification:​)

``` swift
func logsNotification(notification: SocketLogsNotification)
```

### unsubscribed(id:​)

``` swift
func unsubscribed(id: String)
```

### subscribed(socketId:​id:​)

``` swift
func subscribed(socketId: UInt64, id: String)
```

### disconnected(reason:​code:​)

``` swift
func disconnected(reason: String, code: Int)
```

### error(error:​)

``` swift
func error(error: Error?)
```
