# UPnPService

``` swift
public class UPnPService : UPnPModel 
```

## Inheritance

[`UPnPModel`](./UPnPModel)

## Properties

### `device`

``` swift
public var device: UPnPDevice?
```

### `scpd`

``` swift
public var scpd: UPnPScpd?
```

### `serviceId`

``` swift
public var serviceId: String? 
```

### `serviceType`

``` swift
public var serviceType: String? 
```

### `scpdUrl`

``` swift
public var scpdUrl: String? 
```

### `scpdUrlFull`

``` swift
public var scpdUrlFull: URL? 
```

### `controlUrl`

``` swift
public var controlUrl: String? 
```

### `controlUrlFull`

``` swift
public var controlUrlFull: URL? 
```

### `eventSubUrl`

``` swift
public var eventSubUrl: String? 
```

### `eventSubUrlFull`

``` swift
public var eventSubUrlFull: URL? 
```

### `description`

``` swift
public var description: String 
```

### `usn`

``` swift
public var usn: UPnPUsn? 
```

## Methods

### `fullUrl(relativeUrl:)`

``` swift
public func fullUrl(relativeUrl: String) -> URL? 
```

### `read(xmlElement:)`

``` swift
public static func read(xmlElement: XmlElement) -> UPnPService 
```
