Welcome to the dinosaur-planet wiki!

## File system
The game contains a "file system" for assets at ROM offset `0xA4970`. The file system starts with [`FS.tab`](#fstab), which is a table of offsets for each top-level file.

### FS.tab
| Offset | Size | Type | Description |
|-|-|-|-|
| 0x0 | 0x4 | u32 | File count |
| 0x4 | ... | u32\[count\] | Offset of each file, relative to the end of FS.tab |
| ... | 0x4 | u32 | End offset of last file |

### Files
| # (dec) | # (hex) | Name |
|-|-|-|
| 0 | 00 | [AUDIO.tab](Audio#audiotab) |
| 1 | 01 | [AUDIO.bin](Audio#audiobin) |
| 2 | 02 | [SFX.tab](Audio#sfxtab) |
| 3 | 03 | [SFX.bin](Audio#sfxbin) |
| 4 | 04 | [AMBIENT.tab](Audio#ambienttab) |
| 5 | 05 | [AMBIENT.bin](Audio#ambientbin) |
| 6 | 06 | [MUSIC.tab](Audio#musictab) |
| 7 | 07 | [MUSIC.bin](Audio#musicbin) |
| 8 | 08 | [MPEG.tab](Audio#mpegtab) |
| 9 | 09 | [MPEG.bin](Audio#mpegbin) |
| 10 | 0A | [MUSICACTIONS.bin](Music%20Actions#musicactionsbin) |
| 11 | 0B | CAMACTIONS.bin |
| 12 | 0C | LACTIONS.bin |
| 13 | 0D | [ANIMCURVES.bin](Sequences#animcurvesbin) |
| 14 | 0E | [ANIMCURVES.tab](Sequences#animcurvestab) |
| 15 | 0F | [OBJSEQ2CURVE.tab](Sequences#objseq2curvetab) |
| 16 | 10 | [FONTS.bin](Fonts#fontsbin) |
| 17 | 11 | CACHEFON.bin* |
| 18 | 12 | CACHEFON2.bin* |
| 19 | 13 | [GAMETEXT.bin](Game%20Text#gametextbin) |
| 20 | 14 | [GAMETEXT.tab](Game%20Text#gametexttab) |
| 21 | 15 | GLOBALMAP.bin |
| 22 | 16 | TABLES.bin |
| 23 | 17 | TABLES.tab |
| 24 | 18 | [SCREENS.bin](Screens#screensbin) |
| 25 | 19 | [SCREENS.tab](Screens#screenstab) |
| 26 | 1A | FILE_1A.bin |
| 27 | 1B | FILE_1B.tab |
| 28 | 1C | VOXMAP.tab |
| 29 | 1D | VOXMAP.bin |
| 30 | 1E | [WARPTAB.bin](Warps#warptabbin) |
| 31 | 1F | MAPS.bin |
| 32 | 20 | MAPS.tab |
| 33 | 21 | MAPINFO.bin |
| 34 | 22 | MAPSETUP.ind |
| 35 | 23 | MAPSETUP.tab |
| 36 | 24 | [TEX1.bin](Textures#tex0bintex1bin) |
| 37 | 25 | [TEX1.tab](Textures#tex0tabtex1tab) |
| 38 | 26 | [TEXTABLE.bin](Textures#textablebin) |
| 39 | 27 | [TEX0.bin](Textures#tex0bintex1bin) |
| 40 | 28 | [TEX0.tab](Textures#tex0tabtex1tab) |
| 41 | 29 | BLOCKS.bin |
| 42 | 2A | BLOCKS.tab |
| 43 | 2B | TRKBLK.tab |
| 44 | 2C | HITS.bin |
| 45 | 2D | HITS.tab |
| 46 | 2E | MODELS.tab |
| 47 | 2F | MODELS.bin |
| 48 | 30 | MODELIND.bin |
| 49 | 31 | MODANIM.tab |
| 50 | 32 | MODANIM.bin |
| 51 | 33 | ANIM.tab |
| 52 | 34 | ANIM.bin |
| 53 | 35 | AMAP.tab |
| 54 | 36 | AMAP.bin |
| 55 | 37 | [BITTABLE.bin](Bit%20Table#bittablebin) |
| 56 | 38 | WEAPONDATA.bin |
| 57 | 39 | VOXOBJ.tab |
| 58 | 3A | VOXOBJ.bin |
| 59 | 3B | MODLINES.bin |
| 60 | 3C | MODLINES.tab |
| 61 | 3D | SAVEGAMES.bin |
| 62 | 3E | SAVEGAMES.tab |
| 63 | 3F | [OBJSEQ.bin](Sequences#objseqbin) |
| 64 | 40 | [OBJSEQ.tab](Sequences#objseqtab) |
| 65 | 41 | OBJECTS.tab |
| 66 | 42 | OBJECTS.bin |
| 67 | 43 | OBJINDEX.bin |
| 68 | 44 | OBJEVENTS.bin |
| 69 | 45 | OBJHITS.bin |
| 70 | 46 | [DLLS.bin](DLLs#dllsbin) |
| 71 | 47 | [DLLS.tab](DLLs#dllstab) |
| 72 | 48 | [DLLSIMPORTTAB.bin](DLLs#dllsimporttabbin) |
| 73 | 49 | ENVFXACTIONS.bin |

\* The `CACHEFON` files are likely called `CACHEFONTSTAB.bin` and `CACHEFONTSTEX.bin` but it's not clear which is which since both are empty and unused in the December 2000 prototype. These names are inferred from the SFA kiosk disk.
