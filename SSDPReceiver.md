# SSDPReceiver

SSDP Receiver

``` swift
public class SSDPReceiver 
```

## Nested Type Aliases

### `monitoringHandler`

monitoring handler

``` swift
public typealias monitoringHandler = ((String?, Status) -> Void)
```

### `ssdpHandler`

SSDP handler

``` swift
public typealias ssdpHandler = (((hostname:String, port: Int32)?, SSDPHeader?, Error?) -> [SSDPHeader]?)
```

  - Return ssdp headers to reponse

#### Parameters

  - hostname: address (hostname, port)
  - port: ssdp header
  - error: error

### `ssdpListener`

``` swift
public typealias ssdpListener = (((hostname:String, port: Int32)?, SSDPHeader?, Error?) -> Void)
```

## Initializers

### `init(handler:)`

``` swift
public init(handler: SSDPReceiver.ssdpHandler? = nil) throws 
```

## Properties

### `running`

is running

``` swift
public var running: Bool 
```

## Methods

### `monitor(name:handler:)`

set monitor

``` swift
public func monitor(name: String?, handler: monitoringHandler?) 
```

### `listener(add:)`

add listener

``` swift
public func listener(add listener: @escaping ssdpListener) -> Listener 
```

### `listener(remove:)`

remove listener

``` swift
public func listener(remove listener: Listener) 
```

### `run()`

Run

``` swift
public func run() throws 
```

### `finish()`

Set finish

``` swift
public func finish() 
```
