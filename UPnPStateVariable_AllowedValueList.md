# UPnPStateVariable.AllowedValueList

Allowed Value List

``` swift
public class AllowedValueList 
```

## Properties

### `items`

``` swift
public var items: [String] = []
```

### `description`

``` swift
public var description: String 
```

## Methods

### `append(_:)`

``` swift
public func append(_ value: String) 
```

### `remove(_:)`

``` swift
public func remove(_ value: String) 
```

### `read(xmlElement:)`

``` swift
public static func read(xmlElement: XmlElement) -> AllowedValueList? 
```
