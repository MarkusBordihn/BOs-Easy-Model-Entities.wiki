# Blockbench Plugin

The **Easy Model Entities Exporter** turns the current Blockbench project into a ready-to-install
data pack and resource pack. It picks a fitting preset from your bone names, derives the dimensions
and visible bounds from the model, and validates everything before writing a single file.

You can still write the profile JSON by hand — see the
[Profile Reference](Profile-Reference.md) — but the plugin is the shorter path.

> **Note:** This is an early release. Some settings and the export output may
> still change before the final version.

## 📥 Install

**Blockbench plugin list** (recommended): *File > Plugins > Available*, search for
`Easy Model Entities`. This is the reviewed release, so new versions can take a while to appear
there.

**Development version**: *File > Plugins > Load Plugin from URL* with this address:

```text
https://raw.githubusercontent.com/MarkusBordihn/BOs-Easy-Model-Entities-Blockbench-Plugin/refs/heads/master/plugins/easy_model_entities/easy_model_entities.js
```

This is the current `master` state — newer, but it may contain errors and is not reviewed.

The plugin only writes the pack files. The Easy Model Entities mod still has to be installed in
Minecraft, and on the server as well in multiplayer.

## 🧱 Model Format

Create the model as **Easy Model Entity** (*File > New > Easy Model Entity*). This format ships with
the plugin and is tailored to the mod.

The built-in **Modded Entity** format works too and can be exported with the same plugin. Block and
item formats are not supported — they do not provide the group structure EME needs.

Either way, EME expects cube-based elements and groups in the outliner. Group names become the EME
model part names.

## 🦴 Recommended Bones

Bone names are not hard validation requirements, but automatic animation and preset detection only
know specific names. A bone with a different name still renders, it just does not receive the
matching automatic transform.

Biped and humanoid:

- `root`
- `head`
- `body`
- `left_arm`
- `right_arm`
- `left_leg`
- `right_leg`

Quadruped:

- `root`
- `head`
- `body`
- `front_left_leg`
- `front_right_leg`
- `back_left_leg`
- `back_right_leg`
- optional tail bones such as `tail`, `tail_1`, or `body_tail`

Winged:

- `root`
- `body`
- `left_wing`
- `right_wing`
- optional `left_leg`, `right_leg`, and tail bones

Arthropod:

- `root`
- `body`
- `front_left_leg`
- `front_right_leg`
- `middle_front_left_leg`
- `middle_front_right_leg`
- `middle_back_left_leg`
- `middle_back_right_leg`
- `back_left_leg`
- `back_right_leg`

Static, cuboid, floating, shrine, and mimic-style block models:

- `root`
- descriptive part names such as `lid`, `jaw`, `crystal`, or `body`
- tail/wing/leg names only when you want EME's automatic transform to affect those parts

## 🎬 Animations

Blockbench keyframe animations are exported with the model. EME plays a clip when its name matches
one it knows:

| Clip     | When it plays        |
|----------|----------------------|
| `idle`   | standing still       |
| `walk`   | moving on the ground |
| `swim`   | moving in water      |
| `fly`    | flying               |
| `attack` | attacking            |
| `hurt`   | explicitly selected  |
| `death`  | explicitly selected  |
| `sit`    | explicitly selected  |

`hurt`, `death`, and `sit` need an animation command or a mod driving them. If one of the standard
clips is missing, EME uses a procedural fallback suitable for the configured body type. A model clip
with the same name always takes precedence.

Custom clip names can be played explicitly through the live playback command or API. There are no
state machines and no Molang.

## 📤 Export Types

| Type                                       | Output                                              |
|--------------------------------------------|-----------------------------------------------------|
| Complete: Data Pack + Resource Pack (ZIP)  | one archive with both packs and an install README   |
| Update: Resource Pack only (ZIP)           | after changing the model, texture or animations     |
| Update: Data Pack only (ZIP)               | after changing entity data such as size or movement |
| Standalone: write into mod project         | loose files into a selected `src/main/resources`    |
| Model only: mod integration (no data pack) | render profile, model and texture only              |

The two update exports keep the pairing of your last complete export, so the updated pack still
matches the one already installed. If the model **and** the entity data changed, export the complete
bundle again.

Use *Model only* when your mod ships its own entity classes and needs the visual side from EME — see
the [Developer Integration](Developer-Guide.md) page.

## 📦 What The Export Generates

```text
data/<namespace>/easy_model_entities/profiles/entity/<id>.json
data/<namespace>/easy_model_entities/profiles/block_entity/<id>.json

assets/<namespace>/easy_model_entities/render_profiles/entity/<id>.json
assets/<namespace>/easy_model_entities/render_profiles/block_entity/<id>.json
assets/<namespace>/easy_model_entities/models/<id>.bbmodel
assets/<namespace>/textures/entity/<texture>.png
```

The render profile ID always mirrors the server profile ID, including the
`entity/` or `block_entity/` part. There is no field to point it somewhere else.

The profile ID is derived from the project name and converted into a valid resource location:
uppercase becomes lowercase, `ä` becomes `ae`, `ß` becomes
`ss`, accents lose their marks, and everything else becomes `_`. Project names written completely in
a non-latin script cannot be converted and get a generated ID such as `model_1f4c8a20`. Check the
profile ID in the export dialog and set a readable one if you do not like the generated value — see
[Allowed Names And Characters](User-Guide#-allowed-names-and-characters) for the rules behind it.

A generated server profile stays small — only values that differ from the preset defaults are
written:

```json
{
  "schema_version": "0.2.0",
  "model_type": "entity",
  "preset_type": "winged_still",
  "dimensions": {
    "width": 0.925,
    "height": 0.781,
    "eye_height": 0.664
  },
  "version": "aa68885c"
}
```

And the matching render profile:

```json
{
  "schema_version": "0.2.0",
  "preset_type": "winged_still",
  "model": "example_org:easy_model_entities/models/dawn_sparrow",
  "texture": "example_org:textures/entity/dawn_sparrow.png",
  "rendering": {
    "visible_bounds_width": 0.925,
    "visible_bounds_height": 0.781,
    "visible_bounds_offset": [0, 0, 0.15]
  },
  "version": "aa68885c"
}
```

The `version` field pairs the two packs. If the values differ, the client falls back to the
placeholder model, so always install packs that were exported together.

## 🎨 Textures

A single texture is written as `texture`. Models with more than one texture also get a `textures`
map keyed by the texture slot, so you can mix your own textures with vanilla or other mods'
textures:

```json
{
  "texture": "minecraft:textures/entity/chest/normal.png",
  "textures": {
    "1": "my_pack:textures/entity/mimic_eye.png"
  }
}
```

Textures that already live under a namespace in Blockbench are referenced, not copied. Textures
without a namespace are packed into the resource pack.

## 🧾 Export Metadata

The exporter stores its settings inside the `.bbmodel` project, so reopening the model and exporting
again keeps your namespace, profile ID, preset and target version. The Minecraft runtime uses the
generated JSON profiles and the model geometry, not this metadata block.

## ✅ Checklist

- Model uses the **Easy Model Entity** or **Modded Entity** format.
- Bone names match the body type where automatic animation is wanted.
- Animation clips use the standard names from the table above.
- Namespace and profile ID are lowercase and valid.
- Both packs are installed together, and the mod is on client and server.
- Run `/easy_model_entities validate_profiles` after loading the pack.
