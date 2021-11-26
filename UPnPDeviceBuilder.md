# UPnPDeviceBuilder

UPnP Device Builder

``` swift
public class UPnPDeviceBuilder 
```

## Initializers

### `init(delegate:scpdCompletionHandler:)`

``` swift
public init(delegate: UPnPDeviceBuilderDelegate?, scpdCompletionHandler: (scpdBuildCompletionHandler)?) 
```

## Properties

### `delegate`

delegate

``` swift
public var delegate: UPnPDeviceBuilderDelegate?
```

### `scpdCompletionHandler`

scpd handler

``` swift
public var scpdCompletionHandler: (scpdBuildCompletionHandler)?
```

## Methods

### `build(url:)`

build from url

``` swift
public func build(url: URL) 
```
