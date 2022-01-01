# UPnPControlPoint

UPnP Control Point Implementation

``` swift
public class UPnPControlPoint : UPnPDeviceBuilderDelegate, HttpRequestHandler 
```

## Inheritance

`HttpRequestHandler`, [`UPnPDeviceBuilderDelegate`](./UPnPDeviceBuilderDelegate)

## Nested Type Aliases

### `monitoringHandler`

``` swift
public typealias monitoringHandler = ((UPnPControlPoint, String?, Component, ComponentStatus) -> Void)
```

### `scpdHandler`

scpdHandler

``` swift
public typealias scpdHandler = ((UPnPDevice?, UPnPService?, UPnPScpd?, Error?) -> Void)
```

  - Parameter device

  - Parameter service

  - Parameter scpd

  - Parameter error

## Initializers

### `init(httpServerBindHostname:httpServerBindPort:delegate:)`

``` swift
public init(httpServerBindHostname: String? = nil, httpServerBindPort: Int = 0, delegate: UPnPControlPointDelegate? = nil) 
```

## Properties

### `dumpBody`

set dump body flag for http server

``` swift
public var dumpBody: Bool 
```

### `running`

is running

``` swift
public var running: Bool 
```

### `suspended`

is suspended

``` swift
public var suspended: Bool 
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

### `presentableDevices`

presentable devices

``` swift
public var presentableDevices: [String:UPnPDevice] 
```

### `devices`

devices
@deprecated use `presentableDevices` instead

``` swift
@available(*, deprecated, renamed: "presentableDevices")
    public var devices: [String:UPnPDevice] 
```

## Methods

### `monitor(name:handler:)`

set monitoring handler

``` swift
public func monitor(name: String, handler: monitoringHandler?) 
```

### `run()`

Start UPnP Control Point

``` swift
public func run() throws 
```

### `finish()`

Stop UPnP Control Point

``` swift
public func finish() 
```

### `suspend()`

suspend

``` swift
public func suspend() 
```

### `resume()`

resume

``` swift
public func resume() throws 
```

### `getDevice(udn:)`

Get device with UDN

``` swift
public func getDevice(udn: String) -> UPnPDevice? 
```

### `addNotificationHandler(notificationHandler:)`

add notification handler

``` swift
public func addNotificationHandler(notificationHandler: UPnPEventSubscriber.eventNotificationHandler?) 
```

### `startHttpServer(readyHandler:)`

Start HTTP Server

``` swift
public func startHttpServer(readyHandler: ((HttpServer, Error?) -> Void)? = nil) 
```

### `onHeaderCompleted(header:request:response:)`

when http request header completed

``` swift
public func onHeaderCompleted(header: HttpHeader, request: HttpRequest, response: HttpResponse) throws 
```

### `onBodyCompleted(body:request:response:)`

when http request body completed

``` swift
public func onBodyCompleted(body: Data?, request: HttpRequest, response: HttpResponse) throws 
```

### `startSsdpReceiver()`

Start SSDP Receiver

``` swift
public func startSsdpReceiver() 
```

### `sendMsearch(st:mx:ssdpHandler:completionHandler:)`

Send M-SEARCH with ST (Service Type) and MX (Max)

``` swift
public func sendMsearch(st: String, mx: Int = 3, ssdpHandler: SSDPReceiver.ssdpHandler? = nil, completionHandler: (() -> Void)? = nil) 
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
public func invoke(service: UPnPService, actionRequest: UPnPActionRequest, completionHandler: (UPnPActionInvoke.invokeCompletionHandler)?) 
```

### `invoke(service:actionName:fields:completionHandler:)`

Invoke with Service and action, properties, completionHandler (Optional)

``` swift
public func invoke(service: UPnPService, actionName: String, fields: OrderedProperties, completionHandler: (UPnPActionInvoke.invokeCompletionHandler)?) 
```

### `subscribe(udn:service:completionHandler:)`

Subscribe with service

``` swift
@discardableResult public func subscribe(udn: String, service: UPnPService, completionHandler: (UPnPEventSubscriber.subscribeCompletionHandler)? = nil) throws -> UPnPEventSubscriber? 
```

### `unsubscribe(sid:completionHandler:)`

unsubscribe event with sid

``` swift
public func unsubscribe(sid: String, completionHandler: UPnPEventSubscriber.unsubscribeCompletionHandler? = nil) -> Void 
```

### `unsubscribe(subscriber:completionHandler:)`

unsubscribe event with subscriber

``` swift
public func unsubscribe(subscriber: UPnPEventSubscriber, completionHandler: UPnPEventSubscriber.unsubscribeCompletionHandler? = nil) 
```

### `getEventSubscriber(sid:)`

Get Event Subscriber with sid (subscription id)

``` swift
public func getEventSubscriber(sid: String) -> UPnPEventSubscriber? 
```

### `getEventSubscribers(forUdn:)`

Get Event Subscribers for UDN

``` swift
public func getEventSubscribers(forUdn udn: String) -> [UPnPEventSubscriber] 
```

### `getEventSubscribers(service:)`

Get Event Subscribers with service

``` swift
public func getEventSubscribers(service: UPnPService) -> [UPnPEventSubscriber]? 
```

### `getEventSubscribers(forUdn:forServiceId:)`

Get Event Subscribers for UDN and Service Id

``` swift
public func getEventSubscribers(forUdn udn: String, forServiceId serviceId: String) -> [UPnPEventSubscriber] 
```

### `getEventSubscribers(forServiceId:)`

Get Event Subscribers for Service Id

``` swift
public func getEventSubscribers(forServiceId serviceId: String) -> [UPnPEventSubscriber] 
```
