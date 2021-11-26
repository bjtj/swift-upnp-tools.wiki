# UPnPScpdBuilder

UPnP Scpd Builder

``` swift
public class UPnPScpdBuilder 
```

## Initializers

### `init(device:service:completionHandler:)`

``` swift
public init(device: UPnPDevice, service: UPnPService, completionHandler: (scpdBuildCompletionHandler)?) 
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
public var completionHandler: scpdBuildCompletionHandler?
```

## Methods

### `build()`

build

``` swift
public func build() 
```
