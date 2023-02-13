# UPnPStateVariable

UPnP State Variable (Model)

``` swift
public class UPnPStateVariable : UPnPModel 
```

## Inheritance

[`UPnPModel`](./UPnPModel)

## Properties

### `name`

name

``` swift
public var name: String? 
```

### `dataType`

data type

``` swift
public var dataType: String? 
```

### `sendEvents`

send events

``` swift
public var sendEvents: Bool? = nil
```

### `multicast`

multicast

``` swift
public var multicast: Bool? = nil
```

### `defaultValue`

default value

``` swift
public var defaultValue: String? 
```

### `allowedValueRange`

allowed value rannge

``` swift
public var allowedValueRange: AllowedValueRange? = nil
```

### `allowedValueList`

allowed value list

``` swift
public var allowedValueList: AllowedValueList? = nil
```

### `description`

to xml

``` swift
public var description: String 
```

## Methods

### `read(xmlElement:)`

read from xml element

``` swift
public static func read(xmlElement: XmlElement) -> UPnPStateVariable 
```
