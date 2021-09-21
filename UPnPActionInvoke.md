# UPnPActionInvoke

``` swift
public class UPnPActionInvoke 
```

## Initializers

### `init(url:soapRequest:completeHandler:)`

``` swift
public init(url: URL, soapRequest: UPnPSoapRequest, completeHandler: ((UPnPSoapResponse?) -> Void)?) 
```

## Properties

### `url`

``` swift
public var url: URL
```

### `soapRequest`

``` swift
public var soapRequest: UPnPSoapRequest
```

### `completeHandler`

``` swift
public var completeHandler: ((UPnPSoapResponse?) -> Void)?
```

## Methods

### `invoke()`

``` swift
public func invoke() 
```
