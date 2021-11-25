# UPnPServer

UPnP Server Implementation

``` swift
public class UPnPServer : HttpRequestHandlerDelegate 
```

## Inheritance

`HttpRequestHandlerDelegate`

## Initializers

### `init(httpServerBindHostname:httpServerBindPort:)`

``` swift
public init(httpServerBindHostname: String? = nil, httpServerBindPort: Int = 0) 
```

## Properties

### `hostname`

http server hostname

``` swift
public var hostname: String?
```

### `port`

http server bind port

``` swift
public var port: Int
```

### `httpServer`

http server

``` swift
public var httpServer: HttpServer?
```

### `ssdpReceiver`

ssdp receiver

``` swift
public var ssdpReceiver: SSDPReceiver?
```

### `devices`

upnp devices

``` swift
public var devices 
```

### `subscriptions`

subscriptions

``` swift
public var subscriptions 
```

## Methods

### `getEventSubscriptions(service:)`

Get Event Subcscriptions with service

``` swift
public func getEventSubscriptions(service: UPnPService) -> [UPnPEventSubscription] 
```

### `registerDevice(device:)`

Register Devcie

``` swift
public func registerDevice(device: UPnPDevice) 
```

### `unregisterDevice(device:)`

Unregister Device

``` swift
public func unregisterDevice(device: UPnPDevice) 
```

### `getDevice(udn:)`

Get Device with udn

``` swift
public func getDevice(udn: String) -> UPnPDevice? 
```

### `activate(udn:)`

Activate device with UDN

``` swift
public func activate(udn: String) 
```

### `activate(device:location:)`

``` swift
public class func activate(device: UPnPDevice, location: String) 
```

### `deactivate(udn:)`

Deactivate device with UDN

``` swift
public func deactivate(udn: String) 
```

### `deactivate(device:)`

Deactivate device with device

``` swift
public class func deactivate(device: UPnPDevice) 
```

### `notifyByebye(usn:)`

Notify Byebye

``` swift
public class func notifyByebye(usn: UPnPUsn) 
```

### `registerEventSubscription(subscription:)`

Register Event Subscription

``` swift
public func registerEventSubscription(subscription: UPnPEventSubscription) 
```

### `unregisterEventSubscription(subscription:)`

Unregister Event Subscription

``` swift
public func unregisterEventSubscription(subscription: UPnPEventSubscription) 
```

### `onActionRequest(handler:)`

On Action Request

``` swift
public func onActionRequest(handler: ((UPnPService, UPnPSoapRequest) -> OrderedProperties?)?) 
```

### `run()`

Start UPnP Server

``` swift
public func run() 
```

### `startHttpServer()`

Start HTTP Server

``` swift
public func startHttpServer() 
```

### `onHeaderCompleted(header:request:response:)`

``` swift
public func onHeaderCompleted(header: HttpHeader, request: HttpRequest, response: HttpResponse) throws 
```

### `onBodyCompleted(body:request:response:)`

``` swift
public func onBodyCompleted(body: Data?, request: HttpRequest, response: HttpResponse) throws 
```

### `startSsdpReceiver()`

Start SSDP Receiver

``` swift
public func startSsdpReceiver() 
```

### `finish()`

Stop UPnP Server

``` swift
public func finish() 
```

### `onSSDPHeader(address:ssdpHeader:)`

On SSDP Header with address, SSDP Header

``` swift
public func onSSDPHeader(address: (hostname: String, port: Int32)?, ssdpHeader: SSDPHeader?) -> [SSDPHeader]? 
```

### `setProperty(service:properties:)`

Set Property with Service and properties

``` swift
public func setProperty(service: UPnPService, properties: [String:String]) 
```

### `sendEventProperties(subscription:properties:)`

Send Event Properties with Subscription and properties

``` swift
public func sendEventProperties(subscription: UPnPEventSubscription, properties: UPnPEventProperties) 
```
