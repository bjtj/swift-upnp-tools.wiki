# UPnPActionInvoke

UPnP Action Invoke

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
public var completeHandler: ((UPnPSoapResponse?) -> Void)?
```

## Methods

### `invoke()`

Invoke Action

``` swift
public func invoke() 
```
