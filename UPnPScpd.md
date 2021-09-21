# UPnPScpd

``` swift
public class UPnPScpd : UPnPModel 
```

## Inheritance

[`UPnPModel`](./UPnPModel)

## Properties

### `specVersion`

``` swift
public var specVersion: UPnPSpecVersion?
```

### `actions`

``` swift
public var actions 
```

### `stateVariables`

``` swift
public var stateVariables 
```

### `xmlDocument`

``` swift
public var xmlDocument: String 
```

### `description`

``` swift
public var description: String 
```

### `actionListXml`

``` swift
public var actionListXml: String 
```

### `serviceStateTableXml`

``` swift
public var serviceStateTableXml: String 
```

## Methods

### `getAction(name:)`

``` swift
public func getAction(name: String) -> UPnPAction? 
```

### `getStateVariable(name:)`

``` swift
public func getStateVariable(name: String) -> UPnPStateVariable? 
```

### `read(xmlString:)`

``` swift
public static func read(xmlString: String) -> UPnPScpd? 
```

### `readActionList(xmlElement:)`

``` swift
public static func readActionList(xmlElement: XmlElement) -> [UPnPAction] 
```

### `readStateVariables(xmlElement:)`

``` swift
public static func readStateVariables(xmlElement: XmlElement) -> [UPnPStateVariable] 
```
