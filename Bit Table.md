## BITTABLE.bin
BITTABLE.bin is a contiguous list of [bit table entries](#bit-table-entry). The total number of entries can be calculated by `bitTableBinSize / 0x4`.

Bit table entries (aka. "game bits") are used to store progression and global game state and [can be persisted to the savegame](#save-type).

### Bit Table Entry
Size: 0x4
| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | start | u16 | Start bit. The bitstring that this indexes depends on the [save type field](#field-0x2-bitfield). |
| 0x2 | bitfield | u8 | A [bitfield](#field-0x2-bitfield) containing the length, task toggle, and save type. |
| 0x3 | task | u8 | If [hasTask](#field-0x2-bitfield) is true, the task number to mark as completed when this entry is modified. |

#### Field 0x2 Bitfield
| Bits | Name | Description |
|-|-|-|
| 0-4 | length | Length of entry in bits (minus 1). |
| 5 | hasTask | Whether a task should be marked as completed when this entry is set for the first time. The [task](#bit-table-entry) field specifies the task number. |
| 6-7 | saveType | The [save type](#save-type) of the entry. |

#### Save Type
The save type determines the conditions for when a game bit is persisted to the savegame. Each save type has its own bitstring that the entry indexes into.

| # | Name | Description |
|-|-|-|
| 0 | volatile | Never saved to savegame. |
| 1 | checkpoint | Saved with checkpoints. |
| 2 | always | Always saved. |
| 3 | map | Saved with map saves. |
