Warps are used by the game to teleport the player to different areas of the game map, triggered by various events. Each warp has a [location](#warp-location-structure) defined by [WARPTAB.bin](#warptabbin). These locations specify the absolute position the player should be teleported to as well as the map layer that should be switched to.

## WARPTAB.bin
WARPTAB.bin is a contiguous list of [warp locations](#warp-location-structure). The number of warp locations can be calculated by `warpTabBinSize / 0x10`.

### Warp Location Structure
Size: 0x10

| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | x | f32 | X coordinate (position). |
| 0x4 | y | f32 | Y coordinate (position). |
| 0x8 | z | f32 | Z coordinate (position). |
| 0xC | layer | s32 | Map layer. |
