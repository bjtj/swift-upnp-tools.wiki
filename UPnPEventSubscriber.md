# UPnPEventSubscriber

``` swift
public class UPnPEventSubscriber : TimeBase 
```

## Inheritance

[`TimeBase`](./TimeBase)

## Initializers

### `init(service:callbackUrls:timeout:)`

``` swift
public init(service: UPnPService, callbackUrls: [URL], timeout: UInt64 = 1800) 
```

## Properties

### `service`

``` swift
public var service: UPnPService
```

### `url`

``` swift
public var url: URL
```

### `callbackUrls`

``` swift
public var callbackUrls 
```

### `sid`

``` swift
public var sid: String?
```

## Methods

### `subscribe(completeListener:)`

``` swift
public func subscribe(completeListener: ((UPnPEventSubscription) -> Void)? = nil) 
```

### `renewSubscribe()`

``` swift
public func renewSubscribe() 
```

### `unsubscribe()`

``` swift
public func unsubscribe() 
```
