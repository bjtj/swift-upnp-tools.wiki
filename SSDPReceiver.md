# SSDPReceiver

SSDP Receiver

``` swift
public class SSDPReceiver 
```

## Nested Type Aliases

### `ssdpHandler`

SSDP handler

``` swift
public typealias ssdpHandler = (((hostname:String, port: Int32)?, SSDPHeader?) -> [SSDPHeader]?)
```

  - Parameter address (hostname, port)

  - Parameter ssdp header

  - Return ssdp headers to reponse

## Initializers

### `init?(handler:)`

``` swift
public init?(handler: SSDPReceiver.ssdpHandler? = nil) throws 
```

## Properties

### `running`

is running

``` swift
public var running: Bool 
```

## Methods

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
