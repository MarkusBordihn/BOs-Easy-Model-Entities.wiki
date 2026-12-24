# Supported Blockbench Features

EME reads `.bbmodel` files in the **Easy Model Entity** and **Modded Entity** formats. This page
lists which Blockbench settings the model renderer supports, starting with version 2.5.0.

## ✅ Supported

| Blockbench setting                  | Behavior in EME                                                  |
|-------------------------------------|------------------------------------------------------------------|
| Groups (bones) and cubes            | Group names become model part names.                             |
| Model without a `root` group        | Gets a virtual root and stands on the ground like in Blockbench. |
| Pivot points and rotations          | Applied to groups and cubes.                                     |
| Box UV and per-face UV              | Both supported, including mirrored box UV.                       |
| Face UV rotation                    | Steps of 90 degrees. Other angles are ignored with a warning.    |
| Faces without a texture             | Not rendered.                                                    |
| Inflate                             | Grows or shrinks the cube; the UV layout stays unchanged.        |
| Negative inflate and inverted cubes | Rendered inside out, as used for outlines.                       |
| Export checkbox (`export: false`)   | The cube or group, including all children, is not rendered.      |
| Visibility (eye icon)               | Ignored. Hidden elements still render; use the export checkbox.  |
| Texture render sides                | `auto`, `front` and `double` per texture.                        |
| Animations                          | Standard clip names, see [Blockbench Plugin](Blockbench-Plugin). |
| Rotation, position and scale keys   | All three channels; scale grows or shrinks around the pivot.     |
| Linear, step and smooth keyframes   | Played like in Blockbench, including split pre and post values.  |

`render_sides: auto` follows the body type of the model. `front` hides the back faces, `double`
renders both sides. Use `double` for flat planes such as leaves, wings or hair strands.

## 🚫 Not Supported

These parts of a model are skipped with a warning in the log and in `validate_profiles`. The rest of
the model still loads.

| Blockbench setting                 | Behavior in EME                                                |
|------------------------------------|----------------------------------------------------------------|
| Meshes                             | Not rendered. Build the shape from cubes instead.              |
| Locators and null objects          | Ignored. Use a group as anchor, for example for held items.    |
| Molang expressions in keyframes    | Only that keyframe is skipped. Use plain numbers.              |
| Bezier keyframes                   | Played as linear. Use smooth keyframes for curves.             |
| Effect and sound keyframes         | Ignored.                                                       |

The bundled `block_entity/scarecrow` example uses most of these settings, see [Demo Commands](Demo).

## ⚠️ Limitations

- **One texture per cube.** A cube whose faces use different textures is rendered with one of
  them, and the Easy Model Entity format reports a warning. Split the cube into one cube per
  texture.
- **Modded Entity uses only the first texture.** Use the Easy Model Entity format for models with
  more than one texture.
- **Emissive textures are always double-sided.** Minecraft has no back face culled variant of the
  emissive render type, so `render_sides: front` has no effect on an emissive texture slot.
- **Per-texture UV size is ignored.** Blockbench ignores `uv_width` and `uv_height` for the
  Modded Entity and Easy Model Entity formats as well, so the model resolution is used instead.
- **Texture blend modes are not read from the model.** `cutout`, `translucent` and `emissive` are
  set with `texture_blends` in the render profile, the `texture blend` command or through the API.

## 📏 Limits

EME refuses to load a model above the hard limit, and the plugin blocks the export. Above the soft
limit the model still loads, but you get a warning.

| What                    | Hard limit   | Soft limit   |
|-------------------------|--------------|--------------|
| `.bbmodel` file size    | 2 MiB        | 1 MiB        |
| Texture size            | 2048 × 2048  | 128 × 128    |
| Bones (groups)          | 128          | 96           |
| Cubes                   | 512          | 384          |
| Nesting depth of groups | 32           | 24           |
| Animation clips         | 64           | 32           |

## 📦 Resource Pack Or Data Pack?

The model, its textures and the render profile live in the **resource pack**. The data pack only
holds the server profile with size, movement and behavior.

If a model shows up as the placeholder, or not at all, check first:

- The resource pack is installed **and enabled** in *Options > Resource Packs*. Installing it into
  the folder alone is not enough.
- The data pack and the resource pack come from the same export, see the `version` field on the
  [Blockbench Plugin](Blockbench-Plugin) page.
- This applies as well when another mod, such as Easy NPC, uses the model: that mod only references
  the model, the resource pack still has to be active on every client.

## 🐞 Reporting A Rendering Bug

Please include the output of

```text
/easy_model_entities debug_profile <profile id>
```

together with your `latest.log`, the mod and loader version, the Blockbench and plugin version, the
chosen preset and, if possible, a minimal `.bbmodel` that shows the problem.
