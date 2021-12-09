# TimeBase

Time based object

``` swift
public class TimeBase 
```

## Initializers

### `init(timeout:)`

``` swift
public init(timeout: UInt64) 
```

## Properties

### `tick`

``` swift
public var tick: DispatchTime
```

### `timeout`

``` swift
public var timeout: UInt64
```

### `duration`

Duration in Seconds

``` swift
public var duration: UInt64 
```

### `isExpired`

Test if it is expired

``` swift
public var isExpired: Bool 
```

## Methods

### `renewTimeout()`

Renew timeout

``` swift
public func renewTimeout() 
```
