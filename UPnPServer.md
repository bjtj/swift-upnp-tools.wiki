# UPnPServer

UPnP Server Implementation

``` swift
public class UPnPServer : HttpRequestHandler 
```

## Inheritance

`HttpRequestHandler`

## Nested Type Aliases

### `monitoringHandler`

Monitoring Handler Type

``` swift
public typealias monitoringHandler = ((UPnPServer, String?, Component, ComponentStatus) -> Void)
```

### `actionHandler`

Action Request Handler

``` swift
public typealias actionHandler = ((UPnPService, UPnPSoapRequest) throws -> OrderedProperties)
```

### `sendPropertyHandler`

Send Event Property Handler

``` swift
public typealias sendPropertyHandler = ((UPnPEventSubscription, Error?) -> Void)
```

### `subscriptionHandler`

Subscription Handler

``` swift
public typealias subscriptionHandler = ((UPnPEventSubscription) -> Void)
```

## Initializers

### `init(httpServerBindHostname:httpServerBindPort:)`

``` swift
public init(httpServerBindHostname: String? = nil, httpServerBindPort: Int = 0) 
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

### `SERVER_NAME`

server name
e.g.) unix/5.2 UPnP/1.1 SwiftUPnPControlpoint/1.0

``` swift
public static var SERVER_NAME: String 
```

### `dumpBody`

Dump http request body

``` swift
public var dumpBody: Bool 
```

### `hostname`

http server hostname

``` swift
public var hostname: String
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

### `activeDevices`

active device list

``` swift
public var activeDevices: [UPnPDevice] 
```

### `allDevices`

all devices

``` swift
public var allDevices: [UPnPDevice] 
```

### `subscriptions`

subscriptions

``` swift
public var subscriptions 
```

## Methods

### `monitor(name:handler:)`

Set Monitor

``` swift
public func monitor(name: String?, handler: monitoringHandler?) 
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

### `activate(device:)`

Activate device

``` swift
public func activate(device: UPnPDevice) 
```

### `announceDeviceAlive(device:)`

Announce device alive

``` swift
public func announceDeviceAlive(device: UPnPDevice) 
```

### `announceDeviceAlive(device:location:)`

Announce deivce alive

``` swift
public class func announceDeviceAlive(device: UPnPDevice, location: String) 
```

### `notifyAlive(usn:location:)`

Notify alive

``` swift
public class func notifyAlive(usn: UPnPUsn, location: String) 
```

### `announceDeviceUpdate(device:)`

Announce device update

``` swift
public func announceDeviceUpdate(device: UPnPDevice) 
```

### `announceDeviceUpdate(device:location:)`

Announce deivce update

``` swift
public class func announceDeviceUpdate(device: UPnPDevice, location: String) 
```

### `notifyUpdate(usn:location:)`

Notify update

``` swift
public class func notifyUpdate(usn: UPnPUsn, location: String) 
```

### `deactivate(udn:)`

Deactivate device with UDN

``` swift
public func deactivate(udn: String) 
```

### `deactivate(device:)`

Deactivate device

``` swift
public func deactivate(device: UPnPDevice) 
```

### `announceDeviceByeBye(device:)`

Announce device byebye

``` swift
public func announceDeviceByeBye(device: UPnPDevice) 
```

### `announceDeviceByeBye(device:)`

Announce device byebye

``` swift
public class func announceDeviceByeBye(device: UPnPDevice) 
```

### `notifyByebye(usn:)`

Notify Byebye

``` swift
public class func notifyByebye(usn: UPnPUsn) 
```

### `on(actionRequest:)`

On Action Request

``` swift
public func on(actionRequest handler: actionHandler?) 
```

### `onActionRequest(handler:)`

On Action Request

``` swift
@available(*, deprecated, renamed: "on(actionRequest:)")
    public func onActionRequest(handler: actionHandler?) 
```

### `run()`

Start UPnP Server

``` swift
public func run() throws 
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

### `onSSDPHeader(_:_:_:)`

On SSDP Header with address, SSDP Header

``` swift
public func onSSDPHeader(_ address: (hostname: String, port: Int32)?, _ ssdpHeader: SSDPHeader?, _ error: Error?) -> [SSDPHeader]? 
```

### `on(eventSubscription:)`

``` swift
public func on(eventSubscription handler: subscriptionHandler?) 
```

### `setProperty(udn:serviceId:properties:completionHandler:)`

Set Property with Service and properties

``` swift
public func setProperty(udn: String, serviceId: String, properties: [String:String], completionHandler: sendPropertyHandler? = nil) 
```

### `getEventSubscriptions(udn:serviceId:)`

Get Event Subcscriptions with service

``` swift
public func getEventSubscriptions(udn: String, serviceId: String) -> [UPnPEventSubscription] 
```

### `sendEventProperties(subscription:properties:completionHandler:)`

Send Event Properties with Subscription and properties

``` swift
public func sendEventProperties(subscription: UPnPEventSubscription, properties: UPnPEventProperties, completionHandler: sendPropertyHandler? = nil) 
```
