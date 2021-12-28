# UPnPScpd

UPnP Scpd (Model)

``` swift
public class UPnPScpd : UPnPModel 
```

## Inheritance

[`UPnPModel`](./UPnPModel)

## Properties

### `specVersion`

Sepc Version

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

Get scpd xml document

``` swift
public var xmlDocument: String 
```

### `description`

``` swift
public var description: String 
```

### `actionListXml`

Get action list in xml format

``` swift
public var actionListXml: String 
```

### `serviceStateTableXml`

Get service state table in xml format

``` swift
public var serviceStateTableXml: String 
```

## Methods

### `getAction(name:)`

Get action with name

``` swift
public func getAction(name: String) -> UPnPAction? 
```

### `getStateVariable(name:)`

Get state variable with name

``` swift
public func getStateVariable(name: String) -> UPnPStateVariable? 
```

### `read(xmlString:)`

Read scpd from xml string

``` swift
public static func read(xmlString: String) throws -> UPnPScpd? 
```

### `readActionList(xmlElement:)`

Read action list from xml element

``` swift
public static func readActionList(xmlElement: XmlElement) -> [UPnPAction] 
```

### `readStateVariables(xmlElement:)`

Read state variables from xml element

``` swift
public static func readStateVariables(xmlElement: XmlElement) -> [UPnPStateVariable] 
```
