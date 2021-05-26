# TuningTableETNN

helper object to simulate a Swift tuple for ObjC interoperability

``` swift
public class TuningTableETNN: NSObject 
```

## Inheritance

`NSObject`

## Initializers

### `init(_:_:)`

Initial tuning table with note number and pitch Bend

``` swift
public init(_ nn: MIDINoteNumber = 60, _ pb: Int = 16_384 / 2) 
```

#### Parameters

  - nn: Note Number
  - pb: Pitch Bend

## Properties

### `nn`

MIDI Note Nubmer

``` swift
public var nn: MIDINoteNumber = 60
```

### `pitchBend`

Pitch Bend

``` swift
public var pitchBend: Int = 16_384 / 2
```
