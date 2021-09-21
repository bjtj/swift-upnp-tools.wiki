# UPnPEventProperties

``` swift
public class UPnPEventProperties: OrderedProperties 
```

## Inheritance

[`OrderedProperties`](./OrderedProperties)

## Initializers

### `init()`

``` swift
override public init() 
```

### `init(fromDict:)`

``` swift
public init(fromDict dict: [String:String]) 
```

## Properties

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
public static func read(xmlString: String) -> UPnPEventProperties? 
```
