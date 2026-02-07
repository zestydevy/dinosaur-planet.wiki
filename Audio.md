# Audio

- [AUDIO.tab](#audiotab)
- [AUDIO.bin](#audiobin)
- [SFX.tab](#sfxtab)
- [SFX.bin](#sfxbin)
- [AMBIENT.tab](#ambienttab)
- [AMBIENT.bin](#ambientbin)
- [MUSIC.tab](#musictab)
- [MUSIC.bin](#musicbin)
- [MPEG.tab](#mpegtab)
- [MPEG.bin](#mpegbin)

## AUDIO.tab
| Offset | Size | Type | Description |
|-|-|-|-|
| 0x0 | 0x4 | u32 | SFX sound definitions offset |
| 0x4 | 0x4 | u32 | Music sequence file offset |
| 0x8 | 0x4 | u32 | Ambience sequence file offset |
| 0xC | 0x54 | u32\[21\] | AL FX offsets |
| 0x60 | 0x4 | u32 | AL FX table offset |
| 0x64 | 0x4 | u32 | AUDIO.bin size |
| 0x68 | 0x4 | u32 | EOF (0xFFFFFFFF) |

## AUDIO.bin
AUDIO.bin contains the following in order:
1. [SFX sound definitions](#sfx-sound-definition-list).
2. Music [`ALSeqFile`](#alseqfile) followed by the actual music sequence data.
3. Ambience [`ALSeqFile`](#alseqfile) followed by the actual ambience sequence data.
4. 21 custom [audio effects](#audio-effect) (AL FX).
5. [AL FX table](#al-fx-table).

See [AUDIO.tab](#audiotab) for the locations of each.

### SFX Sound Definition List
A contiguous list of sound definitions. The total number of definitions is calculated by `(endOffset - startOffset) / 0xE`, where `startOffset` is the start offset of the sound definitions and `endOffset` is the start offset of the music sequence file.

#### Sound Definition Structure
Size: 0xE
| Offset | Size | Type | Description |
|-|-|-|-|
| 0x0 | 0x2 | u16 | Bit 15 = Is MP3*, Bits 14-0 = sound ID |
| 0x2 | 0x1 | u8 | Volume |
| 0x3 | 0x1 | u8 |  |
| 0x4 | 0x1 | u8 | Pitch (100 = base pitch, a value of 0 is defaulted to 100) |
| 0x5 | 0x1 | u8 | Pan |
| 0x6 | 0x1 | u8 |  |
| 0x7 | 0x1 | u8 | Volume falloff |
| 0x8 | 0x2 | u16 |  |
| 0xA | 0x2 | u16 | Falloff near (max volume used when within this radius) |
| 0xC | 0x2 | u16 | Falloff far (0 volume used when outside this radius) |

\* MPEG sound IDs within a sound definition start counting at 1 instead of 0. Non-MPEG sound IDs start at 0.

### ALSeqFile
A standard libnaudio `ALSeqFile` structure. See the libnaudio headers for more information. 

In AUDIO.bin, the actual data for each sequence follows the `ALSeqFile` structure. Note that the address of the data for each individual sequence is aligned to 4 bytes.

### Audio Effect
An Audio Library (libnaudio) effect as described by the N64 Programming Manual, Chapter 17.

Note: Exactly 0x18C bytes is reserved in AUDIO.bin for each individual audio effect, even though the actual effects take up much less space in practice.

#### Effect Structure
| Offset | Size | Type | Description |
|-|-|-|-|
| 0x0 | 0x4 | s32 | **sections**: The total number of sections in the effect. |
| 0x4 | 0x4 | s32 | **length**: The total length of delay memory of the effect. |
| 0x8 | ... | [EffectSection](#effect-section)\[sections\] | Each effect section. |

#### Effect Section
| Offset | Size | Type | Description |
|-|-|-|-|
| 0x00 | 0x4 | s32 | **input**: Input address of this section. |
| 0x04 | 0x4 | s32 | **output**: Output address of this section. |
| 0x08 | 0x4 | s32 | **fbcoef**: Feedback coefficient. |
| 0x0C | 0x4 | s32 | **ffcoef**: Feedforward coefficient. |
| 0x10 | 0x4 | s32 | **gain** |
| 0x14 | 0x4 | s32 | **chorus rate**: Modulation frequency. |
| 0x18 | 0x4 | s32 | **chorus depth**: Modulation depth. |


### AL FX Table
Contains the AUDIO.tab index of the 2nd audio effect. A side effect of this is that indexing the audio effects relative to this value results in the index of -1 pointing to the first effect, which is the only empty effect.

#### AL FX Table Structure
Size: 0x4
| Offset | Size | Type | Description |
|-|-|-|-|
| 0x0 | 0x4 | u32 | AUDIO.tab index of the 2nd audio effect. |

## SFX.tab
SFX.tab maps out the locations of the SFX `ALBankFile` and wave table in SFX.bin.

| Offset | Size | Type | Description |
|-|-|-|-|
| 0x0 | 0x4 | u32 | Bank file start offset |
| 0x4 | 0x4 | u32 | Wavetable start offset / bank file end offset |
| 0x8 | 0x4 | u32 | Wavetable end offset |
| 0xC | 0x4 | u32 | EOF (0xFFFFFFFF) |

## SFX.bin
SFX.bin contains a single libnaudio `ALBankFile` (including all child structures) at the start of the file and is followed by the bank file's wave table data. Refer to [SFX.tab](#sfxtab) for the exact offsets.

The SFX bank file is expected to contain a single bank with a single instrument, where each sound effect is a sound in the instrument. Note that the game interprets the `ALEnvelope` and `ALKeyMap` structures differently for SFX compared to how sequences interpret them.

## AMBIENT.tab
AMBIENT.tab maps out the locations of the ambience `ALBankFile` and wave table in AMBIENT.bin.

| Offset | Size | Type | Description |
|-|-|-|-|
| 0x0 | 0x4 | u32 | Bank file start offset |
| 0x4 | 0x4 | u32 | Wavetable start offset / bank file end offset |
| 0x8 | 0x4 | u32 | Wavetable end offset |
| 0xC | 0x4 | u32 | EOF (0xFFFFFFFF) |

## AMBIENT.bin
AMBIENT.bin contains a single libnaudio `ALBankFile` (including all child structures) at the start of the file and is followed by the bank file's wave table data. Refer to [AMBIENT.tab](#ambienttab) for the exact offsets.

## MUSIC.tab
MUSIC.tab maps out the locations of the music `ALBankFile` and wave table in MUSIC.bin.

| Offset | Size | Type | Description |
|-|-|-|-|
| 0x0 | 0x4 | u32 | Bank file start offset |
| 0x4 | 0x4 | u32 | Wavetable start offset / bank file end offset |
| 0x8 | 0x4 | u32 | Wavetable end offset |
| 0xC | 0x4 | u32 | EOF (0xFFFFFFFF) |

## MUSIC.bin
MUSIC.bin contains a single libnaudio `ALBankFile` (including all child structures) at the start of the file and is followed by the bank file's wave table data. Refer to [MUSIC.tab](#musictab) for the exact offsets.

## MPEG.tab
MPEG.tab lists the start offsets of each MPEG file in MPEG.bin. The total number of MPEG files can be found by calculating `(tabFileSize / 4) - 1`.

| Offset | Size | Type | Description |
|-|-|-|-|
| 0x0 | 0x4 | u32 | MPEG file 1 offset |
| ... | ... | ... | etc... |
| ... | 0x4 | u32 | End offset of last file |

## MPEG.bin
MPEG.bin is a contiguous list of MPEG files. The offset of each MPEG file is 4 byte aligned. See [MPEG.tab](#mpegtab) for the offsets of each file. The size of each file is calculated by subtracting the offset from the offset of the next file (i.e. `size = mpegTab[i + 1] - mpegTab[i]`).

