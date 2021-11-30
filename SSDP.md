# SSDP

SSDP implmentation

``` swift
public class SSDP 
```

## Nested Type Aliases

### `ssdpHandler`

ssdp ssdp handler

``` swift
public typealias ssdpHandler = (((String, Int32)?, SSDPHeader?) -> Void)
```

## Properties

### `MCAST_HOST`

Multicast hostname

``` swift
public static var MCAST_HOST = "239.255.255.250"
```

### `MCAST_PORT`

Multicast port

``` swift
public static var MCAST_PORT = 1900
```

## Methods

### `sendMsearch(st:mx:bufferSize:handler:)`

Send m-search

``` swift
public static func sendMsearch(st: String, mx: Int, bufferSize: Int = 4096, handler: (SSDP.ssdpHandler)? = nil) 
```

#### Parameters

  - st: service type
  - mx: max timeout
  - handler: ssdp handler

### `notify(properties:)`

Notify

``` swift
public static func notify(properties: OrderedProperties) 
```
