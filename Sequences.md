- [ANIMCURVES.tab](#animcurvestab)
- [ANIMCURVES.bin](#animcurvesbin)
- [OBJSEQ2CURVE.tab](#objseq2curvetab)
- [OBJSEQ.tab](#objseqtab)
- [OBJSEQ.bin](#objseqbin)

## ANIMCURVES.tab
ANIMCURVES.tab is contiguous list of [anim curve headers](#anim-curve-header) each describing an anim curve in [ANIMCURVES.bin](#animcurvesbin).

| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | curve\[0\] | [AnimCurveHeader](#anim-curve-header) | Header for the first curve. |
| ... | ... | ... | etc... |
| ... | eof | u64 | EOF (0xFFFFFFFF_FFFFFFFF) |

### Anim Curve Header
Size: 0x8
| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | size | u16 | Total size in bytes of the curve. |
| 0x2 | eventCount | u16 | Total number of events in the curve. |
| 0x4 | offset | u32 | Absolute offset of the curve in ANIMCURVES.bin. |

## ANIMCURVES.bin
ANIMCURVES.bin is a list of anim curves, each identified by an [anim curve header](#anim-curve-header) in [ANIMCURVES.tab](#animcurvestab).

### Anim Curve
The number of keyframes can be calculated by `(curveSize - (eventCount * 4)) / 8`, where `curveSize` is the [size field of the header](#anim-curve-header) and `eventCount` is the number of events specified by the [header](#anim-curve-header).

| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | events | [Event](#event)\[[eventCount](#anim-curve-header)\] | A list of the curve's events. |
| ... | keyframes | [Keyframe](#keyframe)\[keyframeCount\] | A list of the curve's keyframes. |

### Event
> [!WARNING]
> Some events take up two event slots with the second "event" being interpreted differently than the table below.

Size: 0x4
| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | type | u8 | The [event type](#event-types). |
| 0x1 | duration | u8 | The duration (in 60ths of a second) of this event (i.e. how long until the next event). |
| 0x2 | params | s16 | |

#### Event Types
> [!NOTE]
> This table is incomplete.

| Type | Name | Description |
|-|-|-|
| 0 | timing | Sets the base time which keyframe's relative time values are referenced against. |
| - | - | - |

TODO: Document remaining event types

### Keyframe
Size: 0x8
| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | value | f32 | The property's value. |
| 0x4 | interpolation | u8 | Encodes the interpolation type and weight. The lower 2 bits specify the [interpolation type](#keyframe-interpolation-types). The upper 6 bits specify the signed tangent weight. |
| 0x5 | channel | u8 | The [property channel](#keyframe-property-channels) to animate.  |
| 0x6 | time | s16 | The keyframe's time offset (in 60ths of a second), relative to the last "timing" [event](#event-types). |

#### Keyframe Interpolation Types
| Type | Name | Description |
|-|-|-|
| 0 | bezier | Smoothly eased velocity over interpolation interval. |
| 1 | linear | Constant velocity over interpolation interval. |
| 2 | stepped | Immediately holds on the interval's end keyframe value. |

#### Keyframe Property Channels
| Channel | Name | Description |
|-|-|-|
| 0 | headRotateZ | Additive head/neck rotation around the forward horizontal pole (tilting side-to-side). |
| 1 | headRotateX | Additive head/neck rotation around the lateral horizontal pole (chin up/down). |
| 2 | headRotateY | Additive head/neck rotation around the vertical pole (looking left/right). |
| 3 | opacity | Fades model in/out. |
| 4 | dayTime | Time of day. |
| 5 | scale | Root scale. |
| 6 | rotateZ | Root rotation. |
| 7 | rotateY | Root rotation. |
| 8 | rotateX | Root rotation. |
| 9 | animSpeed | Controls the playback rate of the actor's library animations. |
| 10 | animBlendSpeed | Controls the inter-animation blending rate of the actor's library animations. |
| 11 | translateZ | Root translation. |
| 12 | translateY | Root translation. |
| 13 | translateZ | Root translation. |
| 14 | fieldOfView | Controls the perspective's angular extent. |
| 15 | eyeX | Controls the actor's line-of-sight (U component of polygon UVs). |
| 16 | eyeY | Controls the actor's line-of-sight (V component of polygon UVs). |
| 17 | jaw | Additive jaw rotation used for lipsyncing and other acting. |
| 18 | soundVolume | Controls sounds invoked by the actor (only if the sound was invoked using variable volume). |

## OBJSEQ2CURVE.tab
OBJSEQ2CURVE.tab specifies the [curves](#animcurvestab) used by each [object sequence](#objseqtab). For each object sequence (i.e. each [OBJSEQ.tab](#objseqtab) entry), OBJSEQ2CURVE.tab contains an [ANIMCURVES.tab](#animcurvestab) index, which is the curve of the first actor in the object sequence. The following curve entries are the curves for remaining actors in the object sequence, in order (if there's more than one actor).

OBJSEQ.tab and OBJSEQ2CURVE.tab should contain the same number of entries.

| Offset | Type | Description |
|-|-|-|
| 0x0 | u16 | The start [ANIMCURVES.tab](#animcurvestab) index of the first [OBJSEQ.tab](#objseqtab) entry. |
| ... | u16 | etc... |
| ... | u16 | End curve index of the last sequence. |
| ... | u16 | EOF (0xFFFF) |

## OBJSEQ.tab
OBJSEQ.tab maps the start and end [actor](#actor) indices in [OBJSEQ.bin](#objseqbin) for each object sequence.

| Offset | Type | Description |
|-|-|-|
| 0x0 | u16 | Start index of the first object sequence. |
| 0x2 | u16 | Start index of the second object sequence (end index of the first). |
| ... | u16 | etc... |
| ... | u16 | End index of the last object sequence. |
| ... | u16 | EOF (0xFFFF) |

## OBJSEQ.bin
OBJSEQ.bin is a contiguous list of [actors](#actor). The start offset (in the file) of the sequence and the number of actors is determined by [OBJSEQ.tab](#objseqtab). The offset is calculated by `objseqTab[i] * 8`. The number of actors can be calculated by `objseqTab[i + 1] - objseqTab[i]`.

To find the anim curve associated with each actor, see [OBJSEQ2CURVE.tab](#objseq2curvetab).

### Actor
Size: 0x8
| Offset | Name | Type | Description |
|-|-|-|-|
| 0x0 | uid | u32 | If not zero, the UID of an existing object in the scene to use as the actor. |
| 0x4 | settings | u8 |  |
| 0x5 | | u8 |  |
| 0x6 | objectID | s16 | The object ID of the actor. Negative values have special meaning: -1 = self (the object that the sequence belongs to), -2 = camera. |
