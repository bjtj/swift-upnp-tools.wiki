# UPnPDeviceBuilder

UPnP Device Builder

``` swift
public class UPnPDeviceBuilder 
```

## Initializers

### `init(delegate:scpdHandler:)`

``` swift
public init(delegate: UPnPDeviceBuilderDelegate?, scpdHandler: ((UPnPService, UPnPScpd) -> Void)?) 
```

## Properties

### `delegate`

delegate

``` swift
public var delegate: UPnPDeviceBuilderDelegate?
```

### `scpdHandler`

``` swift
public var scpdHandler: ((UPnPService, UPnPScpd) -> Void)?
```

## Methods

### `build(url:)`

build from url

``` swift
public func build(url: URL) 
```
