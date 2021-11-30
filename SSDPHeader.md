# SSDPHeader

SSDP Header

``` swift
public class SSDPHeader : OrderedCaseInsensitiveProperties 
```

## Inheritance

[`OrderedCaseInsensitiveProperties`](./OrderedCaseInsensitiveProperties)

## Properties

### `firstLineParts`

first line parts

``` swift
public var firstLineParts: [String] = []
```

### `_firstLine`

firstline

``` swift
public var _firstLine: String = ""
```

### `firstLine`

``` swift
public var firstLine: String? 
```

### `isMsearch`

test if it is mesarch

``` swift
public var isMsearch: Bool 
```

### `isNotify`

test if it is notify

``` swift
public var isNotify: Bool 
```

### `isHttpResponse`

test if it is http response

``` swift
public var isHttpResponse: Bool 
```

### `isNotifyAlive`

test if it is notify alive

``` swift
public var isNotifyAlive: Bool 
```

### `isNotifyUpdate`

test if it is notify update

``` swift
public var isNotifyUpdate: Bool 
```

### `isNotifyByeBye`

test if it is notify byebye

``` swift
public var isNotifyByeBye: Bool 
```

### `nts`

NTS (Notify Types)

``` swift
public var nts: UPnPNts? 
```

### `usn`

USN

``` swift
public var usn: UPnPUsn? 
```

### `description`

``` swift
public var description: String 
```

## Methods

### `read(text:)`

Read from string

``` swift
public static func read(text: String) -> SSDPHeader 
```
