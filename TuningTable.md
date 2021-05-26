# TuningTable

TuningTable provides high-level methods to create musically useful tuning tables

``` swift
public class TuningTable: TuningTableBase 
```

## Inheritance

[`TuningTableBase`](./TuningTableBase)

## Initializers

### `init()`

Initialization for standard default 12 tone equal temperament

``` swift
override public init() 
```

## Properties

### `masterSet`

an octave-based array of linear frequencies, processed to spread across all midi note numbers

``` swift
public private(set) var masterSet 
```

### `middleCNoteNumber`

Note number for standard reference note

``` swift
public var middleCNoteNumber: MIDINoteNumber = 60 
```

### `middleCFrequency`

Frequency of standard reference note
equivalent to noteToHz:​ return 440. \* exp2((60 - 69)/12.)

``` swift
public var middleCFrequency: Frequency = 261.625_565_300_6 
```

### `middleCOctave`

Octave number for standard reference note.  Can be negative
..., -2, -1, 0, 1, 2, ...

``` swift
public var middleCOctave: Int = 0 
```

### `etNNPitchBendRangeDown`

Range of downwards Pitch Bend used in etNN calculation.  Must match your synthesizer's pitch bend DOWN range
etNNPitchBendRangeDown and etNNPitchBendRangeUp must cover a spread that is
greater than the maximum distance between two notes in your octave.

``` swift
public var etNNPitchBendRangeDown: Cents = -50 
```

### `etNNPitchBendRangeUp`

Range of upwards Pitch Bend used in etNN calculation.  Must match your synthesizer's pitch bend UP range
etNNPitchBendRangeDown and etNNPitchBendRangeUp must cover a spread that is
greater than the maximum distance between two notes in your octave.

``` swift
public var etNNPitchBendRangeUp: Cents = 50 
```

### `npo`

Notes Per Octave:​ The count of the masterSet array

``` swift
override public var npo: Int 
```

## Methods

### `momentOfSymmetry(generator:level:murchana:)`

Creates a "Nested 2-interval pattern", or "Moment of Symmetry"
From Erv Wilson.  See http:​//anaphoria.com/wilsonintroMOS.html

``` swift
public func momentOfSymmetry(generator gInput: Double = 7.0 / 12.0,
                                 level lInput: Int = 5,
                                 murchana mInput: Int = 0) -> Int 
```

#### Parameters

  - gInput: A Double on \[0, 1\]
  - lInput: An Int on \[0, 7\]
  - mInput: The mode of the scale...degrees are normalized by the frequency at this index

#### Returns

Number of notes per octave

### `hexany(_:_:_:_:)`

Create a hexany from 4 frequencies (4 choose 2)
From Erv Wilson.  See http:​//anaphoria.com/dal.pdf and http:​//anaphoria.com/hexany.pdf

``` swift
@discardableResult public func hexany(_ A: Frequency, _ B: Frequency, _ C: Frequency, _ D: Frequency) -> Int 
```

#### Parameters

  - A: First of the master set of frequencies
  - B: Second of the master set of frequencies
  - C: Third of the master set of frequencies
  - D: Fourth of the master set of frequencies

### `majorTetrany(_:_:_:_:)`

Create a major tetrany from 4 frequencies (4 choose 1)

``` swift
@discardableResult public func majorTetrany(_ A: Frequency,
                                                _ B: Frequency,
                                                _ C: Frequency,
                                                _ D: Frequency) -> Int 
```

#### Parameters

  - A: First of the master set of frequencies
  - B: Second of the master set of frequencies
  - C: Third of the master set of frequencies
  - D: Fourth of the master set of frequencies

### `minorTetrany(_:_:_:_:)`

Create a hexany from 4 frequencies (4 choose 3)

``` swift
@discardableResult public func minorTetrany(_ A: Frequency,
                                                _ B: Frequency,
                                                _ C: Frequency,
                                                _ D: Frequency) -> Int 
```

#### Parameters

  - A: First of the master set of frequencies
  - B: Second of the master set of frequencies
  - C: Third of the master set of frequencies
  - D: Fourth of the master set of frequencies

### `defaultTuning()`

Default tuning table is 12ET.

``` swift
public func defaultTuning() -> Int 
```

### `twelveToneEqualTemperament()`

Create 12-tone equal temperament

``` swift
public func twelveToneEqualTemperament() -> Int 
```

### `thirtyOneEqualTemperament()`

Create 31-tone equal temperament

``` swift
public func thirtyOneEqualTemperament() -> Int 
```

### `equalTemperament(notesPerOctave:)`

Create an equal temperament with notesPerOctave

``` swift
public func equalTemperament(notesPerOctave npo: Int) -> Int 
```

  - parameter notesPerOctave divides the octave equally by this many steps
    From Erv Wilson.  See http://anaphoria.com/MOSedo.pdf

### `khiasmos22Indian()`

Set tuning to 22 Indian Scale.
From Erv Wilson.  See http:​//anaphoria.com/Khiasmos.pdf

``` swift
@discardableResult public func khiasmos22Indian() -> Int 
```

### `presetPersian17NorthIndian00_17()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian00_17() -> Int 
```

### `presetPersian17NorthIndian01Kalyan()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian01Kalyan() -> Int 
```

### `presetPersian17NorthIndian02Bilawal()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian02Bilawal() -> Int 
```

### `presetPersian17NorthIndian03Khamaj()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian03Khamaj() -> Int 
```

### `presetPersian17NorthIndian04KafiOld()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian04KafiOld() -> Int 
```

### `presetPersian17NorthIndian05Kafi()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian05Kafi() -> Int 
```

### `presetPersian17NorthIndian06Asawari()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian06Asawari() -> Int 
```

### `presetPersian17NorthIndian07Bhairavi()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian07Bhairavi() -> Int 
```

### `presetPersian17NorthIndian08Marwa()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian08Marwa() -> Int 
```

### `presetPersian17NorthIndian09Purvi()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian09Purvi() -> Int 
```

### `presetPersian17NorthIndian10Lalit2()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian10Lalit2() -> Int 
```

### `presetPersian17NorthIndian11Todi()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian11Todi() -> Int 
```

### `presetPersian17NorthIndian12Lalit()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian12Lalit() -> Int 
```

### `presetPersian17NorthIndian13NoName()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian13NoName() -> Int 
```

### `presetPersian17NorthIndian14AnandBhairav()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian14AnandBhairav() -> Int 
```

### `presetPersian17NorthIndian15Bhairav()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian15Bhairav() -> Int 
```

### `presetPersian17NorthIndian16JogiyaTodi()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian16JogiyaTodi() -> Int 
```

### `presetPersian17NorthIndian17Madhubanti()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian17Madhubanti() -> Int 
```

### `presetPersian17NorthIndian18NatBhairav()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian18NatBhairav() -> Int 
```

### `presetPersian17NorthIndian19AhirBhairav()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian19AhirBhairav() -> Int 
```

### `presetPersian17NorthIndian20ChandraKanada()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian20ChandraKanada() -> Int 
```

### `presetPersian17NorthIndian21BasantMukhari()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian21BasantMukhari() -> Int 
```

### `presetPersian17NorthIndian22Champakali()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian22Champakali() -> Int 
```

### `presetPersian17NorthIndian23Patdeep()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian23Patdeep() -> Int 
```

### `presetPersian17NorthIndian24MohanKauns()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian24MohanKauns() -> Int 
```

### `presetPersian17NorthIndian25Parameswari()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetPersian17NorthIndian25Parameswari() -> Int 
```

### `presetRecurrenceRelation01()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
@discardableResult public func presetRecurrenceRelation01() -> Int 
```

### `scalaFile(_:)`

Use a Scala file to write the tuning table. Returns notes per octave or nil when file couldn't be read.

``` swift
public func scalaFile(_ filePath: String) -> Int? 
```

### `frequencies(fromScalaString:)`

Get frequencies from a Scala string

``` swift
public func frequencies(fromScalaString rawStr: String?) -> [Frequency] 
```

### `presetHighlandBagPipes()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
public func presetHighlandBagPipes() -> Int 
```

### `presetDiaphonicTetrachord()`

From Erv Wilson.  See http:​//anaphoria.com/genus.pdf

``` swift
public func presetDiaphonicTetrachord() -> Int 
```

### `etNNPitchBend(NN:)`

Given the tuning table's MIDINoteNumber NN return an TuningTableETNN
of the equivalent 12ET MIDINoteNumber plus Pitch Bend
Returns nil if the tuning table's MIDINoteNumber cannot be mapped to 12ET

``` swift
public func etNNPitchBend(NN nn: MIDINoteNumber) -> TuningTableETNN? 
```

#### Parameters

  - nn: The tuning table's Note Number

### `delta12ET(NN:)`

Given the tuning table's MIDINoteNumber NN return an
TuningTableETNN of the equivalent 12ET MIDINoteNumber plus Pitch Bend
Returns nil if the tuning table's MIDINoteNumber cannot be mapped to 12ET

``` swift
public func delta12ET(NN nn: MIDINoteNumber) -> TuningTableDelta12ET? 
```

#### Parameters

  - nn: The tuning table's Note Number

### `tuningTable(fromFrequencies:)`

Create the tuning using the input masterSet

``` swift
@discardableResult public func tuningTable(fromFrequencies inputMasterSet: [Frequency]) -> Int 
```

#### Parameters

  - inputMasterSet: An array of frequencies, i.e., the "masterSet"

### `tuning12ETDeviation(centsArray:)`

Create the tuning based on deviations from 12ET by an array of cents

``` swift
public func tuning12ETDeviation(centsArray: [Cents]) 
```

#### Parameters

  - centsArray: An array of 12 Cents. 12ET will be modified by the centsArray, including deviations which result in a root less than 1.0

### `masterSetInCents()`

Renders and returns the masterSet values as an array of cents

``` swift
public func masterSetInCents() -> [Cents] 
```
