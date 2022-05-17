# Extensions on Socket

## Methods

### `urlSession(_:webSocketTask:didOpenWithProtocol:)`

``` swift
public func urlSession(_ session: URLSession, webSocketTask: URLSessionWebSocketTask, didOpenWithProtocol protocol: String?) 
```

### `urlSession(_:webSocketTask:didCloseWith:reason:)`

``` swift
public func urlSession(_ session: URLSession, webSocketTask: URLSessionWebSocketTask, didCloseWith closeCode: URLSessionWebSocketTask.CloseCode, reason: Data?) 
```
