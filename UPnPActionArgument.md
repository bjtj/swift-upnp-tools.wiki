# UPnPActionArgument

UPnP Action Argument (Model)

``` swift
public class UPnPActionArgument : UPnPModel 
```

## Inheritance

[`UPnPModel`](./UPnPModel)

## Properties

### `name`

name

``` swift
public var name: String? 
```

### `direction`

direction

``` swift
public var direction: UPnPActionArgumentDirection? 
```

### `relatedStateVariable`

related state variable

``` swift
public var relatedStateVariable: String? 
```

### `description`

``` swift
public var description: String 
```

## Methods

### `read(xmlString:)`

read from xml string

``` swift
public static func read(xmlString: String) throws -> UPnPActionArgument? 
```

### `read(xmlElement:)`

read from xml element

``` swift
public static func read(xmlElement: XmlElement) -> UPnPActionArgument? 
```
