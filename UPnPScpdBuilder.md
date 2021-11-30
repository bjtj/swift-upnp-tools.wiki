# UPnPScpdBuilder

UPnP Scpd Builder

``` swift
public class UPnPScpdBuilder 
```

## Nested Type Aliases

### `completionHandler`

UPnP Scpd Builder Delegate

``` swift
public typealias completionHandler = (UPnPDevice?, UPnPService?, UPnPScpd?, Error?) -> Void
```

  - Parameter device

  - Parameter service

  - Parameter scpd

  - Parameter error

## Initializers

### `init(device:service:completionHandler:)`

``` swift
public init(device: UPnPDevice, service: UPnPService, completionHandler: (completionHandler)?) 
```

## Properties

### `device`

UPnP Device

``` swift
public var device: UPnPDevice
```

### `service`

UPnP Service

``` swift
public var service: UPnPService
```

### `completionHandler`

Scpd Handler

``` swift
public var completionHandler: completionHandler?
```

## Methods

### `build()`

build

``` swift
public func build() 
```
