# AEP Format

## Asset

AEP files immediately begin with a null-terminated array of assets. Assets are individual textures and compositions which can be used by other assets, dynamically loaded at runtime, and displayed on screen.

If you are familiar with After Effects, these are the assets that would appear in the project panel.

| Offset (x86) | Offset (x64) | Type | Description |
| --- | --- | --- | --- |
| `0x4` | `0x0` | `String` | Name |
| `0x0` | `0x8` | `U16` | Size, in bytes (always `20` in x86 and `32` in x64) |
| `0x2` | `0xa` | `U16` | Type |
| `0x8` | `0xc` | `U16` | Width, in pixels |
| `0xa` | `0xe` | `U16` | Height, in pixels |
| `0x10` | `0x10` | `Pointer` | Composition layers array pointer |
| `0xc` | `0x18` | `Count` | Number of composition layers |

For texture assets, the name is also the name of the texture that the asset uses, within the game's texture store.

### Type

| Value | Description |
| --- | --- |
| `0x0` | Texture asset |
| `0x1` | Composition asset |

## Layer

Layers define visual content within the scene graph, being contained within an asset. Each layer's contents can be a texture asset, a solid colour, or a composition asset.

If you are familiar with After Effects, these are the layers that would appear in the timeline panel.

| Offset (x86) | Offset (x64) | Type | Description |
| --- | --- | --- | --- |
| `0x0` | `0x0` | `U16` | Size, in bytes (always `56` in x86 and `112` in x64) |
| `0x2` | `0x2` | `U16` | Contents type |
| None | `0x4` | `U32` | Padding (`0x0`) |
| `0x4` | `0x8` | `String` | Source name |
| `0x8` | `0x10` | `Pointer` | Timeline properties keyframe |
| `0xc` | `0x18` | `Pointer` | Position keyframes |
| `0x10` | `0x20` | `Pointer` | Anchor point keyframes |
| `0x14` | `0x28` | `Pointer` | Colour keyframes |
| `0x18` | `0x30` | `Pointer` | Scale keyframes |
| `0x1c` | `0x38` | `Pointer` | Alpha keyframes |
| `0x20` | `0x40` | `Pointer` | Unknown keyframes, unused |
| `0x24` | `0x48` | `Pointer` | Rotation X keyframes |
| `0x28` | `0x50` | `Pointer` | Rotation Y keyframes |
| `0x2c` | `0x58` | `Pointer` | Rotation Z keyframes |
| `0x30` | `0x60` | `Pointer` | Size keyframes |
| `0x34` | `0x68` | `Pointer` | Marker keyframes |

If the source name contains a `-` then the part before it is the name of the layer, with the part after it being the normal source name

"Keyframes" refers to an array of keyframes terminated by a keyframe with frame number `0xffff`.

### Contents type

The left octal likely refers to the type, with the right referring to something else, but this is currently unclear so they are treated as a single value.

| Values | Description |
| --- | --- |
| `0x42`, `0x44` | Composition asset |
| `0x62`, `0x64`, `0x65` | Solid colour |
| `0x72`, `0x74` | Texture asset |

### Keyframe data

All offsets are relative to the beginning of the keyframe's data.

#### Timeline properties

Size is always 12 bytes, always present on a layer.

| Offset (x86) | Offset (x64) | Type | Description |
| --- | --- | --- | --- |
| `0x0` | `0x0` | `U16` | Start frame number |
| `0x2` | `0x2` | `U16` | End frame number |
| `0x4` | `0x4` | `U32` | Framerate related? |

#### Position

Size is always 16 bytes, defaults to `0,0,0`. Each coordinate is in pixels from the top-left corner of the local coordinates system.

| Offset (x86) | Offset (x64) | Type | Description |
| --- | --- | --- | --- |
| `0x0` | `0x0` | `F32` | X |
| `0x4` | `0x4` | `F32` | Y |
| `0x8` | `0x8` | `F32` | Z |

#### Anchor point

Size is always 16 bytes, defaults to the centre of the layer. Each coordinate is in pixels from the top-left corner of the layer.

| Offset (x86) | Offset (x64) | Type | Description |
| --- | --- | --- | --- |
| `0x0` | `0x0` | `F32` | X |
| `0x4` | `0x4` | `F32` | Y |
| `0x8` | `0x8` | `F32` | Z |

#### Colour

Size is always 8 or 20 bytes, defaults to `#ffffffff`.

 - If 8 bytes:

| Offset (x86) | Offset (x64) | Type | Description |
| --- | --- | --- | --- |
| `0x0` | `0x0` | `U8` | Red |
| `0x1` | `0x1` | `U8` | Green |
| `0x2` | `0x2` | `U8` | Blue |
| `0x3` | `0x3` | `U8` | Alpha |

 - If 20 bytes:

| Offset (x86) | Offset (x64) | Type | Description |
| --- | --- | --- | --- |
| `0x0` | `0x0` | `F32` | Red |
| `0x4` | `0x4` | `F32` | Green |
| `0x8` | `0x8` | `F32` | Blue |
| `0xc` | `0xc` | `F32` | Alpha |

#### Scale

Size is always 12 bytes. Each coordinate is in normalized percentage from `0` to `100` around the anchor point.

| Offset (x86) | Offset (x64) | Type | Description |
| --- | --- | --- | --- |
| `0x0` | `0x0` | `F32` | X |
| `0x4` | `0x4` | `F32` | Y |

#### Alpha

Size is always 8 bytes.

| Offset (x86) | Offset (x64) | Type | Description |
| --- | --- | --- | --- |
| `0x0` | `0x0` | `F32` | Value, in normalized percentage from `0` to `100` |

#### Rotation

Size is always 8 bytes.

| Offset (x86) | Offset (x64) | Type | Description |
| --- | --- | --- | --- |
| `0x0` | `0x0` | `F32` | Degrees, around the anchor point |

#### Size

Size is always 8 bytes. Each dimension is in pixels.

| Offset (x86) | Offset (x64) | Type | Description |
| --- | --- | --- | --- |
| `0x0` | `0x0` | `U16` | Width |
| `0x2` | `0x2` | `U16` | Height |

#### Marker

Size is always 12 (x86) or 16 (x64) bytes.

| Offset (x86) | Offset (x64) | Type | Description |
| --- | --- | --- | --- |
| `0x0` | `0x0` | `U32` | Unknown (commonly `0x00000000` and `0xffffffff`) |
| `0x4` | `0x4` | `String` | Name |

## Keyframe

Keyframes contain arbitrary timed data within the timeline. A keyframe is unaware of the format of its data, only the size of it and the frame number at which it occurs.

| Offset (x86) | Offset (x64) | Type | Description |
| --- | --- | --- | --- |
| `0x0` | `0x0` | `U16` | Size, in bytes |
| `0x2` | `0x2` | `U16` | Frame number |
| `0x4` | `0x4` | Undefined | Data |