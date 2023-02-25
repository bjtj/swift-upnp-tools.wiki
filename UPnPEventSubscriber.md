# UPnPEventSubscriber

UPnP Event Subscriber

``` swift
public class UPnPEventSubscriber : TimeBase 
```

## Inheritance

[`TimeBase`](./TimeBase)

## Nested Type Aliases

### `subscribeCompletionHandler`

Subscribe Completion Handler

``` swift
public typealias subscribeCompletionHandler = (UPnPEventSubscriber?, Error?) -> Void
```

  - Parameter subscriber

  - Parameter error

### `renewSubscribeCompletionHandler`

Renew subscribe completion handler

``` swift
public typealias renewSubscribeCompletionHandler = (UPnPEventSubscriber?, Error?) -> Void
```

  - Parameter sid

  - Parameter error

### `unsubscribeCompletionHandler`

Unsubscribe completion handler

``` swift
public typealias unsubscribeCompletionHandler = (UPnPEventSubscriber?, Error?) -> Void
```

  - Parameter sid

  - Parameter error

### `eventNotificationHandler`

Notification handler

``` swift
public typealias eventNotificationHandler = (UPnPEventSubscriber?, UPnPEventProperties?, Error?) throws -> Void
```

  - Parameter subscriber

  - Parameter properties

  - Parameter error

## Initializers

### `init?(udn:service:callbackUrls:timeout:userAgent:notificationHandler:)`

``` swift
public init?(udn: String, service: UPnPService, callbackUrls: [URL], timeout: UInt64 = 1800, userAgent: String? = nil, notificationHandler: eventNotificationHandler? = nil) 
```

## Properties

### `status`

Event Subscribe Status

``` swift
public var status: Status = .idle
```

### `error`

error

``` swift
public var error: Error?
```

### `udn`

UDN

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

### `sid`

SID (Subscription ID)

``` swift
public var sid: String?
```

### `userAgent`

``` swift
public var userAgent: String? = nil
```

### `seq`

last seq

``` swift
public var seq: UInt32 = 0
```

## Methods

### `subscribe(completionHandler:)`

Subscribe

``` swift
public func subscribe(completionHandler: (subscribeCompletionHandler)? = nil) 
```

### `renewSubscribe(completionHandler:)`

Review Subscription

``` swift
public func renewSubscribe(completionHandler: renewSubscribeCompletionHandler? = nil) 
```

### `unsubscribe(completionHandler:)`

Unsubscribe

``` swift
public func unsubscribe(completionHandler: unsubscribeCompletionHandler? = nil) 
```

### `onNotification(notificationHandler:)`

set on notification handler

``` swift
public func onNotification(notificationHandler: eventNotificationHandler?) 
```

### `handleNotification(properties:error:)`

handle notification

``` swift
public func handleNotification(properties: UPnPEventProperties?, error: Error?) throws 
```
