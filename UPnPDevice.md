# UPnPDevice

UPnP Device Model

``` swift
public class UPnPDevice : UPnPTimeBasedModel 
```

## Inheritance

[`UPnPTimeBasedModel`](./UPnPTimeBasedModel)

## Initializers

### `init(timeout:)`

``` swift
override public init(timeout: UInt64 = 1800) 
```

## Properties

### `status`

Status

``` swift
public var status: Status = .unknown
```

### `parent`

Parent Device

``` swift
public var parent: UPnPDevice?
```

### `baseUrl`

Base Url

``` swift
public var baseUrl: URL?
```

### `services`

Services

``` swift
public var services 
```

### `embeddedDevices`

Embedded Devices

``` swift
public var embeddedDevices 
```

### `icons`

Icons

``` swift
public var icons 
```

### `udn`

UDN

``` swift
public var udn: String? 
```

### `friendlyName`

Friendly Name

``` swift
public var friendlyName: String? 
```

### `deviceType`

Device Type

``` swift
public var deviceType: String? 
```

### `rootDevice`

Get Root Device

``` swift
public var rootDevice: UPnPDevice 
```

### `isRootDevice`

Test if it is root device

``` swift
public var isRootDevice: Bool 
```

### `allUsnList`

Get All USN List

``` swift
public var allUsnList: [UPnPUsn]? 
```

### `allServiceTypes`

Get all service types

``` swift
public var allServiceTypes: [UPnPUsn]? 
```

### `allServices`

All services

``` swift
public var allServices: [UPnPService] 
```

### `buildingServiceCount`

Building service count

``` swift
public var buildingServiceCount: Int = 0
```

### `buildingServiceErrorCount`

Building service error count

``` swift
public var buildingServiceErrorCount: Int = 0
```

### `xmlDocument`

Get xml document

``` swift
public var xmlDocument: String 
```

### `description`

``` swift
public var description: String 
```

## Methods

### `getDevice(type:)`

Get device with type

``` swift
public func getDevice(type: String) -> UPnPDevice? 
```

### `getService(type:)`

Get service with type

``` swift
public func getService(type: String) -> UPnPService? 
```

### `getService(withScpdUrl:)`

Get service with scpd url

``` swift
public func getService(withScpdUrl scpdUrl: String) -> UPnPService? 
```

### `getService(withControlUrl:)`

Get service with control url

``` swift
public func getService(withControlUrl controlUrl: String) -> UPnPService? 
```

### `getService(withEventSubUrl:)`

Get service with event sub url

``` swift
public func getService(withEventSubUrl eventSubUrl: String) -> UPnPService? 
```

### `addEmbeddedDevice(device:)`

Add embedded device

``` swift
public func addEmbeddedDevice(device: UPnPDevice) 
```

### `removeEmbeddedDevice(at:)`

Remove embedded device with index

``` swift
public func removeEmbeddedDevice(at: Int) 
```

### `addService(service:)`

Add service

``` swift
public func addService(service: UPnPService) 
```

### `removeService(at:)`

Remove service with index

``` swift
public func removeService(at: Int) 
```

### `removeService(serviceType:)`

Remove service with type

``` swift
public func removeService(serviceType: String) 
```

### `read(xmlString:)`

Read from xml string

``` swift
public static func read(xmlString: String) throws -> UPnPDevice? 
```

### `read(xmlElement:)`

Read from xml element

``` swift
public static func read(xmlElement: XmlElement) -> UPnPDevice 
```
