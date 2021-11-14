# UPnPEventSubscription

UPnP Event Subscription Model

``` swift
public class UPnPEventSubscription : TimeBase
```

## Inheritance

[`TimeBase`](./TimeBase)

## Initializers

### `init(service:sid:callbackUrls:timeout:)`

``` swift
public init(service: UPnPService?, sid: String, callbackUrls: [URL] = [], timeout: UInt64 = 1800) 
```

## Properties

### `sid`

SID (Subscription ID)

``` swift
public var sid: String
```

### `callbackUrls`

Callback URLs

``` swift
public var callbackUrls 
```

### `service`

UPnP Service

``` swift
public var service: UPnPService?
```

### `callbackUrlsString`

``` swift
public var callbackUrlsString: String 
```

### `timeoutString`

``` swift
public var timeoutString: String 
```

## Methods

### `generate(service:callbackUrls:)`

``` swift
public static func generate(service: UPnPService, callbackUrls: [URL]) -> UPnPEventSubscription 
```
