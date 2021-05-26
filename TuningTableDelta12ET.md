# TuningTableDelta12ET

helper object to simulate a Swift tuple for ObjC interoperability

``` swift
public class TuningTableDelta12ET: NSObject 
```

## Inheritance

`NSObject`

## Initializers

### `init(_:_:)`

Initialize tuning table

``` swift
public init(_ nn: MIDINoteNumber = 60, _ cents: Double = 0) 
```

#### Parameters

  - nn: Note number
  - cents: Detuning cents

## Properties

### `nn`

MIDI note number

``` swift
public var nn: MIDINoteNumber = 60
```

### `cents`

Detuning in cents

``` swift
public var cents: Double = 0
```
