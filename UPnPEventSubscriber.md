# UPnPEventSubscriber

UPnP Event Subscriber

``` swift
public class UPnPEventSubscriber : TimeBase 
```

## Inheritance

[`TimeBase`](./TimeBase)

## Initializers

### `init?(udn:service:callbackUrls:timeout:)`

``` swift
public init?(udn: String, service: UPnPService, callbackUrls: [URL], timeout: UInt64 = 1800) 
```

## Properties

### `udn`

``` swift
public var udn: String
```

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

### `subscription`

Event Subscription

``` swift
public var subscription: UPnPEventSubscription?
```

### `sid`

SID (Subscription ID)

``` swift
public var sid: String?
```

## Methods

### `subscribe(completionHandler:)`

Subscribe

``` swift
public func subscribe(completionHandler: (eventSubscribeCompleteHandler)? = nil) 
```

### `renewSubscribe(completionHandler:)`

Review Subscription

``` swift
public func renewSubscribe(completionHandler: eventRenewSubscribeCompleteHandler? = nil) 
```

### `unsubscribe(completionHandler:)`

Unsubscribe

``` swift
public func unsubscribe(completionHandler: eventUnsubscribeCompleteHandler? = nil) 
```
