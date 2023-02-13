# HttpClient

Simple Http Client

``` swift
public class HttpClient 
```

## Nested Type Aliases

### `httpClientHandler`

Http Client Handler

``` swift
public typealias httpClientHandler = (Data?, URLResponse?, Error?) -> Void
```

## Initializers

### `init(url:)`

``` swift
public init(url: URL) 
```

### `init(url:fields:delegate:)`

``` swift
public init(url: URL, fields: [KeyValuePair], delegate: httpClientHandler?) 
```

### `init(url:delegate:)`

``` swift
public init(url: URL, delegate: httpClientHandler?) 
```

### `init(url:method:data:contentType:delegate:)`

``` swift
public init(url: URL, method: String, data: Data, contentType: String, delegate: httpClientHandler?) 
```

### `init(url:method:fields:delegate:)`

``` swift
public init(url: URL, method: String, fields: [KeyValuePair], delegate: httpClientHandler?) 
```

### `init(url:method:data:contentType:fields:delegate:)`

``` swift
public init(url: URL, method: String, data: Data, contentType: String, fields: [KeyValuePair], delegate: httpClientHandler?) 
```

## Properties

### `closeConn`

Set request header field `Connection` to `close`

``` swift
public var closeConn: Bool = true
```

## Methods

### `start()`

Start Request

``` swift
public func start() 
```
