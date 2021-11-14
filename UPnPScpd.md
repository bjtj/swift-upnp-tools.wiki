# UPnPScpd

UPnP Scpd (Model)

``` swift
public class UPnPScpd : UPnPModel 
```

## Inheritance

[`UPnPModel`](./UPnPModel)

## Properties

### `specVersion`

sepc version

``` swift
public var specVersion: UPnPSpecVersion?
```

### `actions`

UPnP Actions

``` swift
public var actions 
```

### `stateVariables`

StateVariables

``` swift
public var stateVariables 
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

### `actionListXml`

get action list in xml format

``` swift
public var actionListXml: String 
```

### `serviceStateTableXml`

get service state table in xml format

``` swift
public var serviceStateTableXml: String 
```

## Methods

### `getAction(name:)`

get action with name

``` swift
public func getAction(name: String) -> UPnPAction? 
```

### `getStateVariable(name:)`

get state variable with name

``` swift
public func getStateVariable(name: String) -> UPnPStateVariable? 
```

### `read(xmlString:)`

read from xml string

``` swift
public static func read(xmlString: String) -> UPnPScpd? 
```

### `readActionList(xmlElement:)`

read action list from xml element

``` swift
public static func readActionList(xmlElement: XmlElement) -> [UPnPAction] 
```

### `readStateVariables(xmlElement:)`

read state variables from xml element

``` swift
public static func readStateVariables(xmlElement: XmlElement) -> [UPnPStateVariable] 
```
