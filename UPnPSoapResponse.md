# UPnPSoapResponse

UPnP Soap Response

``` swift
public class UPnPSoapResponse : OrderedProperties 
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

service type

``` swift
public var serviceType: String
```

### `actionName`

action name

``` swift
public var actionName: String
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

### `read(xmlString:)`

read from xml string

``` swift
public static func read(xmlString: String) -> UPnPSoapResponse? 
```
