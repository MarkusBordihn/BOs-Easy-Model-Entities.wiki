# Pack Usage

This page is for players and pack authors who want to use Easy Model Entities with resource packs
and data packs only. You do not need Java code for this.

> If you build your model in Blockbench, the
> [Blockbench Plugin](Blockbench-Plugin) writes all of these files for you.
> This page explains what it generates and how to write it by hand.

## ✅ Requirements

- Easy Model Entities is installed on the client and the server.
- Your data pack contains the server profiles.
- Your resource pack contains render profiles, `.bbmodel` files, and textures.
- Server profiles and render profiles use matching namespaces and IDs.

## 🧭 Entity Or Block Entity?

Use an [entity](Entity-Guide) when your model should move, use pathfinding, or react like a mob.
Entities are more flexible, but Minecraft has to manage them as moving objects.

Use a [block entity](Block-Entity-Guide) when your model stays at one block position. Block entities
are often better for decorations, shrines, mimics, and machines because they do not need mob
movement logic.

Recommended stable starting points are `humanoid_wandering`,
`quadruped_wandering`, `statue`, and the block entity preset
`animated_randomly`. Some other presets already exist for schema and renderer support, but are still
marked as WIP in the [Profile Reference](Profile-Reference).

## 📁 File Structure

A typical pack looks like this:

```text
data/<namespace>/easy_model_entities/profiles/entity/<id>.json
data/<namespace>/easy_model_entities/profiles/block_entity/<id>.json

assets/<namespace>/easy_model_entities/render_profiles/entity/<id>.json
assets/<namespace>/easy_model_entities/render_profiles/block_entity/<id>.json
assets/<namespace>/easy_model_entities/models/<model>.bbmodel
assets/<namespace>/textures/entity/<texture>.png
assets/<namespace>/textures/block/<texture>.png
```

`<namespace>` is your pack or mod namespace, for example `my_pack`.

Profile IDs include their type path, and commands use them that way:

```text
my_pack:entity/little_explorer
my_pack:block_entity/shrine
```

The render profile always has the same ID as its server profile, so both files sit at the same path
below `profiles/` and `render_profiles/`.

Model IDs do not include `.bbmodel`. Texture IDs do include `.png`.

## 🔤 Allowed Names And Characters

File names, folder names, namespaces and every ID inside a profile follow the Minecraft rules for
resource locations:

| Part               | Allowed characters               |
|--------------------|----------------------------------|
| Namespace          | `a-z`, `0-9`, `_`, `-`, `.`      |
| Path and file name | `a-z`, `0-9`, `_`, `-`, `.`, `/` |

No uppercase letters, no spaces, and no umlauts, accents or other non-ASCII characters —
`Bär Wächter.json`, `My Block.json` and `モデル.json` are all invalid.

**Important:** Minecraft removes files with invalid names while it reads the pack, before Easy Model
Entities ever sees them. The profile is then simply missing, and the only hint is a line in
`logs/latest.log`:

```text
[Worker-Main-x/WARN]: Invalid path in pack: my_pack:.../Bär Wächter.json, ignoring
```

So rename the file rather than looking for an EME error message. IDs written *inside* a profile
(`model`, `texture`, `entity.type`) are checked by EME itself, which deactivates the profile and
logs the offending value.

Convert special characters yourself when you write a pack by hand — `ä` → `ae`,
`ö` → `oe`, `ü` → `ue`, `ß` → `ss`, accents to their base letter, spaces to `_`:

```text
Bär Wächter  ->  baer_waechter
Café Crème   ->  cafe_creme
```

The [Blockbench Plugin](Blockbench-Plugin) does this conversion automatically for the profile ID it
derives from the project name.

Free text is not affected: `version` and in-game display names accept any language and any
character. Bone and cube names inside the model may also use any character, but they are matched in
lower case, and the body type parts (`head`, `body`, `left_arm`, …) must keep their English names to
be animated.

## 🪶 Simplified Profiles

For normal pack use, start with the small version. EME fills many fields from the preset:

- `schema_version` defaults to the current schema.
- `version` can stay empty unless you want client/server asset mismatch checks.
- `dimensions`, `movement`, `behavior`, and `attributes` are generated from the server preset.
- `body_type`, `rendering`, and `animation` are generated from the render preset.
- `model` and `texture` can be left out if the files use the default paths: the profile ID without
  `entity/` or `block_entity/`, as below.

Practical entity setup with default model and texture paths:

```text
data/my_pack/easy_model_entities/profiles/entity/little_explorer.json
assets/my_pack/easy_model_entities/render_profiles/entity/little_explorer.json
assets/my_pack/easy_model_entities/models/little_explorer.bbmodel
assets/my_pack/textures/entity/little_explorer.png
```

Server profile:

```json
{
  "schema_version": "0.2.0",
  "model_type": "entity",
  "preset_type": "humanoid_wandering"
}
```

Render profile:

```json
{
  "preset_type": "humanoid_wandering"
}
```

Practical block entity setup keeps the texture explicit, because block textures usually live under
`textures/block`:

```json
{
  "schema_version": "0.2.0",
  "model_type": "block_entity",
  "preset_type": "animated_randomly"
}
```

```json
{
  "preset_type": "static",
  "texture": "my_pack:textures/block/shrine.png",
  "animation": {
    "mode": "random_idle"
  }
}
```

The longer examples below show fields that an exporter may generate when the model needs custom
dimensions, bounds, versions, or animation tuning.

## 🧍 Entity Example

Full details are on [Entities](Entity-Guide).

Data pack server profile:

```json
{
  "schema_version": "0.2.0",
  "model_type": "entity",
  "preset_type": "humanoid_wandering",
  "version": "my-entity-v1"
}
```

Resource pack render profile:

```json
{
  "preset_type": "humanoid_wandering",
  "version": "my-entity-v1",
  "model": "my_pack:easy_model_entities/models/little_explorer",
  "texture": "my_pack:textures/entity/little_explorer.png",
  "animation": {
    "walk_speed_multiplier": 0.85
  }
}
```

Summon it in game:

```mcfunction
/easy_model_entities summon my_pack:entity/little_explorer
```

## 🧱 Block Entity Example

Full details are on [Block Entities](Block-Entity-Guide).

Data pack server profile for a fixed shrine that only animates sometimes:

```json
{
  "schema_version": "0.2.0",
  "model_type": "block_entity",
  "preset_type": "animated_randomly",
  "version": "my-shrine-v1",
  "dimensions": {
    "width": 1.0,
    "height": 1.35,
    "eye_height": 0.75
  }
}
```

Resource pack render profile:

```json
{
  "preset_type": "static",
  "version": "my-shrine-v1",
  "model": "my_pack:easy_model_entities/models/shrine",
  "texture": "my_pack:textures/block/shrine.png",
  "animation": {
    "mode": "random_idle"
  }
}
```

Place it in game:

```mcfunction
/easy_model_entities place_block my_pack:block_entity/shrine
```

The model faces you when you place it and keeps that direction.

`animated_randomly` selects the EME host block entity that supports random idle animation. The
client plays a short idle burst and then waits before playing it again.

## 🎞️ Animation Modes

- `automatic`: EME picks the standard animation from the preset and entity state.
- `random_idle`: plays short idle bursts with pauses between them.
- `none`: disables built-in automatic animation. This is mainly useful for mods that animate model
  parts from Java.

If the `.bbmodel` contains Blockbench keyframe animations named `idle`, `walk`, `swim`, `fly`,
`attack`, `hurt`, `death`, or `sit`, EME uses them instead of the matching procedural fallback.
`hurt`, `death`, and `sit` play after a hit, while dying, and while riding. See the
[Profile Reference](Profile-Reference#standard-keyframe-clips) for details.

## 🛠️ Useful Commands

`list_profiles` is open to every player. All other commands need permission level 2, the same as
vanilla cheat commands.

List loaded server profiles:

```mcfunction
/easy_model_entities list_profiles
```

Active profiles are shown in green, invalid ones in red. Click a profile ID to copy it.

Validate loaded profiles:

```mcfunction
/easy_model_entities validate_profiles
```

Errors mean the profile cannot be used at all. Warnings mean it still works but something is
probably wrong: a misspelled field name, a missing `schema_version`, or a `version` that only one of
the two packs declares. Files that were skipped entirely, for example a profile placed outside of
the `entity` and `block_entity` folders, are listed here as well. See
[Diagnostics](Profile-Reference#-diagnostics) for the full list.

Debug one profile:

```mcfunction
/easy_model_entities debug_profile my_pack:entity/little_explorer
```

Summon an entity:

```mcfunction
/easy_model_entities summon my_pack:entity/little_explorer
```

Place a block entity:

```mcfunction
/easy_model_entities place_block my_pack:block_entity/shrine
```

Give spawn items for a profile, up to 64 at once. Entity profiles give an item that spawns the
entity, block entity profiles one that places the block:

```mcfunction
/easy_model_entities give @p my_pack:entity/little_explorer
/easy_model_entities give @a my_pack:block_entity/shrine 4
```

The tooltip of a spawn item warns in red when its profile is not loaded or invalid, or when the
model cannot be rendered on your client and a placeholder is shown instead.

Show the profile of a model, or switch a placed block entity to another profile of the same block
entity type:

```mcfunction
/easy_model_entities profile get entity <UUID>
/easy_model_entities profile set block ~ ~1 ~ my_pack:block_entity/shrine_night
```

Force an animation state on host entities, for example to preview a keyframe clip without moving the
entity:

```mcfunction
/easy_model_entities animation set entity <UUID> walk
/easy_model_entities animation set entity <UUID> sit loop
/easy_model_entities animation set entity <UUID> auto
/easy_model_entities animation get entity <UUID>
```

Supported states: `auto`, `idle`, `walk`, `run`, `swim`, `fly`, `attack`, `hurt`, `death`, `sit`,
or the name of a custom clip. `walk`/`run` play the `walk` clip, and `auto` returns to automatic
selection. `loop` or `once` at the end overrides the loop setting of the clip. If a standard clip is
missing, EME uses its body-type-aware fallback pose instead. The state is saved with the entity, so
it survives a reload. `animation get` shows the state that is set.

Use live playback to play once, loop, repeat, or hold an animation without changing the
synchronized fallback state:

```mcfunction
/easy_model_entities animation play entity <UUID> attack
/easy_model_entities animation play entity <UUID> hurt
/easy_model_entities animation play entity <UUID> death
/easy_model_entities animation play entity <UUID> death hold
/easy_model_entities animation play entity <UUID> swim loop
/easy_model_entities animation play entity <UUID> fly loop
/easy_model_entities animation play entity <UUID> sit loop
/easy_model_entities animation play entity <UUID> wave repeat 3
/easy_model_entities animation play entity <UUID> attack once immediate 5 0 2.0
/easy_model_entities animation restart entity <UUID>
/easy_model_entities animation stop entity <UUID>
/easy_model_entities animation stop entity <UUID> after_current 5
```

`hold` plays the clip once and keeps its last frame until you stop it or play another clip.
`repeat <count>` plays it the given number of times. `immediate` switches at once, `after_current`
waits until the running clip ends. The numbers after it are the blend ticks, the duration in ticks
and the playback speed from `0.05` to `16`; each needs the ones in front of it, and a duration of
`0` means no limit. `restart` starts the running clip from the beginning.

If the model ships several clips of the same family (`idle`, `idle_2`, `idle_3`), EME picks one of
them automatically, see [Clip Variants](Profile-Reference#clip-variants). To let every player see
the same clip, name the candidates yourself:

```mcfunction
/easy_model_entities animation play entity <UUID> random "idle_2,idle_3,wave"
```

Chain several clips into one run, for example a wake-up that ends in a looping idle:

```mcfunction
/easy_model_entities animation play entity <UUID> sequence "wake,ready"
/easy_model_entities animation play entity <UUID> sequence "wake,ready" fallback idle
```

Each clip starts when the previous one ends, up to 16 clips. Without `fallback` the model returns to
its automatic animation; with it, the named state loops until it is stopped. A later `animation play`
or `animation stop` discards the remaining clips.

Swap the texture of a model at runtime, for example a separate face texture of a robot:

```mcfunction
/easy_model_entities texture set entity <UUID> slot screen my_pack:textures/entity/screen_sad.png
/easy_model_entities texture set entity <UUID> default my_pack:textures/entity/echo_blue.png
/easy_model_entities texture get entity <UUID>
/easy_model_entities texture clear entity <UUID> slot screen
/easy_model_entities texture clear entity <UUID> default
/easy_model_entities texture clear entity <UUID>
```

`default` is the first texture of the model, a named slot is the Blockbench texture name in lower
case without the `.png` ending, and `#1` addresses the second texture by index. The override is
saved with the entity and sent to every player, so it survives a reload and a relog. `clear` without
a slot removes every override. A texture that is missing or larger than 2048 pixels is ignored and
the model keeps its original texture; `get` shows what is actually set. Block entities use the same
commands with `block <x> <y> <z>` instead of `entity <UUID>`.

A half-transparent texture such as a glass visor or a glowing screen needs `translucent`, otherwise
partly transparent pixels are drawn fully opaque or dropped completely:

```mcfunction
/easy_model_entities texture set entity <UUID> slot screen my_pack:textures/screen_on.png translucent
/easy_model_entities texture blend entity <UUID> slot screen translucent
/easy_model_entities texture blend entity <UUID> slot screen cutout
/easy_model_entities texture blend entity <UUID> default translucent
```

`cutout` is the normal mode and needs no command. `set` without a trailing mode keeps the mode the
slot already has, and `blend` changes it without touching the texture, so a slot can render its own
texture translucent.

`emissive` makes a slot glow on its own, so a screen, a rune or a lantern pane stays bright at night
without lighting up the block around it:

```mcfunction
/easy_model_entities texture blend entity <UUID> slot screen emissive
```

An emissive slot still respects `display opacity`, but it always draws both sides of a face, even on
a model that otherwise hides its back faces.

Fade a model out or make it glow in the dark, for example a ghost or a lantern:

```mcfunction
/easy_model_entities display opacity set entity <UUID> 40
/easy_model_entities display opacity get entity <UUID>
/easy_model_entities display opacity clear entity <UUID>
/easy_model_entities display light set entity <UUID> 15
/easy_model_entities display light get entity <UUID>
/easy_model_entities display light clear entity <UUID>
```

Opacity is a percentage from `0` to `100`, light a block light level from `0` to `15`. Both are
saved with the entity and sent to every player, so they survive a reload and a relog. `0` opacity
hides the model completely, and a light level never darkens a model that already stands in brighter
light. `clear` returns to the `rendering.opacity` value of the render profile. Block entities use
`block <x> <y> <z>` instead of `entity <UUID>`.

`set` and `clear` return the number of changed targets, `get` the value of a single target, so both
work with `execute store result`:

```mcfunction
/execute store result score @s ghost_fade run easy_model_entities display opacity get entity <UUID>
```

Freeze an entity in place, for example a statue that should not wander off:

```mcfunction
/easy_model_entities behavior set entity <UUID> frozen
/easy_model_entities behavior set entity <UUID> auto
/easy_model_entities behavior get entity <UUID>
```

`frozen` turns off the AI of the entity, the same as the vanilla `NoAI` tag. `auto` returns to the
behavior of its profile, and `behavior get` shows which of the two is active. This only works on
entities, not on block entities.

`animation play`, `stop`, `restart` and every `get` work on every EME model, including models
another mod renders through EME. Commands that change saved state, such as `animation set` and the
`set`, `clear` and `blend` commands for textures and display, only work on EME's own entities and
block entities, or on models whose mod allows the change. `behavior` and `shoulder` need an EME
entity.

Seat a small model on a player's shoulder, like a parrot:

```mcfunction
/easy_model_entities shoulder sit entity <UUID> <player>
```

The player has to stand on the ground with a free shoulder. The model drops off when the player
falls, swims, flies, sleeps or takes damage, and is placed back into the world with its settings.
The `shoulder` block of the render profile tunes its position and size.

Look at an EME and press Tab while entering the `targets` argument. EME suggests its UUID first. If
the entity moved slightly off the crosshair, an EME within one block of the sight line is used.
Selectors such as `@e[distance=..8]` remain available.

## 🎁 Bundled Examples

The bundled examples use the namespace `easy_model_entities_examples`. You can use them as templates
for your own pack. See [Demo Commands](Demo) for the exact commands.

## 🧰 Blockbench Plugin

The [Blockbench Plugin](Blockbench-Plugin) exports the current Blockbench project as a
ready-to-install data pack and resource pack, so you do not have to write any of the JSON above by
hand. That page covers installing the plugin, the supported model formats, useful bone names, the
animation clip names, and the export types — including update exports that rebuild only one of the
two packs.
