# UPnPService

UPnP Service (Model)

``` swift
public class UPnPService : UPnPModel 
```

## Inheritance

[`UPnPModel`](./UPnPModel)

## Initializers

### `init()`

``` swift
public override init() 
```

## Properties

### `device`

UPnP Device

``` swift
public var device: UPnPDevice?
```

### `scpd`

UPnP Scpd

``` swift
public var scpd: UPnPScpd?
```

### `buildStatus`

build status

``` swift
public var buildStatus: UPnPServiceBuildStatus
```

### `errorString`

error string

``` swift
public var errorString: String?
```

### `serviceId`

service id

``` swift
public var serviceId: String? 
```

### `serviceType`

service type

``` swift
public var serviceType: String? 
```

### `scpdUrl`

scpd url (raw)

``` swift
public var scpdUrl: String? 
```

### `scpdUrlFull`

scpd url (full url)

``` swift
public var scpdUrlFull: URL? 
```

### `controlUrl`

control url (raw)

``` swift
public var controlUrl: String? 
```

### `controlUrlFull`

control ful (full url)

``` swift
public var controlUrlFull: URL? 
```

### `eventSubUrl`

event sub url (raw)

``` swift
public var eventSubUrl: String? 
```

### `eventSubUrlFull`

event sub url (full url)

``` swift
public var eventSubUrlFull: URL? 
```

### `description`

``` swift
public var description: String 
```

### `usn`

usn

``` swift
public var usn: UPnPUsn? 
```

## Methods

### `fullUrl(relativeUrl:)`

get full url (base url + relative url)

``` swift
public func fullUrl(relativeUrl: String) -> URL? 
```

### `read(xmlElement:)`

read from xml element

``` swift
public static func read(xmlElement: XmlElement) -> UPnPService 
```
