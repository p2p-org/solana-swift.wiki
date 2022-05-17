# WebSocketTaskProvider

The abstract websocket task provider, default is URLSession

``` swift
public protocol WebSocketTaskProvider 
```

## Requirements

### init(configuration:​delegate:​delegateQueue:​)

``` swift
init(configuration: URLSessionConfiguration, delegate: URLSessionDelegate?, delegateQueue queue: OperationQueue?)
```

### createWebSocketTask(with:​)

``` swift
func createWebSocketTask(with url: URL) -> WebSocketTask
```
