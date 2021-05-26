# TuningTableBase

TuningTableBase provides low-level methods for creating
arbitrary mappings of midi note numbers to musical frequencies
The default behavior is "12-tone equal temperament" so
we can integrate in non-microtonal settings with backwards compatibility

``` swift
open class TuningTableBase: NSObject 
```

## Inheritance

`NSObject`

## Nested Type Aliases

### `Frequency`

For clarity, typealias Frequency as a Double

``` swift
public typealias Frequency = Double
```

### `Cents`

For clarify, typealias Cents as a Double.
Cents = 1200 \* log2(Frequency)

``` swift
public typealias Cents = Double
```

## Initializers

### `init()`

Initialization for standard default 12 tone equal temperament

``` swift
override public init() 
```

## Properties

### `NYQUIST`

Standard Nyquist frequency

``` swift
public static let NYQUIST: Frequency = Settings.sampleRate / 2
```

### `midiNoteCount`

Total number of MIDI Notes available to play

``` swift
public static let midiNoteCount = 128
```

### `npo`

Notes Per Octave:​ The count of the frequency array
Defaults to 12 for the base class...should be overridden by subclasses

``` swift
public var npo: Int 
```

## Methods

### `frequency(forNoteNumber:)`

Return the Frequency for the given MIDINoteNumber

``` swift
public func frequency(forNoteNumber noteNumber: MIDINoteNumber) -> Frequency 
```

### `setFrequency(_:at:)`

Set frequency of a given note number

``` swift
public func setFrequency(_ frequency: Frequency, at noteNumber: MIDINoteNumber) 
```
