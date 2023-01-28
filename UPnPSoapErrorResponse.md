# UPnPSoapErrorResponse

UPnP Soap Error Response

``` swift
public class UPnPSoapErrorResponse : UPnPModel 
```

## Inheritance

[`UPnPModel`](./UPnPModel)

## Initializers

### `init(errorCode:errorDescription:)`

``` swift
public init(errorCode: Int, errorDescription: String) 
```

### `init(error:)`

``` swift
public convenience init(error: UPnPActionError) 
```

## Properties

### `errorCode`

error code

``` swift
public var errorCode: Int
```

### `errorDescription`

error description

``` swift
public var errorDescription: String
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

## Methods

### `read(xmlString:)`

read from xml string

``` swift
public static func read(xmlString: String) throws -> UPnPSoapErrorResponse 
```
