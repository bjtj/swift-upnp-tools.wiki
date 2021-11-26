# UPnPActionInvoke

UPnP Action Invoke

``` swift
public class UPnPActionInvoke 
```

## Initializers

### `init(url:soapRequest:completionHandler:)`

``` swift
public init(url: URL, soapRequest: UPnPSoapRequest, completionHandler: (UPnPActionInvokeDelegate)?) 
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

### `completionHandler`

complete handler

``` swift
public var completionHandler: (UPnPActionInvokeDelegate)?
```

## Methods

### `invoke()`

Invoke Action

``` swift
public func invoke() 
```
