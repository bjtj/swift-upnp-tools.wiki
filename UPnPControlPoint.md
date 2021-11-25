# UPnPControlPoint

UPnP Control Point Implementation

``` swift
public class UPnPControlPoint : UPnPDeviceBuilderDelegate 
```

## Inheritance

[`UPnPDeviceBuilderDelegate`](./UPnPDeviceBuilderDelegate)

## Initializers

### `init(httpServerBindHostname:httpServerBindPort:eventPropertyLisetner:)`

``` swift
public init(httpServerBindHostname: String? = nil, httpServerBindPort: Int = 0, eventPropertyLisetner: ((String, UPnPEventProperties) -> Void)? = nil) 
```

## Properties

### `hostname`

http server bind hostname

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
public var httpServer : HttpServer?
```

### `ssdpReceiver`

ssdp receiver

``` swift
public var ssdpReceiver : SSDPReceiver?
```

### `devices`

devices

``` swift
public var devices 
```

### `delegate`

delegate

``` swift
public var delegate: UPnPControlPointDelegate?
```

### `eventSubscribers`

event subscribers

``` swift
public var eventSubscribers 
```

### `eventPropertyLisetner`

event property listener

``` swift
public var eventPropertyLisetner: ((String, UPnPEventProperties) -> Void)?
```

## Methods

### `getEventSubscriber(sid:)`

Get Event Subscriber with sid (subscription id)

``` swift
public func getEventSubscriber(sid: String) -> UPnPEventSubscriber? 
```

### `run()`

Start UPnP Control Point

``` swift
public func run() throws 
```

### `getDevice(udn:)`

Get device with UDN

``` swift
public func getDevice(udn: String) -> UPnPDevice? 
```

### `startHttpServer()`

Start HTTP Server

``` swift
public func startHttpServer() 
```

### `startSsdpReceiver()`

Start SSDP Receiver

``` swift
public func startSsdpReceiver() 
```

### `finish()`

Stop UPnP Control Point

``` swift
public func finish() 
```

### `sendMsearch(st:mx:)`

Send M-SEARCH with ST (Service Type) and MX (Max)

``` swift
public func sendMsearch(st: String, mx: Int) 
```

### `onSSDPHeader(address:ssdpHeader:)`

On SSDP Header is received

``` swift
@discardableResult public func onSSDPHeader(address: (String, Int32)?, ssdpHeader: SSDPHeader) -> [SSDPHeader]? 
```

### `onDeviceBuild(url:device:)`

On Device Build with URL and Device

``` swift
public func onDeviceBuild(url: URL?, device: UPnPDevice?) 
```

### `onDeviceBuildError(error:)`

On Device Build Error

``` swift
public func onDeviceBuildError(error: String?) 
```

### `onDeviceAdded(handler:)`

Add Handler:​ On Device Added

``` swift
public func onDeviceAdded(handler: ((UPnPDevice) -> Void)?) 
```

### `onDeviceRemoved(handler:)`

Add Handler:​ On Device Removed

``` swift
public func onDeviceRemoved(handler: ((UPnPDevice) -> Void)?) 
```

### `addDevice(device:)`

Add device with Device

``` swift
public func addDevice(device: UPnPDevice) 
```

### `removeDevice(udn:)`

Remove Device with UDN

``` swift
public func removeDevice(udn: String) 
```

### `invoke(service:actionRequest:completeHandler:)`

Invoek with Service and actionRequest

``` swift
public func invoke(service: UPnPService, actionRequest: UPnPActionRequest, completeHandler: (UPnPActionInvokeDelegate)?) 
```

### `invoke(service:actionName:fields:completeHandler:)`

Invoke with Service and action, properties, completeHandler (Optional)

``` swift
public func invoke(service: UPnPService, actionName: String, fields: OrderedProperties, completeHandler: (UPnPActionInvokeDelegate)?) 
```

### `onEventProperty(listener:)`

On Event Property with listener (Optional)

``` swift
public func onEventProperty(listener: ((String, UPnPEventProperties) -> Void)?) 
```

### `subscribe(service:completeListener:)`

Subscribe with service and completeListener (Optional)

``` swift
@discardableResult public func subscribe(service: UPnPService, completeListener: ((UPnPEventSubscription) -> Void)? = nil) -> UPnPEventSubscriber? 
```
