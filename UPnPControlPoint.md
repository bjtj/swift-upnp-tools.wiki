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

### `META_OS_NAME`

meta os name

``` swift
public static var META_OS_NAME: String = "\(osname())"
```

  - e.g.) unix/5.2

### `META_UPNP_VER`

meta upnp version

``` swift
public static var META_UPNP_VER: String = "UPnP/1.1"
```

  - e.g.) UPnP/1.1

### `META_APP_NAME`

meta app name

``` swift
public static var META_APP_NAME: String = "SwiftUPnPControlpoint/1.0"
```

  - e.g.) SwiftUPnPControlpoint/1.0

### `USER_AGENT`

user agent
e.g.) unix/5.2 UPnP/1.1 SwiftUPnPControlpoint/1.0

``` swift
public static var USER_AGENT: String 
```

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

### `delegate`

delegate

``` swift
public var delegate: UPnPControlPointDelegate?
```

## Methods

### `on(subscribe:)`

on subscribe

``` swift
public func on(subscribe handler: UPnPEventSubscriber.subscribeCompletionHandler?) 
```

### `on(renewSubscribe:)`

on renew subscribe

``` swift
public func on(renewSubscribe handler: UPnPEventSubscriber.renewSubscribeCompletionHandler?) 
```

### `on(unsubscribe:)`

on unsubscribe

``` swift
public func on(unsubscribe handler: UPnPEventSubscriber.unsubscribeCompletionHandler?) 
```

### `on(scpd:)`

on scpd

``` swift
public func on(scpd handler: scpdHandler?) 
```

### `on(eventProperties:)`

on event properties

``` swift
public func on(eventProperties handler: UPnPEventSubscriber.eventNotificationHandler?) 
```

### `on(addDevice:)`

on add device

``` swift
public func on(addDevice handler: ((UPnPDevice) -> Void)?) 
```

### `on(removeDevice:)`

on remove device

``` swift
public func on(removeDevice handler: ((UPnPDevice) -> Void)?) 
```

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

### `suspend(_:)`

suspend

``` swift
public func suspend(_ behavior: SuspendBehavior = .unsubscribe) 
```

### `resume(_:)`

resume

``` swift
public func resume(_ behavior: ResumeBehavior = .resubscribe) throws 
```

### `getDevice(udn:)`

Get device with UDN

``` swift
public func getDevice(udn: String) -> UPnPDevice? 
```

### `addNotificationHandler(notificationHandler:)`

add notification handler

``` swift
@available(*, deprecated, renamed: "on(eventProperties:)")
    public func addNotificationHandler(notificationHandler: UPnPEventSubscriber.eventNotificationHandler?) 
```

### `startHttpServer(readyHandler:)`

Start HTTP Server

``` swift
public func startHttpServer(readyHandler: ((HttpServer, Error?) -> Void)? = nil) 
```

### `onHeaderCompleted(header:request:response:)`

(HTTP Server) HTTP request header completed

``` swift
public func onHeaderCompleted(header: HttpHeader, request: HttpRequest, response: HttpResponse) throws 
```

### `onBodyCompleted(body:request:response:)`

(HTTP Server) HTTP request body completed

``` swift
public func onBodyCompleted(body: Data?, request: HttpRequest, response: HttpResponse) throws 
```

  - Event Properties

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
@available(*, deprecated, renamed: "on(addDevice:)")
    public func onDeviceAdded(handler: ((UPnPDevice) -> Void)?) 
```

### `onDeviceRemoved(handler:)`

Add Handler:​ On Device Removed

``` swift
@available(*, deprecated, renamed: "on(removeDevice:)")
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

### `subscribe(udn:service:notificationHandler:completionHandler:)`

Subscribe with service

``` swift
@discardableResult public func subscribe(udn: String, service: UPnPService, notificationHandler: UPnPEventSubscriber.eventNotificationHandler? = nil, completionHandler: UPnPEventSubscriber.subscribeCompletionHandler? = nil) throws -> UPnPEventSubscriber? 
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
