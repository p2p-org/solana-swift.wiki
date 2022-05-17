# subscribe(type:params:commitment:)

Subscribe to an entity ('account', 'program', 'signature', for example)

``` swift
@discardableResult public func subscribe<T: Encodable>(type entity: SocketEntity, params: T, commitment: String)
```

## Parameters

  - type: type of entity, '.account', '.program',...
  - params: params to be sent

## Returns

id of the request
