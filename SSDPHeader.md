# SSDPHeader

SSDP Header

``` swift
public class SSDPHeader : OrderedCaseInsensitiveProperties 
```

## Inheritance

[`OrderedCaseInsensitiveProperties`](./OrderedCaseInsensitiveProperties)

## Properties

### `firstLine`

firstline

``` swift
public var firstLine: String 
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

### `nt`

NT

``` swift
public var nt: String? 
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

### `location`

Location

``` swift
public var location: String? 
```

### `description`

Description

``` swift
public var description: String 
```

## Methods

### `read(text:)`

Read from string

``` swift
public static func read(text: String) -> SSDPHeader? 
```
