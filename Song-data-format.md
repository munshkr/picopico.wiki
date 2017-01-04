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
| Notes (wlen)         | 3      | $50-$5d | wlen  | 0..65535   |      |               |
| Notes (wq)           | 3      | $60-$6d | wq    | 0..65535   |      |               |
| Notes (wlen+wq)      | 5      | $70-$7d | wlen  | 0..65535   | wq   | 0..65535      |
| Pattern              | 3      | $80     | pat   | (pointer)  |      |               |
| Loop Start Marker    | 2      | $81     | times | 1..255     |      |               |
| Loop End Marker      | 1      | $82     |       |            |      |               |
| Note Length          | 2      | $83     | len   | 0..255     |      |               |
| Note Length (word)   | 3      | $84     | wlen  | 0..65535   |      |               |
| Quantization Length  | 2      | $85     | q     | 0..255     |      |               |
| Quant. Length (word) | 3      | $86     | wq    | 0..65535   |      |               |
| Octave               | 2      | $87     | v     | 0..7       |      |               |
| Increase Octave      | 1      | $88     |       |            |      |               |
| Decrease Octave      | 1      | $89     |       |            |      |               |
| Transpose            | 2      | $8a     | v     | -127..128  |      |               |
| Volume               | 2      | $8b     | v     | 0..15      |      |               |
| Increase Volume      | 1      | $8c     |       |            |      |               |
| Decrease Volume      | 1      | $8d     |       |            |      |               |
| Pitch                | 2      | $8e     | v     | -127..128  |      |               |
| ADSR Envelope        | 3      | $8f     | ad    | 0..65535   | sr   | 0..65535      |
| Filter Type          | 2      | $90     | type  | 0..7       |      |               |
| Waveform             | 3      | $91     | v     | 0..15      |      |               |
| Pulse Width          | 3      | $92     | v     | 0..65535   |      |               |
| Waveform Seq         | 3      | $93     | seq   | (pointer)  |      |               |
| PWM Seq              | 3      | $94     | wseq  | (pointer)  |      |               |
| Note Seq             | 3      | $95     | seq   | (pointer)  |      |               |
| Pitch Seq            | 3      | $96     | seq   | (pointer)  |      |               |
| Absolute Pitch Seq   | 3      | $97     | wseq  | (pointer)  |      |               |
| Cutoff Frequency Seq | 3      | $98     | wseq  | (pointer)  |      |               |
| Resonance Seq        | 3      | $99     | seq   | (pointer)  |      |               |

#### Notes

* `len` operand represents the note lengths and is expressed in *frames*.

* `wlen` is the same as `len` but operand is a word instead of a byte.

* `q` and `wq` operands represents quantization length, in byte and word sizes.
  Quantization length is expressed in *frames*.

* `ad` and `sr` operands refer to SID registers for Attack-Decay and
  Sustain-Release respectively.

* `seq` and `wseq` operands are pointers to 8-bit and 16-bit sequences
  respectively (see below).


## Sequences

Similarly to song sequences, integer sequences have instructions with operands.

* `LoopMarker`: When used, player will loop between loop marker and release marker (or end of sequence, if not available), until note is released.

* `ReleaseMarker`: When used, player will stop at release marker while note is on (or loop between loop marker, if available), and continue playing when note is released.

* `Value`: A single value.  Operand is a byte or word for an 8-bit or 16-bit
  sequence respectively.

#### 8-bit sequences

Values have a range of 0 and 252.

| Instruction   | Length | Opcode  |
|---------------|--------|---------|
| Value         | 1      | $00-$fc |
| LoopMarker    | 1      | $fd     |
| ReleaseMarker | 1      | $fe     |
| End           | 1      | $ff     |

#### 16-bit sequences

Values have a range of 0 and 65532, and are encoded in little endian (low byte first). For example, `$ff56` -> $56, $ff`. This way, the decoder knows that `$ff` is the high byte of a Value, and not the End opcode.

| Instruction   | Length | Opcode      |
|---------------|--------|-------------|
| Value         | 2      | $0000-$fffc |
| LoopMarker    | 1      | $fd         |
| ReleaseMarker | 1      | $fe         |
| End           | 1      | $ff         |