# UPnPControlPointDelegate

UPnP ControlPoint Delegate

``` swift
public protocol UPnPControlPointDelegate 
```

## Requirements

### ssdpHeader(\_:​\_:​\_:​)

Handle ssdp header

``` swift
@discardableResult func ssdpHeader(_ address: (String, Int32)?, _ ssdpHeader: SSDPHeader?, _ error: Error?) -> [SSDPHeader]?
```

### onDeviceAdded(device:​)

On Device Added

``` swift
func onDeviceAdded(device: UPnPDevice)
```

### onDeviceRemoved(device:​)

On Device Removed

``` swift
func onDeviceRemoved(device: UPnPDevice)
```

### eventPropperties(subscriber:​properties:​error:​)

Handle event property

``` swift
func eventPropperties(subscriber: UPnPEventSubscriber?, properties: UPnPEventProperties?, error: Error?) throws
```

### subscription(added:​)

subscription changed

``` swift
func subscription(added subscriber: UPnPEventSubscriber)
```

### subscription(removed:​)

subscription changed

``` swift
func subscription(removed subscriber: UPnPEventSubscriber)
```
