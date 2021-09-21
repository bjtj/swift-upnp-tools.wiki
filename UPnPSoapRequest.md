# UPnPSoapRequest

``` swift
public class UPnPSoapRequest : OrderedProperties 
```

## Inheritance

[`OrderedProperties`](./OrderedProperties)

## Initializers

### `init(serviceType:actionName:)`

``` swift
public init(serviceType: String = "", actionName: String = "") 
```

## Properties

### `serviceType`

``` swift
public var serviceType: String
```

### `actionName`

``` swift
public var actionName: String
```

### `soapaction`

``` swift
public var soapaction: String 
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

### `read(xmlString:)`

``` swift
public static func read(xmlString: String) -> UPnPSoapRequest? 
```
