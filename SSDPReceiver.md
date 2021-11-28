# SSDPReceiver

SSDP Receiver

``` swift
public class SSDPReceiver 
```

## Initializers

### `init?(handler:)`

``` swift
public init?(handler: SSDPHeaderHandler? = nil) throws 
```

## Properties

### `running`

is running

``` swift
public var running: Bool 
```

### `handler`

SSDP header handler

``` swift
public var handler: SSDPHeaderHandler?
```

## Methods

### `run()`

Run server

``` swift
public func run() throws 
```

### `finish()`

Set finishing flag

``` swift
public func finish() 
```
