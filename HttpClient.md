# HttpClient

Simple Http Client

``` swift
public class HttpClient 
```

## Initializers

### `init(url:)`

``` swift
public init(url: URL) 
```

### `init(url:delegate:)`

``` swift
public init(url: URL, delegate: httpClientHandler?) 
```

### `init(url:method:data:contentType:delegate:)`

``` swift
public init(url: URL, method: String?, data: Data?, contentType: String?, delegate: httpClientHandler?) 
```

### `init(url:method:fields:delegate:)`

``` swift
public init(url: URL, method: String?, fields: [KeyValuePair]?, delegate: httpClientHandler?) 
```

### `init(url:method:data:contentType:fields:delegate:)`

``` swift
public init(url: URL, method: String?, data: Data?, contentType: String?, fields: [KeyValuePair]?, delegate: httpClientHandler?) 
```

## Methods

### `start()`

Start Request

``` swift
public func start() 
```
