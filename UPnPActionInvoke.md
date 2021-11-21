# UPnPActionInvoke

UPnP Action Invoke

``` swift
public class UPnPActionInvoke 
```

## Initializers

### `init(url:soapRequest:completeHandler:)`

``` swift
public init(url: URL, soapRequest: UPnPSoapRequest, completeHandler: (UPnPActionInvokeDelegate)?) 
```

## Properties

### `url`

url to request

``` swift
public var url: URL
```

### `soapRequest`

soap request

``` swift
public var soapRequest: UPnPSoapRequest
```

### `completeHandler`

complete handler

``` swift
public var completeHandler: (UPnPActionInvokeDelegate)?
```

## Methods

### `invoke()`

Invoke Action

``` swift
public func invoke() 
```
