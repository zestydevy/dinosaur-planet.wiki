Screens are fullscreen textures.

- [SCREENS.tab](#screenstab)
- [SCREENS.bin](#screensbin)

## SCREENS.tab
SCREENS.tab maps the start and end offsets of each [screens entry](#screen) in [SCREENS.bin](#screensbin).

| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | offset\[0\] | u32 | The offset of the first screen. |
| ... | ... | ... | ... |
| ... | lastEndOffset | u32 | The end offset of the last screen. |
| ... | eof | u32 | EOF (0xFFFFFFFF) |

## SCREENS.bin
SCREENS.bin contains a list of [screens](#screen). The offset of each screen is determined by [SCREENS.tab](#screenstab)

### Screen
| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | width | u16 | The width of the screen in pixels. |
| 0x2 | height | u16 | The height of the screen in pixels. |
| - | - | - | - |
| 0x10 | imageData | ... | The raw [interleaved](Textures#texture-interleaving) [RGBA16](Textures#pixel-format) image data. Note that screens are always fully opaque, therefore the alpha bit has no meaning and is set to 0. |
