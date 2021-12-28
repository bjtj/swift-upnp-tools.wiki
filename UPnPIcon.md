# UPnPIcon

UPnP Icon (Model)

``` swift
public class UPnPIcon : UPnPModel 
```

## Inheritance

[`UPnPModel`](./UPnPModel)

## Properties

### `mimeType`

mimetype

``` swift
public var mimeType: String? 
```

### `widthString`

width string

``` swift
public var widthString: String? 
```

### `width`

width

``` swift
public var width: Int? 
```

### `heightString`

height string

``` swift
public var heightString: String? 
```

### `height`

height

``` swift
public var height: Int? 
```

### `depthString`

depth string

``` swift
public var depthString: String? 
```

### `depth`

depth

``` swift
public var depth: Int? 
```

### `url`

url

``` swift
public var url: String? 
```

### `description`

``` swift
public var description: String 
```

## Methods

### `read(xmlString:)`

read from xml string

``` swift
public static func read(xmlString: String) throws -> UPnPIcon? 
```

### `read(xmlElement:)`

read from xml element

``` swift
public static func read(xmlElement: XmlElement) -> UPnPIcon? 
```
