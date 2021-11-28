# UPnPControlPoint

UPnP Control Point Implementation

``` swift
public class UPnPControlPoint : UPnPDeviceBuilderDelegate, HttpRequestHandlerDelegate 
```

## Inheritance

`HttpRequestHandlerDelegate`, [`UPnPDeviceBuilderDelegate`](./UPnPDeviceBuilderDelegate)

## Initializers

### `init(httpServerBindHostname:httpServerBindPort:)`

``` swift
public init(httpServerBindHostname: String? = nil, httpServerBindPort: Int = 0) 
```

## Properties

### `running`

is running

``` swift
public var running: Bool 
```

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

### `addEventNotificationHandler(eventHandler:)`

add event notification handler

``` swift
public func addEventNotificationHandler(eventHandler: eventNotificationHandler?) 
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

Stop UPnP Control Point

``` swift
public func finish() 
```

### `sendMsearch(st:mx:ssdpHandler:)`

Send M-SEARCH with ST (Service Type) and MX (Max)

``` swift
public func sendMsearch(st: String, mx: Int, ssdpHandler: ssdpHandler? = nil) 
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

### `invoke(service:actionRequest:completionHandler:)`

Invoek with Service and actionRequest

``` swift
public func invoke(service: UPnPService, actionRequest: UPnPActionRequest, completionHandler: (UPnPActionInvokeDelegate)?) 
```

### `invoke(service:actionName:fields:completionHandler:)`

Invoke with Service and action, properties, completionHandler (Optional)

``` swift
public func invoke(service: UPnPService, actionName: String, fields: OrderedProperties, completionHandler: (UPnPActionInvokeDelegate)?) 
```

### `subscribe(udn:service:completionHandler:)`

Subscribe with service

``` swift
@discardableResult public func subscribe(udn: String, service: UPnPService, completionHandler: (eventSubscribeCompleteHandler)? = nil) -> UPnPEventSubscriber? 
```

### `unsubscribe(sid:completionHandler:)`

unsubscribe event

``` swift
public func unsubscribe(sid: String, completionHandler: eventUnsubscribeCompleteHandler? = nil) -> Void 
```
