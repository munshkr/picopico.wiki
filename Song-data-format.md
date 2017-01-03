## Song program instructions

The following table describes each instruction in the song data table, along
with its opcode and operands (if appropriate).

| Instruction          | Length | Opcode  | Op 1  | Range      | Op 2 | Range         |
|----------------------|--------|---------|-------|------------|------|---------------|
| Note: C              | 1      | $00     |       |            |      |               |
| Note: C# / Db        | 1      | $01     |       |            |      |               |
| Note: D              | 1      | $02     |       |            |      |               |
| Note: D# / Eb        | 1      | $03     |       |            |      |               |
| Note: E              | 1      | $04     |       |            |      |               |
| Note: F              | 1      | $05     |       |            |      |               |
| Note: F# / Gb        | 1      | $06     |       |            |      |               |
| Note: G              | 1      | $07     |       |            |      |               |
| Note: G# / Ab        | 1      | $08     |       |            |      |               |
| Note: A              | 1      | $09     |       |            |      |               |
| Note: A# / Bb        | 1      | $0a     |       |            |      |               |
| Note: B              | 1      | $0b     |       |            |      |               |
| Note: Rest           | 1      | $0c     |       |            |      |               |
| Notes (len)          | 2      | $10-$1d | len   | 0..255     |      |               |
| Notes (q)            | 2      | $20-$2d | q     | 0..255     |      |               |
| Notes (len+q)        | 3      | $30-$3d | len   | 0..255     | q    | 0..255        |
| Pattern              | 3      | $80     | pat   | (pointer)  |      |               |
| Loop Start Marker    | 2      | $81     | times | 1..255     |      |               |
| Loop End Marker      | 1      | $82     |       |            |      |               |
| Note Length          | 2      | $83     | len   | 0..255     |      |               |
| Quantization Length  | 2      | $84     | q     | 0..255     |      |               |
| Octave               | 2      | $85     | v     | 0..7       |      |               |
| Increase Octave      | 1      | $86     |       |            |      |               |
| Decrease Octave      | 1      | $87     |       |            |      |               |
| Transpose            | 2      | $88     | v     | -127..128  |      |               |
| Volume               | 2      | $89     | v     | 0..15      |      |               |
| Increase Volume      | 1      | $8a     |       |            |      |               |
| Decrease Volume      | 1      | $8b     |       |            |      |               |
| Pitch                | 2      | $8c     | v     | -127..128  |      |               |
| Note Seq             | 3      | $8d     | seq   | (pointer)  |      |               |
| Pitch Seq            | 3      | $8e     | seq   | (pointer)  |      |               |
| Absolute Pitch Seq   | 3      | $8f     | wseq  | (pointer)  |      |               |

#### Notes

* `len` operand represents the note lengths.

* `q` operand represents quantization length.

* `seq` and `wseq` operands are pointers to 8-bit and 16-bit sequences
  respectively (see below).


## Sequences

Similarly to song sequences, integer sequences have instructions with operands.

* `JumpMarker`: When used, player will track that position and go back there
  once sequence finishes.  This will make the sequence loop indefinitely.

* `Value`: A single value.  Operand is a byte or word for an 8-bit or 16-bit
  sequence respectively.

* `Repeat`: Repeats `val` a number of times specified by `times`.

  An MML Repeat value is converted to one or multiple `Repeat` instructions,
  unless the repeat number is lesser than 255.

* `Loop`: Generates a subsequence of values using `val` as a
  starting value and for each frame, adding `step` value to it a number of
  times specified by `times`.

  An MML Range is converted to one or multiple `LoopStep` instructions,
  depending on the number (`times`) and size (`step`) of the original range
  step.


#### 8-bit sequences

| Instruction  | Length | Opcode | Op 1  | Range  | Op 2  | Range  | Op 3 | Range     |
|--------------|--------|--------|-------|--------|-------|--------|------|-----------|
| JumpMarker   | 1      | $00    |       |        |       |        |      |           |
| Value        | 2      | $02    | val   | 0..255 |       |        |      |           |
| Repeat       | 3      | $04    | val   | 0..255 | times | 1..255 |      |           |
| Loop         | 4      | $06    | val   | 0..255 | times | 1..255 | step | -128..127 |

#### 16-bit sequences

| Instruction  | Length | Opcode | Op 1  | Range    | Op 2  | Range    | Op 3 | Range     |
|--------------|--------|--------|-------|----------|-------|----------|------|-----------|
| JumpMarker   | 1      | $08    |       |          |       |          |      |           |
| Value        | 3      | $0a    | val   | 0..65535 |       |          |      |           |
| Repeat       | 4      | $0c    | val   | 0..65535 | times | 1..255   |      |           |
| Loop         | 5      | $0e    | val   | 0..65535 | times | 1..255   | step | -128..127 |