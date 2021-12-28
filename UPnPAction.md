# UPnPAction

UPnP Action (Model)

``` swift
public class UPnPAction : UPnPModel 
```

## Inheritance

[`UPnPModel`](./UPnPModel)

## Properties

### `arguments`

arguments

``` swift
public var arguments 
```

### `name`

name

``` swift
public var name: String? 
```

### `description`

``` swift
public var description: String 
```

### `argumentListXml`

get argument list in xml format

``` swift
public var argumentListXml: String 
```

## Methods

### `getArgument(name:)`

get argument with name

``` swift
public func getArgument(name: String) -> UPnPActionArgument? 
```

### `read(xmlString:)`

``` swift
public static func read(xmlString: String) throws -> UPnPAction? 
```

### `read(xmlElement:)`

read from xml element

``` swift
public static func read(xmlElement: XmlElement) -> UPnPAction? 
```
