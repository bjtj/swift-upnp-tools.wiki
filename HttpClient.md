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
public init(url: URL, delegate: HttpClientDelegate?) 
```

### `init(url:method:data:contentType:delegate:)`

``` swift
public init(url: URL, method: String?, data: Data?, contentType: String?, delegate: HttpClientDelegate?) 
```

### `init(url:method:fields:delegate:)`

``` swift
public init(url: URL, method: String?, fields: [KeyValuePair]?, delegate: HttpClientDelegate?) 
```

### `init(url:method:data:contentType:fields:delegate:)`

``` swift
public init(url: URL, method: String?, data: Data?, contentType: String?, fields: [KeyValuePair]?, delegate: HttpClientDelegate?) 
```

## Methods

### `start()`

Start request

``` swift
public func start() 
```
