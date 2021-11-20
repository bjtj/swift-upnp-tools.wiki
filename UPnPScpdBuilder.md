# UPnPScpdBuilder

UPnP Scpd Builder

``` swift
public class UPnPScpdBuilder 
```

## Initializers

### `init(service:scpdHandler:)`

``` swift
public init(service: UPnPService, scpdHandler: ((UPnPService, UPnPScpd) -> Void)?) 
```

## Properties

### `service`

UPnP Service

``` swift
public var service: UPnPService
```

### `scpdHandler`

Scpd Handler

``` swift
public var scpdHandler: ((UPnPService, UPnPScpd) -> Void)?
```

## Methods

### `build()`

build

``` swift
public func build() 
```
