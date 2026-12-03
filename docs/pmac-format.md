# The .pmac format

`.pmac` is Paint.MAC's native layered document format. It keeps everything the editor knows about an image: layers,
blend modes, groups, editable text layers, layer masks, adjustment layers and the colour profile.

A `.pmac` file is a plain **zip archive** holding a JSON manifest and one PNG per layer. Any zip tool can open it,
and any PNG reader can read its layers.

- Uniform Type Identifier: `com.region03.paintdotmac.pmac` (exported by the app, conforms to `public.data`)
- Extension: `.pmac`
- Current version: **2** (Paint.MAC 0.7 and later; version 1 before that)

## Archive layout

```
manifest.json      always the first entry
layers/0.png       bottom layer
layers/1.png
…
layers/N.png       top layer
masks/N.png        only for layer N if it has a mask
profile.icc        only if the image has an embedded colour profile
```

Readers look entries up by the paths the manifest names, so the `layers/N.png` and `masks/N.png` names are a
convention, not a requirement. Paint.MAC always writes them this way.

### Zip details

- Paint.MAC writes every entry with the **STORE** method (no compression), because the PNGs are already compressed.
  Every entry gets the same fixed timestamp, so saving identical content produces identical bytes.
- Paint.MAC reads **STORE** and **DEFLATE** entries, so a `.pmac` unzipped and re-zipped with an ordinary tool still
  opens. Other compression methods are rejected.
- There is no Zip64 support: the archive, and every entry in it, must stay under 4 GiB.

## Pixel data

### Layer PNGs (`layers/N.png`)

- RGBA, 8 bits per channel, **straight (not premultiplied) alpha**, sRGB-encoded. If `profile.icc` is present, the
  values are in that profile's space instead.
- Each PNG covers the **whole canvas**. On load, a PNG of a different size is cropped or padded with transparency,
  anchored at the top-left corner, to the manifest's `width` × `height`.
- Adjustment layers have no pixels. Their `file` points to a 1 × 1 transparent PNG, which readers should ignore.
- On a text layer, the PNG holds the rendered text. That way a reader that doesn't understand `text` still shows
  the right pixels.

### Mask PNGs (`masks/N.png`)

A mask is drawn over white: **white shows the layer and black hides it.** Only the red channel and alpha are
read. Each pixel's coverage is

```
coverage = 255 − (255 − R) × A / 255        (rounded)
```

so a transparent mask pixel counts as white and reveals the layer. Coverage multiplies the layer's alpha when the
mask is enabled. Mask PNGs are sized and anchored like layer PNGs.

### Colour profile (`profile.icc`)

This is an ICC profile embedded as raw bytes. When there is none, the image is sRGB. The manifest's `icc` key names
the entry. Paint.MAC always calls it `profile.icc`.

## manifest.json

A UTF-8 JSON object.

```json
{
  "format": "pmac",
  "version": 2,
  "width": 1920,
  "height": 1080,
  "icc": "profile.icc",
  "layers": [
    {
      "name": "Background",
      "visible": true,
      "opacity": 1,
      "blendMode": "normal",
      "file": "layers/0.png"
    },
    {
      "name": "Title",
      "visible": true,
      "opacity": 1,
      "blendMode": "normal",
      "file": "layers/1.png",
      "groups": [{ "id": 1, "name": "Header", "isVisible": true, "opacity": 1 }],
      "text": {
        "text": "Hello",
        "fontFamily": "Helvetica",
        "fontSize": 48,
        "bold": false,
        "italic": false,
        "underline": false,
        "alignment": "left",
        "color": { "r": 0, "g": 0, "b": 0, "a": 255 },
        "antialias": true,
        "x": 100,
        "y": 80
      },
      "mask": "masks/1.png",
      "maskEnabled": true
    },
    {
      "name": "Brightness / Contrast",
      "visible": true,
      "opacity": 1,
      "blendMode": "normal",
      "file": "layers/2.png",
      "groups": [{ "id": 1, "name": "Header", "isVisible": true, "opacity": 1 }],
      "adjustment": {
        "effectID": "…",
        "values": { "values": { "brightness": { "number": { "_0": 10 } } } }
      }
    }
  ]
}
```

### Top-level keys

| Key | Type | Required | Meaning |
|---|---|---|---|
| `format` | string | written | Always `"pmac"`. |
| `version` | integer | written | `2` for current files, `1` for older ones. |
| `width`, `height` | integer | yes | Canvas size in pixels. |
| `layers` | array | yes | The layers, **bottom to top**. |
| `icc` | string | no | Archive path of the embedded ICC profile. |

Paint.MAC writes `format` and `version` but does not check them when reading: it decodes whatever keys it
recognises. Other readers may check them.

### Layer keys

| Key | Type | Required | Since | Meaning |
|---|---|---|---|---|
| `name` | string | yes | 1 | Layer name. |
| `visible` | bool | yes | 1 | Layer visibility. |
| `opacity` | number | yes | 1 | 0 … 1. |
| `blendMode` | string | yes | 1 | One of the blend modes below. An unknown value opens as `normal`. |
| `file` | string | yes | 1 | Archive path of the layer PNG. |
| `groups` | array | no | 1 | The groups enclosing this layer, outermost first. Left out at the top level. |
| `text` | object | no | 2 | Makes this a text layer that stays editable. |
| `mask` | string | no | 2 | Archive path of the layer's mask PNG. |
| `maskEnabled` | bool | no | 2 | Whether the mask applies. Written only with `mask`, and defaults to `true`. |
| `adjustment` | object | no | 2 | Makes this an adjustment layer. |

### Blend modes

`normal`, `multiply`, `additive`, `colorBurn`, `colorDodge`, `reflect`, `glow`, `overlay`, `difference`, `negation`,
`lighten`, `darken`, `screen`, `xor`. They match Paint.NET's blend modes.

### Groups

The manifest has no nested tree. Instead, each layer lists the path of groups that enclose it:

```json
{ "id": 1, "name": "Header", "isVisible": true, "opacity": 1 }
```

`id` is a number that is unique within the file. To rebuild the tree, readers walk the layers bottom to top. Each
layer stays in the groups whose ids match the open path, starting from the outermost one. Where the ids stop
matching, the groups that don't match are closed and the layer's remaining groups are opened as new groups.
Consecutive layers with the same leading ids therefore share those groups.

Consequences:

- A group that holds no layers cannot be stored.
- A group's `name`, `isVisible` and `opacity` are repeated on every layer inside it. Paint.MAC uses the values from
  the first layer that opens the group.
- Groups composite pass-through: they have no blend mode of their own. A group's opacity multiplies the opacity of
  each layer inside it.

### Text layers (`text`)

| Key | Type | Meaning |
|---|---|---|
| `text` | string | The text. It may contain newlines. |
| `fontFamily` | string | Font family name. |
| `fontSize` | number | Size in points, at image scale. |
| `bold`, `italic`, `underline` | bool | Style. |
| `alignment` | string | `left`, `center` or `right`. |
| `color` | object | `{ "r", "g", "b", "a" }`, each 0 … 255. |
| `antialias` | bool | Antialiased rendering. |
| `x`, `y` | number | Top-left corner of the text box, in image pixels. |

The layer PNG is the authoritative rendering. Paint.MAC shows it as stored and re-renders from `text` only when the
text is edited, so a file opened on a Mac without the font still looks right until someone edits the text.

### Adjustment layers (`adjustment`)

| Key | Type | Meaning |
|---|---|---|
| `effectID` | string | ID of a per-pixel adjustment in Paint.MAC's effect registry. |
| `values` | object | `{ "values": { "<property id>": <value>, … } }`, the adjustment's settings. |

An adjustment layer applies its adjustment to everything composited below it, at the layer's opacity. Its `blendMode` and PNG are ignored.

Each value uses Swift's synthesized encoding for an enum case with one unlabeled associated value. The value is
always wrapped in an object with the key `_0`:

| Kind | Encoding |
|---|---|
| number | `{ "number": { "_0": 0.5 } }` |
| flag | `{ "flag": { "_0": true } }` |
| choice | `{ "choice": { "_0": 2 } }` |
| color | `{ "color": { "_0": { "r": 255, "g": 0, "b": 0, "a": 255 } } }` |
| point | `{ "point": { "_0": [x, y] } }` — offset from the centre, −1 … 1 |
| curve | `{ "curve": { "_0": [[x, y], …] } }` — control points, 0 … 1 |
| seed | `{ "seed": { "_0": 12345 } }` |

Write every property the adjustment defines. A missing value is not replaced by its default: it reads as zero,
`false`, the first choice or black.

## Versions and compatibility

| Version | Added |
|---|---|
| 1 | Layers, blend modes, opacity, visibility, groups and ICC profile. |
| 2 | Text layers (`text`), layer masks (`mask`, `maskEnabled`) and adjustment layers (`adjustment`). |

- Paint.MAC opens version 1 files unchanged.
- Every version 2 key is optional and every layer still has a PNG, so a reader that only knows version 1 still
  opens version 2 files. It just shows text layers as plain pixels, ignores masks, and shows each adjustment layer as
  an empty layer.
- Future versions should keep that rule: add optional keys, and always write a PNG that shows the layer's pixels.

## Limitations

- No flattened preview or thumbnail is stored, so Finder and Quick Look can't preview a `.pmac` without a custom
  generator. OpenRaster files saved by Paint.MAC include `mergedimage.png` and a thumbnail.
- Every layer is stored at full canvas size, even when most of it is transparent. PNG compresses empty areas well,
  but very large canvases still use memory in proportion to their pixel count when loading.
- No Zip64 support, so files are limited to 4 GiB.

## Compared with OpenRaster

Paint.MAC also reads and writes OpenRaster (`.ora`), which loses more than `.pmac`:

- Masks are baked into the layer pixels.
- Adjustment layers are dropped. The merged image still shows their effect.
- Groups are folded into each layer's visibility and opacity.
- Text layers become plain pixels.
- Paint.NET blend modes that OpenRaster doesn't have are written as `pdn:reflect`, `pdn:glow` and `pdn:negation`,
  which other apps won't recognise.

Use `.pmac` to keep a document editable in Paint.MAC, and `.ora` to exchange layers with other editors.
