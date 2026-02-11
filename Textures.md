- [TEX0.tab](#tex0tabtex1tab)
- [TEX0.bin](#tex0bintex1bin)
- [TEX1.tab](#tex0tabtex1tab)
- [TEX1.bin](#tex0bintex1bin)
- [TEXTABLE.bin](#textablebin)

## TEX0.tab/TEX1.tab
TEX0.tab and TEX1.tab map texture entries in [TEX0.bin](#tex0bintex1bin) and [TEX1.bin](#tex0bintex1bin) respectively. TEX0 contains textures intended for 2D (e.g. the HUD) and TEX1 contains textures intended for 3D (e.g. models).

| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | [entry](#texture-tab-entry)\[0\] | u32 | The first texture entry. |
| - | - | - | - |
| ... | lastEndOffset | u32 | The end TEX0.bin/TEX1.bin offset of the last texture entry. |
| ... | eof | u32 | EOF (0xFFFFFFFF) |

### Texture Tab Entry
TEX0.tab and TEX1.tab entries contain two fields encoded into a single 32-bit value:

| Bits | Name | Description |
|-|-|-|
| 31-24 | numFrames | The number of frames in the texture. 8-bits. |
| 23-0 | offset | The TEX0.bin/TEX1.bin offset of the entry. 24-bits. |

## TEX0.bin/TEX1.bin
Each entry in TEX0.bin and TEX1.bin defines either a non-animated texture or an animated-texture.

If the texture [has more than one frame](#texture-tab-entry) then the entry starts with an array of [frame headers](#frame-header), which describe the location and size of each frame's data. After the frame headers, the [compressed texture data](#compressed-frame-texture-data) for each frame follows. Note that **the frame header array must contain one extra header** so that the compressed size of the final frame can be calculated.

If the texture only has one frame, then the frame headers are not present and the entry instead starts with the [compressed texture data](#compressed-frame-texture-data) immediately. In this case, the size of the *compressed* data is calculated by subtracting the offset of the [next texture entry](#tex0tabtex1tab) from the offset of the current entry.

### Frame Header
Size: 0x8
| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | compressedOffset | s32 | The offset of the compressed texture data, relative to the [texture entry](#texture-tab-entry). |
| 0x4 | uncompressedSize | s32 | The total byte size of the texture data when uncompressed. |

### Compressed Frame Texture Data
Each frame's texture data is compressed with gzip. The compressed data section starts with a small custom header (not a gzip header), followed by the actual gzip'd bytes.

> [!WARNING]
> The `uncompressedSize` field is in little-endian here!

| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | uncompressedSize | s32le | The total byte size of the texture data when uncompressed. **Little-endian!** |
| 0x4 | | u8 |  |
| 0x5 | compressedData | ... | The gzip compressed texture data. Does not contain a gzip header or trailer. When decompressed, yields the [frame's texture data](#frame-texture-data). |

### Frame Texture Data
The texture data for a single frame consists of a `0x20` byte header followed by the raw image bytes.

> [!NOTE]
> Some parts of the texture header are reserved for use at runtime and are omitted from the following table. These bytes should be zero.

| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | width | u8 | The lower 8-bits of the width of the texture in pixels. See [Texture Dimensions](#texture-dimensions). |
| 0x1 | height | u8 | The lower 8-bits of the height of the texture in pixels. See [Texture Dimensions](#texture-dimensions). |
| 0x2 | format | u8 | The format of the texture, split into two nybbles. See [Texture Format](#texture-format). |
| 0x3 |  | u8 | |
| 0x4 |  | u8 | |
| 0x5 | refCount | u8 | **Must be set to 1**. Used at runtime. |
| 0x6 | flags | s16 | See [Texture Flags](#texture-flags). |
| - | - | - | - |
| 0xC | animDuration | u16 | Frame count * 256. Only set for the first frame. Subsequent frames should have a value of 1. If this is not an animated texture, this should also be set to 1. <br/> Note: This is recalculated at runtime and the value in ROM is ignored. |
| 0xE | animSpeed | u16 | Frames per 60th of a second * 256. |
| - | - | - | - |
| 0x18 | | s16 | |
| 0x1A | | u8 | |
| 0x1B | widthHeightHi | u8 | The upper 4-bits of the width and height. See [Texture Dimensions](#texture-dimensions). |
| 0x1C | cms | u8 | S-coord clamp, mirror, wrap. |
| 0x1D | masks | u8 | S-coord wrap mask. |
| 0x1E | cmt | u8 | T-coord clamp, mirror, wrap. |
| 0x1F | maskt | u8 | T-coord wrap mask. |
| 0x20 | imageData | ... | The raw [interleaved](#texture-interleaving) image bytes. Size and contents depend on the [texture format](#texture-format) and [flags](#texture-flags). |
| ... | colorPalette | ... | The color palette for [color indexed textures](#pixel-format). **Only present for CI4 textures.** Contains 16 RGBA16 encoded colors.  |

> [!WARNING]
> All TEX0/TEX1 pixel data is [pre-interleaved](#texture-interleaving).

#### Texture Dimensions
The dimensions (width/height) of textures are split across three `u8` fields. Width and height are 12-bit numbers where the lower 8-bits are specified by the `width` and `height` fields respectively. The upper 4-bits are specified by the `widthHeightHi` field, where the upper 4-bits are for width and the lower 4-bits are for height.

The full dimensions can be calculated as follows:
```
width  = tex.width  | ((tex.widthHeightHi & 0xF0) << 4)
height = tex.height | ((tex.widthHeightHi & 0x0F) << 8)
```

#### Texture Format
The format field of textures contains two format specifiers encoded into a single byte, with 4-bits for each field. The upper nybble is the [transparency format](#transparency-format) and the lower nybble is the [pixel format](#pixel-format).

##### Pixel Format
| # | Name | Description |
|-|-|-|
| 0 | RGBA32 | 32-bit RGBA, 1-byte per component. (RGBA8888) |
| 1 | RGBA16 | 16-bit RGBA. 5-bits for red, green, and blue. 1-bit for alpha. (RGBA5551) <br/>Note: If the [transparency format](#transparency-format) is opaque, the alpha bit in this format has no meaning and is generally set to 0. |
| 2 | I8 | 8-bit intensity. 1-byte (0-255) greyscale with no alpha channel. |
| 3 | I4 | 4-bit intensity. 4-bit (0-15) greyscale with no alpha channel. |
| 4 | IA16 | 16-bit intensity alpha. 1-byte per component. (IA88) |
| 5 | IA8 | 8-bit intensity alpha. 4-bits per component (IA44) |
| 6 | IA4 | 4-bit intensity alpha. 3-bit intensity, 1-bit alpha. (IA31) |
| 7 | CI4 | 4-bit color index with a 16-bit RGBA palette. Each "pixel" is a 4-bit (0-15) index into a color palette. The palette is found immediately after the index data (offset `(width * height) / 2`) and must contain 16 values. See the `RGBA16` format to understand the palette. |

##### Transparency Format
> [!NOTE]
> Needs info.

| # | Name | Description |
|-|-|-|
| 0 | Transparent 1 | |
| 1 | Opaque 1 | |
| 2 | Transparent 2 | |
| 3 | Opaque 2 | |

#### Texture Flags
| Bit | Mask | Name | Description |
|-|-|-|-|
| 0 | 0x1 | | |
| 1 | 0x2 | | |
| 2 | 0x4 | SemiTransparent | Texture supports transparency. **Set at runtime, do not set in ROM.** |
| 3 | 0x8 | | |
| 4 | 0x10 | | |
| 5 | 0x20 | | |
| 6 | 0x40 | | If set, the texture will *also* be loaded into tile 1 (TMEM offset depends on format). Incompatible with 0x4000 and 0x8000. |
| 7 | 0x80 | | |
| 8 | 0x100 | Mipmaps | See [Mipmaps](#mipmaps). |
| 9 | 0x200 | | |
| 10 | 0x400 | | |
| 11 | 0x800 | | |
| 12 | 0x1000 | | |
| 13 | 0x2000 | | |
| 14 | 0x4000 | | |
| 15 | 0x8000 | | If set, the texture will be loaded into tile 1, TMEM 0x100. |

#### Texture Mipmaps
If the [mipmap flag](#texture-flags) is set, the texture image data contains 4 contiguous mipmap levels (descending in size).

The supported mipmap levels and formats are:
- RGBA16 textures: 32x32, 16x16, 8x8, 4x4
- RGBA32 textures: 16x16, 8x8, 4x4, 4x4

The texture width must be equal to the width of the largest mipmap level. The texture height must be equal to the height of the largest mipmap level *plus* the number of additional rows needed to contain the pixels of the lower 3 mipmap levels. The additional height is the total number of pixels of each lower mipmap level divided by the largest level's width, rounded up. The lower 3 mipmap levels are not stored as squares, the pixel data is stored contiguously.

#### Texture Interleaving
All TEX0 and TEX1 textures are required to be pre-interleaved because the game loads these textures into TMEM via `gDPLoadBlock` with a `dxt` of 0. Interleaved textures have spans of bytes swapped on odd numbered rows. Even numbered rows are not modified.

Interleaving depends on the [format](#pixel-format):
- 4-bit, 8-bit, 16-bit: For each 8 bytes in the row, the first 4 bytes and swapped with the last 4 bytes and vice versa.
- 32-bit: For each 16 bytes in the row, the first 8 bytes and swapped with the last 8 bytes and vice versa.

The same process is used for both interleaving and deinterleaving textures.

> [!TIP]
> For mipmapped textures, each mipmap level should be interleaved separately. Don't interleave the combined image data of all 4 levels.
>
> For color indexed textures, only the index pixels are interleaved. Don't interleave the palette.

Pseudocode:
```
width_size = width * (bpp / 8)
for y in 0..height:
    row_start = y * width_size
    row_end = row_start + width_size
    if y % 2 == 0:
        out[row_start:row_end] = in[row_start:row_end]
    else:
        x = row_start
        while x < row_end:
            start = x
            mid = x + (stride / 2)
            end = x + stride
            out[start:mid] = in[mid:end]
            out[mid:end] = in[start:mid]
            x += stride
```
Where:
- `width` and `height` are the width/height of the texture in pixels respectively.
- `bpp` is the number of bits per pixel.
- `stride` is:
    - `8` for 4-bit, 8-bit, and 16-bit textures.
    - `16` for 32-bit textures.

## TEXTABLE.bin
TEXTABLE.bin maps texture IDs to an index for either TEX0.tab or TEX1.tab.

| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | entry\[0\] | u16 | The first entry. |
| - | - | - | - |
| ... | eof | u16 | EOF (0xFFFF) |

Each entry encodes both the \*.tab index and a flag indicating whether the index is for TEX0 or TEX1. If the MSB (bit 15) is set, the index is for TEX1, otherwise TEX0. The lower 15-bits are the index. 
