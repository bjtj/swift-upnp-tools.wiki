# SSDPHeader

``` swift
public class SSDPHeader : OrderedCaseInsensitiveProperties 
```

## Inheritance

[`OrderedCaseInsensitiveProperties`](./OrderedCaseInsensitiveProperties)

## Properties

### `firstLineParts`

``` swift
public var firstLineParts: [String] = []
```

### `_firstLine`

``` swift
public var _firstLine: String = ""
```

### `firstLine`

``` swift
public var firstLine: String? 
```

### `isMsearch`

``` swift
public var isMsearch: Bool 
```

### `isNotify`

``` swift
public var isNotify: Bool 
```

### `isHttpResponse`

``` swift
public var isHttpResponse: Bool 
```

### `isNotifyAlive`

``` swift
public var isNotifyAlive: Bool 
```

### `isNotifyUpdate`

``` swift
public var isNotifyUpdate: Bool 
```

### `isNotifyByeBye`

``` swift
public var isNotifyByeBye: Bool 
```

### `nts`

``` swift
public var nts: NTS? 
```

### `usn`

``` swift
public var usn: UPnPUsn? 
```

### `description`

``` swift
public var description: String 
```

## Methods

### `read(text:)`

``` swift
public static func read(text: String) -> SSDPHeader 
```
