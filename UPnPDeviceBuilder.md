# UPnPDeviceBuilder

UPnP Device Builder

``` swift
public class UPnPDeviceBuilder 
```

## Initializers

### `init(delegate:userAgent:scpdCompletionHandler:)`

``` swift
public init(delegate: UPnPDeviceBuilderDelegate?, userAgent: String? = nil, scpdCompletionHandler: (UPnPScpdBuilder.completionHandler)?) 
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
public var scpdCompletionHandler: (UPnPScpdBuilder.completionHandler)?
```

### `userAgent`

user agent

``` swift
public var userAgent: String?
```

## Methods

### `build(url:)`

build from url

``` swift
public func build(url: URL) 
```
