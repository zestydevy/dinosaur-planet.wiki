## FONTS.bin

| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | numFonts | u32 | Total number of fonts. |
| 0x4 | fonts | [FontData](#font-data-structure)\[numFonts\] | List of fonts. |

### Font Data Structure
> [!NOTE]
> Some sections of the font data structure are reserved for use at runtime and don't have meaning in FONTS.bin. These bytes are omitted from the following table.

> [!WARNING]
> TODO: Double check the x, y, charWidth, charHeight fields. These names seem to be a little wrong.

Size: 0x8C0
| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | name | CString | Name of the font. 31 characters maximum (excluding null-terminator). |
| 0x20 | x | u16 |  |
| 0x22 | y | u16 |  |
| 0x24 | charWidth | u16 |  |
| 0x26 | charHeight | u16 |  |
| - | - | - | - |
| 0x40 | textureIDs | s16\[64\] | TEX0/TEX1 indices. Specifies up to 64 textures to be used by the font. Unused slots should be -1. |
| - | - | - | - |
| 0x1C0 | letters | [FontCharData](#font-character-data-structure)\[224\] | Definitions for the printable ASCII character codes 32 (space) to (and including) 255.  |

### Font Character Data Structure
Size: 0x8
| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | textureIndex | u8 | An index into the font's [`textureIDs`](#font-data-structure). The referenced texture contains this character. A value of 0xFF indicates that there is no texture (e.g. used for whitespace characters). |
| 0x1 | kerning | u8 | Adjusts the horizontal gap between this glyph and the next-drawn glyph. |
| 0x2 | offsetX | s8 | A relative position offset for the character (when drawn to the screen). |
| 0x3 | offsetY | s8 | A relative position offset for the character (when drawn to the screen). |
| 0x4 | textureU | u8 | Texture-space coordinate for the top-left corner of the character's rectangular texture slice. |
| 0x5 | textureV | u8 | Texture-space coordinate for the top-left corner of the character's rectangular texture slice. |
| 0x6 | width | u8 | The width of the character's rectangular texture slice. |
| 0x7 | height | u8 | The height of the character's rectangular texture slice. |
