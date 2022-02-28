## 音
```
from music21 import note, chord

noteA = note.Note("A4", quarterLength=1.0) #quaterLength: 音の長さ

#休符
rest = note.Rest()
rest.duration.quarterLength = 1.0

#和音
dMaj = chord.Chord(['D', 'F#', 'A'])
dMaj.notes  # D F# A
dMaj.notes[0].pitch # D
dMaj.duration.quarterLength=1.0
```

## midiから情報を取り出す
```
from music21 import converter, instrument

midi = converter.parse(file)

#トラックのリスト
parts = instrument.patitionByInstrument(midi)

#トラックから音情報を取り出す
parts.parts[0].recurse()
```