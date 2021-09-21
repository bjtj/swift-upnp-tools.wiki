# UPnPAction

``` swift
public class UPnPAction : UPnPModel 
```

## Inheritance

[`UPnPModel`](./UPnPModel)

## Properties

### `arguments`

``` swift
public var arguments 
```

### `name`

``` swift
public var name: String? 
```

### `description`

``` swift
public var description: String 
```

### `argumentListXml`

``` swift
public var argumentListXml: String 
```

## Methods

### `getArgument(name:)`

``` swift
public func getArgument(name: String) -> UPnPActionArgument? 
```

### `read(xmlElement:)`

``` swift
public static func read(xmlElement: XmlElement) -> UPnPAction 
```
