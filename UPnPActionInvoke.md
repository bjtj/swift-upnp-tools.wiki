# UPnPActionInvoke

UPnP Action Invoke

``` swift
public class UPnPActionInvoke 
```

## Nested Type Aliases

### `invokeCompletionHandler`

action invoke completion handler

``` swift
public typealias invokeCompletionHandler = ((UPnPSoapResponse?, Error?) -> Void)
```

  - Parameter upnp soap response

  - Parameter error

## Initializers

### `init(url:soapRequest:completionHandler:)`

``` swift
public init(url: URL, soapRequest: UPnPSoapRequest, completionHandler: (invokeCompletionHandler)?) 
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
public var completionHandler: (invokeCompletionHandler)?
```

## Methods

### `invoke()`

Invoke Action

``` swift
public func invoke() 
```
