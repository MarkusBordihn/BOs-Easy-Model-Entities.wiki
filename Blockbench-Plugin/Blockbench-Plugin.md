# Blockbench Plugin

The **Easy Model Entities Exporter** turns the current Blockbench project into a ready-to-install
data pack and resource pack. It picks a fitting preset from your bone names, derives the dimensions
and visible bounds from the model, and validates everything before writing a single file.

You can still write the profile JSON by hand, see the [Profile Reference](Profile-Reference), but
the plugin is the shorter path.

New to the plugin? Start with the [Quick Guide](Blockbench-Plugin-Quick-Guide), or follow the
[Detailed Guide](Blockbench-Plugin-Detailed-Guide) step by step with screenshots. This page is the
reference for all fields and checks.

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
model part names. See [Supported Blockbench Features](Supported-Blockbench-Features) for which
cube, face and texture settings are rendered.

## 🧩 Examples

The project dialog of *File > New > Easy Model Entity* has an **Examples** button. It lists the
mod's example models sorted by body type, each with a preview, its preset and its animations. The
selected one opens as a new project whose group names, clips and textures already fit the preset.

The examples are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use and
change them freely, also in your own mods. If you use one unchanged or only slightly changed, give
credit, for example "Scarecrow model by Markus Bordihn (Easy Model Entities)". Models you have
clearly made your own need no credit. The credit is stored in the model and shown as **Credit** in
the project dialog.

## 🦴 Required Bones

Every body type needs a few groups with fixed names. If one of them is missing, the export is
blocked with an error, because the mod would show a pink box instead of the model. Extra groups
with other names are fine: they render, they just do not get an automatic transform. A `root`
group is optional: without one, the mod adds it virtually. Two groups with the same name, ignoring
case and surrounding spaces, only cause a warning, but animations and held items cannot tell them
apart.

Biped and humanoid:

- `head`
- `body`
- `left_arm`
- `right_arm`
- `left_leg`
- `right_leg`

Quadruped:

- `head`
- `body`
- `front_left_leg`
- `front_right_leg`
- `back_left_leg`
- `back_right_leg`
- optional tail bones such as `tail`, `tail_1`, or `body_tail`

Winged:

- `body`
- `head`
- `left_wing`
- `right_wing`
- optional `left_leg`, `right_leg`, and tail bones

Winged humanoid:

- `body`
- `head`
- `left_arm`
- `right_arm`
- `left_wing`
- `right_wing`

Arthropod:

- `body`
- `head`
- `front_left_leg`
- `front_right_leg`
- `middle_front_left_leg`
- `middle_front_right_leg`
- `middle_back_left_leg`
- `middle_back_right_leg`
- `back_left_leg`
- `back_right_leg`

Aquatic, amphibious, cuboid, and floating:

- `body`

Static models, such as shrines and mimic-style block models, have no required bones. Use
descriptive part names such as `lid`, `jaw` or `crystal`, and tail, wing or leg names only when you
want the automatic transform to move those parts.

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
| `hurt`   | after a hit          |
| `death`  | dying                |
| `sit`    | riding               |

`swim` plays in water for every body type. If one of the standard clips is missing, EME uses a
procedural fallback suitable for the configured body type. A model clip with the same name always
takes precedence.

A model on a player's shoulder plays `shoulder`, otherwise `sit`, otherwise `idle`.

Numbered clips such as `idle_2` or `walk_3` count as variants of the standard clip. EME picks a
different one each cycle; `animation.variant_mode` in the render profile controls this, see the
[Profile Reference](Profile-Reference).

Other clip names only play when you start them with the `animation play` command or through the
API. The plugin warns about them, so you notice a typo such as `wlak`. There are no state machines
and no Molang: keyframes need plain numbers, and a keyframe with an expression is skipped. Rotation,
position and scale keyframes are played.

A model can have up to 64 clips; above 32 the plugin shows a warning. If the preset renders without
animation (`static` body type or `animation.mode: none`), the plugin warns that the standard clips
are never played.

## 🧬 Inherited Animations

Several models in the Easy Model Entity format with the same bones can share their animations with
one parent model.

1. Save the child model, then click *Animation > Inherit Animations...* in the Animate tab and
   choose the parent `.bbmodel`.
2. The parent's animations are copied into a group named after the parent. They are saved in the
   child file, so the mod reads them like any other animation.
3. When the parent changes, the child offers a sync the next time you open it or switch to its tab.
   *Animation > Sync Inherited Animations...* shows each animation's status. Only the checked
   animations are replaced.

You can still edit inherited animations. Blockbench warns you once, and the sync dialog does not
check them by default. A sync never touches your own animations. When you link a parent, Blockbench
asks before it replaces your animations with the same name as a parent animation. To unlink the
parent, clear the field in *Inherit Animations...*.

## 📤 Export Dialog

Open it with *File > Export > Export Easy Model Entity*. The entry only shows up for projects in the
Easy Model Entity or Modded Entity format.

The dialog asks for:

- **Preset**: picked from your bone names, you can change it.
- **Namespace (mod id)**: usually your mod ID or pack name.
- **Profile ID**: derived from the project name, see below.
- **Minecraft Version**: the version the packs are written for.
- **Export Type**: see the table below.
- **Type**: Entity or Block Entity.
- **Include external textures**: see [Textures](#-textures).

Two plugin settings under *File > Preferences > Settings* are off by default:

- "Show advanced customization (Easy Model Entities)" adds a "Customize settings" checkbox. It opens
  extra sections to override preset values: host, dimensions, movement, behavior, attributes,
  rendering, animation and shoulder.
- "Show experimental presets (Easy Model Entities)" adds the custom preset and the presets that are
  still in development to the preset list.

Before writing anything, the plugin checks the model. Errors block the export, for example a
missing required bone, more than 64 clips, a model above the size limits from
[Supported Blockbench Features](Supported-Blockbench-Features#-limits), or cubes outside of a group.
For loose cubes, the dialog offers a "Wrap in root bone" button. Warnings, such as large textures or
hidden elements, do not block the export. Hidden elements (eye icon off) still render in game; turn
off their export checkbox instead.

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

The complete export contains `<profile_id>_datapack.zip`, `<profile_id>_resourcepack.zip` and a
`README.md` with install steps. Each pack has its own `pack.mcmeta`. Put the data pack into the
`datapacks` folder of the world and the resource pack into `resourcepacks`, then enable the resource
pack in game.

Use *Model only* when your mod ships its own entity classes and needs the visual side from EME — see
the [Developer Integration](Developer-Guide) page.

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

Textures without a namespace are packed as `<namespace>:textures/entity/<profile_id>.png`, with
`_<slot>` added for every slot after the first. Vanilla `minecraft:` textures are only referenced.
Textures of other mods are copied into the namespace of the export, keeping their path, unless
"Include external textures" is off; then they are only referenced. If two copied textures would end
up at the same path, the second one gets the `<profile_id>_<slot>` name instead.

EME reads the textures from the model itself, so `texture` and `textures` act as overrides. A
profile that maps a slot to a texture that no longer exists falls back to the model's texture and
logs a warning to export the render profile again.

## 🧾 Export Metadata

The exporter stores its settings inside the `.bbmodel` project, so reopening the model and exporting
again keeps your namespace, profile ID, preset and target version. The Minecraft runtime uses the
generated JSON profiles and the model geometry, not this metadata block.

## ✅ Checklist

- Model uses the **Easy Model Entity** or **Modded Entity** format.
- The required bones of the body type exist.
- Animation clips use the standard names from the table above, or numbered variants of them.
- Namespace and profile ID are lowercase and valid.
- Both packs are installed together, and the mod is on client and server.
- Run `/easy_model_entities validate_profiles` after loading the pack.
