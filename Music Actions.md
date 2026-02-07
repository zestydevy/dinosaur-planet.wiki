## MUSICACTIONS.bin
MUSICACTIONS.bin is a contiguous list of [music actions](#music-action-structure). The number of music actions can be calculated by `musicActionsBinSize / 0x20`.

Music actions are used to update the state of AMSEQ's (DLL 5) sequence players, setting properties such as the sequence ID, volume, and triggering fades.

### Music Action Structure
Size: 0x20

| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | | u8 | Unused. |
| 0x1 | | u8 | Unused. |
| 0x2 | distFalloffExp | u8 | If 2, distance fade uses a squared falloff. Does nothing with any other value. |
| 0x3 | | u8 | ? Falloff related. |
| 0x4 | distFalloffStart | u16 | Full volume if focus object* is less than this distance away. |
| 0x6 | distFalloffEnd | u16 | Zero volume if focus object* is more than this distance away. |
| 0x8 | | u32 | Unused. |
| 0xC | | u32 | Unused. |
| 0x10 | playerNo | u8 | The AMSEQ player to use. 0 and 1 are ambience players. 2 and 3 are music players. |
| 0x11 | seqID | u8 | The sequence ID to play. The `playerNo` determines the sequence bank to index (0-1 = [AMBIENT.bin](Audio#ambientbin) bank, 2-3 = [MUSIC.bin](Audio#musicbin) bank). |
| 0x12 | volume | u8 | Volume on a scale from 0-127. |
| 0x13 | bpm | u8 | Beats per minute. If not zero, sets the initial tempo of the sequence player. |
| 0x14 | | u8 | Unused. |
| 0x15 | fadeTimeDs | u8 | The time it takes to fade volume in/out in tenths of a second (deciseconds). |
| 0x16 | | u16 | ? Related to sequence channels. |
| 0x18 | | u16 | ? Related to sequence channels. |
| 0x1A | | u16 | ? Related to sequence channels. |
| 0x1C | | u32 | Unused. |

\* Usually, the focus object is the camera.
