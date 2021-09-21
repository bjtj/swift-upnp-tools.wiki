# UPnPSoapResponse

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

``` swift
public var serviceType: String
```

### `actionName`

``` swift
public var actionName: String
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
public static func read(xmlString: String) -> UPnPSoapResponse? 
```
