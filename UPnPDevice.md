# UPnPDevice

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

### `parent`

``` swift
public var parent: UPnPDevice?
```

### `baseUrl`

``` swift
public var baseUrl: URL?
```

### `services`

``` swift
public var services 
```

### `embeddedDevices`

``` swift
public var embeddedDevices 
```

### `udn`

``` swift
public var udn: String? 
```

### `friendlyName`

``` swift
public var friendlyName: String? 
```

### `deviceType`

``` swift
public var deviceType: String? 
```

### `rootDevice`

``` swift
public var rootDevice: UPnPDevice 
```

### `isRootDevice`

``` swift
public var isRootDevice: Bool 
```

### `allServiceTypes`

``` swift
public var allServiceTypes: [UPnPUsn]? 
```

### `allServices`

``` swift
public var allServices: [UPnPService] 
```

### `xmlDocument`

``` swift
public var xmlDocument: String 
```

### `description`

``` swift
public var description: String 
```

## Methods

### `getDevice(type:)`

``` swift
public func getDevice(type: String) -> UPnPDevice? 
```

### `getService(type:)`

``` swift
public func getService(type: String) -> UPnPService? 
```

### `getService(withScpdUrl:)`

``` swift
public func getService(withScpdUrl scpdUrl: String) -> UPnPService? 
```

### `getService(withControlUrl:)`

``` swift
public func getService(withControlUrl controlUrl: String) -> UPnPService? 
```

### `getService(withEventSubUrl:)`

``` swift
public func getService(withEventSubUrl eventSubUrl: String) -> UPnPService? 
```

### `addEmbeddedDevice(device:)`

``` swift
public func addEmbeddedDevice(device: UPnPDevice) 
```

### `removeEmbeddedDevice(at:)`

``` swift
public func removeEmbeddedDevice(at: Int) 
```

### `addService(service:)`

``` swift
public func addService(service: UPnPService) 
```

### `removeService(at:)`

``` swift
public func removeService(at: Int) 
```

### `removeService(serviceType:)`

``` swift
public func removeService(serviceType: String) 
```

### `read(xmlString:)`

``` swift
public static func read(xmlString: String) -> UPnPDevice? 
```

### `read(xmlElement:)`

``` swift
public static func read(xmlElement: XmlElement) -> UPnPDevice 
```
