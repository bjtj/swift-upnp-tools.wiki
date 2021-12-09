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

status

``` swift
public var status: Status = .unknown
```

### `parent`

parent device

``` swift
public var parent: UPnPDevice?
```

### `baseUrl`

base url

``` swift
public var baseUrl: URL?
```

### `services`

services

``` swift
public var services 
```

### `embeddedDevices`

embedded devices

``` swift
public var embeddedDevices 
```

### `udn`

udn

``` swift
public var udn: String? 
```

### `friendlyName`

friendly name

``` swift
public var friendlyName: String? 
```

### `deviceType`

device type

``` swift
public var deviceType: String? 
```

### `rootDevice`

get root device

``` swift
public var rootDevice: UPnPDevice 
```

### `isRootDevice`

test if it is root device

``` swift
public var isRootDevice: Bool 
```

### `allServiceTypes`

get all service types

``` swift
public var allServiceTypes: [UPnPUsn]? 
```

### `allServices`

all services

``` swift
public var allServices: [UPnPService] 
```

### `buildingServiceCount`

building service count

``` swift
public var buildingServiceCount: Int = 0
```

### `buildingServiceErrorCount`

building service error count

``` swift
public var buildingServiceErrorCount: Int = 0
```

### `xmlDocument`

get xml document

``` swift
public var xmlDocument: String 
```

### `description`

``` swift
public var description: String 
```

## Methods

### `getDevice(type:)`

get device with type

``` swift
public func getDevice(type: String) -> UPnPDevice? 
```

### `getService(type:)`

get service with type

``` swift
public func getService(type: String) -> UPnPService? 
```

### `getService(withScpdUrl:)`

get service with scpd url

``` swift
public func getService(withScpdUrl scpdUrl: String) -> UPnPService? 
```

### `getService(withControlUrl:)`

get service with control url

``` swift
public func getService(withControlUrl controlUrl: String) -> UPnPService? 
```

### `getService(withEventSubUrl:)`

get service with event sub url

``` swift
public func getService(withEventSubUrl eventSubUrl: String) -> UPnPService? 
```

### `addEmbeddedDevice(device:)`

add embedded device

``` swift
public func addEmbeddedDevice(device: UPnPDevice) 
```

### `removeEmbeddedDevice(at:)`

remove embedded device with index

``` swift
public func removeEmbeddedDevice(at: Int) 
```

### `addService(service:)`

add service

``` swift
public func addService(service: UPnPService) 
```

### `removeService(at:)`

remove service with index

``` swift
public func removeService(at: Int) 
```

### `removeService(serviceType:)`

remove service with type

``` swift
public func removeService(serviceType: String) 
```

### `read(xmlString:)`

read from xml string

``` swift
public static func read(xmlString: String) -> UPnPDevice? 
```

### `read(xmlElement:)`

read from xml element

``` swift
public static func read(xmlElement: XmlElement) -> UPnPDevice 
```
