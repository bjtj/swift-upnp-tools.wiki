# UPnPSpecVersion

``` swift
public class UPnPSpecVersion : UPnPModel 
```

## Inheritance

[`UPnPModel`](./UPnPModel)

## Initializers

### `init(major:minor:)`

``` swift
public init(major: Int = 1, minor: Int = 0) 
```

## Properties

### `major`

``` swift
public var major: String? 
```

### `minor`

``` swift
public var minor: String? 
```

### `description`

``` swift
public var description: String 
```

## Methods

### `read(xmlElement:)`

``` swift
public static func read(xmlElement: XmlElement) -> UPnPSpecVersion? 
```
