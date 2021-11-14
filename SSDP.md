# SSDP

SSDP implmentation

``` swift
public class SSDP 
```

## Properties

### `MCAST_HOST`

``` swift
public static var MCAST_HOST = "239.255.255.250"
```

### `MCAST_PORT`

``` swift
public static var MCAST_PORT = 1900
```

## Methods

### `sendMsearch(st:mx:handler:)`

Send m-search

``` swift
public static func sendMsearch(st: String, mx: Int, handler: (((String, Int32)?, SSDPHeader?) -> Void)? = nil) 
```

### `notify(properties:)`

Notify

``` swift
public static func notify(properties: OrderedProperties) 
```
