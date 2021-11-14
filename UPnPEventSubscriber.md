# UPnPEventSubscriber

UPnP Event Subscriber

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

UPnP Service

``` swift
public var service: UPnPService
```

### `url`

Url

``` swift
public var url: URL
```

### `callbackUrls`

Callback Urls

``` swift
public var callbackUrls 
```

### `sid`

SID (Subscription ID)

``` swift
public var sid: String?
```

## Methods

### `subscribe(completeListener:)`

Subscribe

``` swift
public func subscribe(completeListener: ((UPnPEventSubscription) -> Void)? = nil) 
```

### `renewSubscribe()`

Review Subscription

``` swift
public func renewSubscribe() 
```

### `unsubscribe()`

Unsubscribe

``` swift
public func unsubscribe() 
```
