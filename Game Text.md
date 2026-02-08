- [GAMETEXT.tab](#gametexttab)
- [GAMETEXT.bin](#gametextbin)

## GAMETEXT.tab
GAMETEXT.tab maps out the contents of each game text language in GAMETEXT.bin. It contains a [header](#header) immediately followed by a [descriptor of each language](#language-header).

### Header
| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | langCount | u16 | Number of languages. |
| 0x2 | groupCount | u16 | Number of text groups (each language has the same number of text groups). |

### Language Header
| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | offset | u32 | Base offset of language in GAMETEXT.bin. |
| 0x4 | groupStrCounts | u8\[[groupCount](#header)\] | Number of strings in each text group. |
| ... | groupSizes | u16\[[groupCount](#header)\] | Size (in bytes) of each text group. |
| ... | groupOffsets | u16\[[groupCount](#header)\] | Offset (in bytes) of each text group. Relative to the language `offset`. |

## GAMETEXT.bin
GAMETEXT.bin contains the actual game text per language laid out as described by [GAMETEXT.tab](#gametexttab). It is simply a list of [game text groups](#text-group) that are located by referring to the [GAMETEXT.tab language headers](#language-header).

### Text Group
| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | commands | s16\[[strCount](#language-header)\] | The [command](#string-command) for each string. |
| ... | strings | CString\[[strCount](#language-header)\] | A contiguous list of null-terminated strings. |

### String Command
Each string starts with a command that affects how the string will be rendered (primarily by the subtitle system).

> [!WARNING]
> This list may be incomplete.

| Command | Value | Description |
|-|-|-|
| Duration | >0 | Sets how long (in milliseconds) the string should stay on screen. |
| Line break | 0 | Inserts a newline before the string. |
| Text color | >= -255 <= -1 | Sets the text color of the string (and any string going forward, until changed again). The lower byte stores an RGBA color in a [bit-packed format](#string-color-format). |
| Vertical align | -256 | Centers the string vertically. By default, strings are top-aligned. |
| Left align | -257 | Left-aligns the string. By default, strings are centered horizontally. |
| A button | -258 | Inserts an animated icon of an N64 controller A button before the string. |
| B button | -259 | Inserts an animated icon of an N64 controller B button before the string. |
| C-Left button | -260 | Inserts an animated icon of an N64 controller C-Left button before the string. |
| C-Right button | -261 | Inserts an animated icon of an N64 controller C-Right button before the string. |
| C-Down button | -262 | Inserts an animated icon of an N64 controller C-Down button before the string. |
| Z button | -263 | Inserts an animated icon of an N64 controller Z button before the string. |
| Control stick | -264 | Inserts an animated icon of an N64 controller control stick before the string. |

### String Color Format
String text colors are 8-bit RGBA with 2-bits per component. Each component is put through a lookup-table to determine the exact 0-255 color value it represents. Before decoding each component, the byte encoded in the [string command](#string-command) needs to be bitwise inverted (~).

Decoding a text color command:
```
RGB_LUT = [0, 72, 150, 255]
A_LUT = [128, 192, 255, 64]

rgba8 = ~(cmd & 0x00FF)
r = RGB_LUT[(rgba8 & 0b11000000) >> 6]
g = RGB_LUT[(rgba8 & 0b00110000) >> 4]
b = RGB_LUT[(rgba8 & 0b00001100) >> 2]
a =   A_LUT[(rgba8 & 0b00000011)]
```
