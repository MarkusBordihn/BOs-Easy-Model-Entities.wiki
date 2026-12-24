# Profile Reference

This page summarizes the current profile fields, IDs, presets, animation modes, and pack paths.

## 📁 Server Profiles

Server profiles live in the data pack:

```text
data/<namespace>/easy_model_entities/profiles/entity/<id>.json
data/<namespace>/easy_model_entities/profiles/block_entity/<id>.json
```

Important fields:

- `schema_version`: optional; current value is `0.2.0`.
- `model_type`: `entity` or `block_entity`.
- `preset_type`: server preset for behavior and host type.
- `version`: optional version string for cache and debug output.
- `entity`: optional; contains `type`, `movement_type`, and `body_type` to override what the preset
  picks.
- `block_entity`: optional; contains `type` and `body_type`.
- `dimensions`: optional size settings; contains `width`, `height`, and
  `eye_height`.
- `movement`: optional entity movement settings; contains `speed`,
  `step_height`, and `gravity`.
- `behavior`: optional entity behavior settings; contains `mode`,
  `look_at_players`, `random_stroll`, `invulnerable`, and `silent`. `invulnerable: true` protects
  the entity from all damage except `/kill`, `silent: true` mutes its sounds. Leaving them out or
  setting `false` keeps the vanilla `Invulnerable` and `Silent` tags, so `/data` still works.
- `attributes`: optional entity attributes; contains `max_health`,
  `movement_speed`, and `follow_range`.

Block entity profiles ignore entity movement, behavior, and attributes.

## 🪄 Generated Defaults

For pack authors, most fields are optional because EME derives them from the profile ID and preset.

Server profile defaults:

- `schema_version`: defaults to the current schema.
- `version`: defaults to an empty string.
- The render profile ID is always the server profile ID.
- `entity.type`, `entity.movement_type`, and `entity.body_type`: generated from the entity preset.
- `block_entity.type` and `block_entity.body_type`: generated from the block entity preset.
- `dimensions`: generated from the preset; block entities default to
  `width: 1.0`, `height: 1.0`, `eye_height: 0.5`.
- `movement`: generated from the movement type.
- `behavior`: generated from the preset and movement type.
- `attributes`: defaults to `max_health: 10.0`, movement speed from `movement`, and
  `follow_range: 16.0`.

Render profile defaults:

- `schema_version`: defaults to the current schema.
- `version`: defaults to an empty string.
- `body_type`: generated from `preset_type`, except for `custom`.
- `model`: defaults to `<namespace>:easy_model_entities/models/<name>`, where `<name>` is the
  profile path without `entity/` or `block_entity/`.
- `texture`: defaults to `<namespace>:textures/entity/<name>.png` if that file exists, otherwise
  the first texture of the model is used. This is also the default for block entities.
- `textures`: defaults to the textures of the model.
- `rendering`: generated from the render preset.
- `animation`: generated from the render preset.

### Texture Lookup

Each texture slot of the model is looked up in this order; the first file that exists wins:

1. The slot in `textures`, or `texture` for slot 0.
2. For slot 0 only: the default `<namespace>:textures/entity/<name>.png`.
3. The namespace and folder the texture has in Blockbench, as
   `<namespace>:textures/<folder>/<name>.png`.
4. The `relative_path` of the texture, either an `assets/<namespace>/textures/…` path or a path
   relative to the `.bbmodel` file that ends up inside `textures/`.

Changing the textures of a model therefore needs no new render profile, as long as the texture files
can be found this way. Textures embedded in the `.bbmodel` without a file have no location of their
own and need a `textures` entry.

## 🎨 Render Profiles

Render profiles live in the resource pack:

```text
assets/<namespace>/easy_model_entities/render_profiles/entity/<id>.json
assets/<namespace>/easy_model_entities/render_profiles/block_entity/<id>.json
```

Important fields:

- `schema_version`: optional; current value is `0.2.0`.
- `preset_type`: render preset for body type, defaults, and automatic animation.
- `body_type`: required only for `custom`; otherwise inferred from the preset.
- `version`: optional version string.
- `model`: ResourceLocation to the `.bbmodel` file without the file extension.
- `texture`: optional ResourceLocation to the texture of slot 0 with the file extension.
- `textures`: optional map from texture slot to ResourceLocation, overriding the model's textures.
- `add_ons`: optional list of models whose parts are added to the base model, see below.
- `texture_blends`: optional map from texture name to `cutout`, `translucent` or `emissive`.
- `rendering`: optional render bounds and shadow settings.
- `animation`: optional animation settings.
- `shoulder`: optional placement when the model sits on a player's shoulder.

`add_ons` and `texture_blends` need Easy Model Entities 2.8.0 or newer:

```json
{
  "model": "my_pack:easy_model_entities/models/guard",
  "add_ons": [
    {
      "model": "my_pack:easy_model_entities/models/backpack",
      "textures": { "0": "my_pack:textures/entity/backpack_red.png" }
    }
  ],
  "texture_blends": { "lantern": "emissive" }
}
```

- Parts of an add-on join the bone of the same name in the base model, which also sets pivot and
  rotation. New bones are added.
- Add-ons are applied in the listed order. If base and add-on animate the same bone in the same
  clip, the add-on wins.
- A texture with the same name and path as in the base model is shared. A texture without a path
  uses the one of the same name in the base model, unless `textures` sets another one.
- An add-on that is missing or broken is left out with a warning in the log.
- The key in `texture_blends` is the texture name in Blockbench without `.png`, or its index. Give
  the textures of an add-on their own names; a name that is used twice means the texture of the base
  model.
- A `texture blend` command or API call replaces the value for a single entity, except for `cutout`,
  which keeps it.

`rendering` supports:

- `scale`
- `shadow_radius`
- `visible_bounds_width` and `visible_bounds_height`: the box in blocks used to decide whether the
  model is on screen. `0` uses the hitbox. Set them when the model is larger than its hitbox, so it
  does not vanish at the edge of the screen.
- `visible_bounds_offset`: `[x, y, z]` in blocks, moves that box, default `[0, 0, 0]`.
- `opacity`: `0.0`–`1.0`, default `1.0`. Below `1.0` the model renders translucent; `0.0` hides it.
  A per-entity value set with `/easy_model_entities display opacity set` overrides this default.

`animation` supports:

- `mode`: `automatic`, `random_idle`, or `none`, see the modes in the Animation section below.
- `swing_speed`: speed of the procedural limb swing, default `1.0`.
- `walk_speed_multiplier`: strength of the procedural walk, default `1.0`.
- `idle_strength`: strength of the procedural idle motion, default `1.0`; `0` turns it off.
- `gait`: `natural` (default), `feline`, or `ungulate`. Only used by quadrupeds: `feline` takes
  shorter, quicker steps, `ungulate` longer, slower ones.
- `variant_mode`: `random`, `sequential`, or `none`; the default comes from the preset.
- `variant_weights`: optional map from clip name to a weight above `0`.

The numbers may not be negative. `variant_mode` and `variant_weights` are explained under
[Clip Variants](#clip-variants).

`shoulder` supports:

- `offset`: `[x, y, z]` in blocks, default `[0, 0, 0]`. `x` moves the model away from the neck and
  is mirrored for the right shoulder, `y` moves it up and `z` moves it forward.
- `scale`: multiplier on top of the model scale, default `1.0`.

```json
{
  "shoulder": {
    "offset": [0.05, 0.0, 0.0],
    "scale": 0.75
  }
}
```

On the shoulder the model plays its `shoulder` clip, otherwise `sit`, otherwise `idle`.
`/easy_model_entities shoulder sit entity <targets> <player>` seats a model on a free shoulder; it
drops off on the same triggers as a parrot.

## 🗂️ Model And Texture Paths

Blockbench models:

```text
assets/<namespace>/easy_model_entities/models/<model>.bbmodel
```

Textures:

```text
assets/<namespace>/textures/entity/<texture>.png
assets/<namespace>/textures/block/<texture>.png
```

Example:

```json
{
  "model": "my_pack:easy_model_entities/models/shrine",
  "texture": "my_pack:textures/block/shrine.png"
}
```

## 🧱 Block Entity Presets

More context is available in [Block Entities](Block-Entity-Guide).

- `static`: static EME host block entity.
- `ticking`: WIP for pack-authored behavior; the host type has client and server tick support, but
  no built-in visible behavior yet.
- `animated`: continuously animated EME host block entity.
- `animated_randomly`: client-side random idle animation with pauses.

Registered EME host block IDs:

- `easy_model_entities:static_block`
- `easy_model_entities:ticking_block`
- `easy_model_entities:animated_block`
- `easy_model_entities:animated_randomly_block`

Registered EME host block entity type IDs:

- `easy_model_entities:static_block_entity`
- `easy_model_entities:ticking_block_entity`
- `easy_model_entities:animated_block_entity`
- `easy_model_entities:animated_randomly_block_entity`

## 🧍 Entity Presets

More context is available in [Entities](Entity-Guide).

Stable presets for pack authors:

- `static`
- `statue`
- `humanoid_still`
- `humanoid_wandering`
- `quadruped_still`
- `quadruped_wandering`
- `aquatic_still`
- `aquatic_swimming`: swims around in water.
- `amphibious_still`
- `amphibious_wandering`: walks on land and swims in water.

WIP presets:

- `custom`: supported by the parser, mainly useful for mod-owned profiles that provide explicit host
  settings and dimensions.
- `arthropod_still`
- `arthropod_wandering`: render/body preset exists, ground movement uses the generic `ground_entity`
  host.
- `cuboid_still`
- `cuboid_hopping`: render/body preset exists, dedicated hopping movement is not implemented yet.
- `floating_still`: render/body preset exists, dedicated floating movement is not implemented yet.
- `winged_still`
- `winged_wandering`: render/body preset exists, dedicated flying movement is not implemented yet.
- `winged_humanoid_still`
- `winged_humanoid_wandering`: render/body preset exists, dedicated flying movement is not
  implemented yet.

Registered EME host entity type IDs:

- `easy_model_entities:static_entity`
- `easy_model_entities:ground_entity`
- `easy_model_entities:aquatic_entity`: used by the `aquatic_*` presets.
- `easy_model_entities:amphibious_entity`: used by the `amphibious_*` presets.

## 🧬 Body Types

Current body types:

- `static`
- `biped`
- `quadruped`
- `aquatic`
- `amphibious`
- `winged`
- `winged_humanoid`
- `arthropod`
- `cuboid`
- `floating`

The `preset_type` determines the `body_type`, which in turn decides the required model parts (bones)
and the procedural animation. See [Bones (Model Parts)](#-bones-model-parts).

## 🦴 Bones (Model Parts)

EME matches Blockbench bones (groups) by name. Bone names are **case-insensitive**
and surrounding whitespace is trimmed, so `Body`, `body`, and `BODY` all resolve to `body`. Use the
names below to make a model work with a preset and its automatic animation.

Recognized bone names:

- `root`, `head`, `body`
- `left_arm`, `right_arm`
- `left_leg`, `right_leg`
- `front_left_leg`, `front_right_leg`, `back_left_leg`, `back_right_leg`
- `middle_front_left_leg`, `middle_front_right_leg`, `middle_back_left_leg`,
  `middle_back_right_leg`
- `left_wing`, `right_wing`
- `tail`, `tail_fin` (any bone named `tail`/`tail_fin`, or starting with `tail_`, ending with
  `_tail`, or containing `_tail_`, is animated as a tail)
- `left_hand`, `right_hand`, `left_item`, `right_item`: where a held item is drawn, when a mod turns
  on hand item rendering. Without them EME falls back to the arm, head or body.

### Required Bones Per Body Type

A model is rejected with `CLIENT_BODY_TYPE_MISMATCH` if a required bone is missing. `root` is
optional for every body type: without a `root` bone anywhere in the model, EME wraps the top-level
bones in a virtual `root`, so the root poses for sitting, hurt and death still apply. Bone names
should be unique; two bones with the same name only produce a warning, but animations, poses and
held items cannot tell them apart.

- `static` (presets `static`, `statue`, `custom`): none.
- `biped` (presets `humanoid_still`, `humanoid_wandering`): `head`, `body`,
  `left_arm`, `right_arm`, `left_leg`, `right_leg`.
- `quadruped` (presets `quadruped_still`, `quadruped_wandering`): `body`, `head`,
  `front_left_leg`, `front_right_leg`, `back_left_leg`, `back_right_leg`.
- `aquatic` (presets `aquatic_still`, `aquatic_swimming`): `body`.
- `amphibious` (presets `amphibious_still`, `amphibious_wandering`): `body`.
- `winged` (presets `winged_still`, `winged_wandering`): `body`, `head`,
  `left_wing`, `right_wing`.
- `winged_humanoid` (presets `winged_humanoid_still`, `winged_humanoid_wandering`):
  `body`, `head`, `left_arm`, `right_arm`, `left_wing`, `right_wing`.
- `arthropod` (presets `arthropod_still`, `arthropod_wandering`): `body`, `head`,
  `front_left_leg`, `front_right_leg`, `middle_front_left_leg`,
  `middle_front_right_leg`, `middle_back_left_leg`, `middle_back_right_leg`,
  `back_left_leg`, `back_right_leg`.
- `cuboid` (presets `cuboid_still`, `cuboid_hopping`): `body`.
- `floating` (preset `floating_still`): `body`.

### Animated Bones Per Body Type

Beyond required bones, the procedural animation drives these parts when present.
`_still` presets only play the idle animation; the matching moving preset (`_wandering`,
`_swimming`, `_hopping`) adds the walk/swim animation. `tail`
parts are animated for every non-static body type.

- `biped`: walk swings `left_arm`, `right_arm`, `left_leg`, `right_leg`; idle breathes `body` and
  `head`.
- `quadruped`: walk swings all four `*_leg` bones (and `left_leg`/`right_leg`); idle breathes `body`
  and `head`.
- `winged`: walk swings `left_leg`/`right_leg` and flaps `left_wing`/`right_wing`; idle flaps the
  wings and breathes `body` and `head`.
- `winged_humanoid`: walk swings `left_arm`, `right_arm`, `left_leg`,
  `right_leg` and flaps the wings; idle flaps the wings and breathes `body` and
  `head`.
- `arthropod`: walk swings all eight `*_leg` bones; idle breathes `body` and
  `head`.
- `aquatic` and `amphibious`: sway the `tail`; idle breathes `body` and `head`. Legs are not
  animated.
- `cuboid`: idle only, rocks `body` and tilts `head` like a lid.
- `floating`: idle only, breathes `body` and `head`.
- `static`: no animation.

## 🚶 Movement And Behavior

Movement types:

- `static`
- `ground`
- `water`: default for the `aquatic_*` presets.
- `amphibious`: default for the `amphibious_*` presets.

Behavior modes:

- `static`
- `idle_only`
- `ambient`
- `external_owner`: WIP marker for mod-owned behavior; the current EME host entities do not add
  special logic for it.

For common pack use, presets usually provide good defaults. Override movement, behavior, or
attributes only when the default behavior is not enough.

## 🎞️ Animation

Render profile example:

```json
{
  "animation": {
    "mode": "random_idle",
    "walk_speed_multiplier": 1.0,
    "variant_mode": "random"
  }
}
```

Modes:

- `automatic`: default behavior based on preset and entity state.
- `random_idle`: short idle bursts with pauses.
- `none`: no built-in automatic animation.

Animation is procedural and driven by `mode`, `swing_speed`, `walk_speed_multiplier`,
`idle_strength`, and `gait`. `random_idle` currently uses 53-tick bursts and waits 200 to 400 ticks
before starting another burst.

`variant_mode` and `variant_weights` are unrelated to `mode` and only control how EME picks between
several clips of the same family, see [Clip Variants](#clip-variants).

### Standard Keyframe Clips

In addition to the procedural layer, EME plays Blockbench keyframe animations with the standard
names `idle`, `walk`, `swim`, `fly`, `attack`, `hurt`, `death`, and `sit` directly from the
`.bbmodel` file:

- The clip is selected automatically: `idle` while standing, `walk` while moving, `swim` while
  moving in water (any body type, `walk` if the model has no `swim` clip), `fly` while a model is
  airborne, `attack` while the entity is swinging.
- `death` plays once and holds its last frame while the entity dies, even over an animation that was
  set or played; only `animation.mode: none` keeps the explicit one. Vanilla removes a dead entity
  after one second, so a longer `death` clip is cut off. `hurt` plays once after a hit, and `sit`
  loops while the entity rides something. This only happens when the model has the clip;
  their procedural fallbacks still play only when selected through the API or animation commands.
- An aquatic model without a `walk` clip lies on its side and flops on land, like a vanilla fish.
- Bones with keyframes in the active clip replace the procedural animation for that bone; bones
  without keyframes keep the procedural animation.
- Rotation and position channels are supported with linear and step interpolation; other
  interpolation modes are treated as linear.
- `walk` and `swim` clips are advanced by the distance walked (scaled by
  `swing_speed`), so the cadence matches the movement speed; `idle` and `fly`
  play in real time.
- If a standard clip is missing, EME provides a procedural fallback. These include stationary
  `walk`/`run`, swimming, flying, attacks, a hurt reaction, a death fall, and body-type-specific
  sitting poses. Model clips always take precedence.
- `/easy_model_entities animation set entity <targets> <state>` forces a state (`idle`, `walk`,
  `run`, `swim`, `fly`, `attack`, `hurt`, `death`, `sit`, back to
  `auto`) on host entities, for example to preview clips without moving the entity.
- `/easy_model_entities animation play entity <targets> <animation>` starts live playback. Add
  `once`, `loop`, `repeat`, or `hold` (play once, then keep the last frame); a trailing number after
  the blend and duration ticks sets the playback speed. Use `animation stop` and
  `animation restart` to control it.
- `/easy_model_entities animation play entity <targets> sequence "<clips>" [fallback <state>]`
  chains up to 16 clips; each one starts when the previous ends.
- Custom named clips can be played through the live playback API and command. Molang expressions,
  animation state machines, and effect keyframes are not supported.

### Clip Variants

A clip name that ends in a number is treated as a variant of the clip without that number, so
`idle`, `idle_2`, and `idle_3` form one `idle` group. EME picks one of them instead of always
playing the same clip, which makes a group of identical entities look alive. A blank works as well
as an underscore, so a Blockbench clip named "Idle 2" is recognised too.

- The pick is renewed at a boundary that cannot be seen: `idle`, `sit`, `fly`, `hurt`, `death` and
  custom clips at the end of a loop, `walk` and `swim` at the end of a step cycle, `attack` at the
  start of a swing.
- A clip that does not loop never rotates, because it has no cycle end.
- Variants work for custom clips as well: `wave`, `wave_2` are a `wave` group, so
  `animation play entity @e wave` picks one of them.
- `named:idle_2` always plays exactly that clip, while the state `idle` rotates. Use the `named:`
  prefix to pin one variant.
- A group also works without the bare base name: a model with only `idle_2` and `idle_3` has a
  working `idle` state.
- Numbers with a leading zero, `idle_0`, and names like `idle_2_3` or `idle_special` are ordinary
  clip names, not variants.
- `"variant_mode": "sequential"` plays the group in order instead of at random,
  `"variant_mode": "none"` always plays the first clip of a group.
- `variant_weights` makes some variants more likely in `random` mode. A clip without a weight counts
  as `1`, and a weight must be greater than `0`. A group with a weight can play the same clip twice
  in a row; a group without one never repeats a clip directly.

  ```json
  {
    "animation": {
      "variant_mode": "random",
      "variant_weights": { "idle": 6, "idle_2": 3, "idle_3": 1 }
    }
  }
  ```

- The pick happens on the client, so two players can briefly see different variants on the same
  entity. To give everyone the same clip, use
  `/easy_model_entities animation play entity <targets> random "idle_2,idle_3"`: the server picks
  one clip from the list and sends it to every client. The list needs quotes and accepts up to 16
  clips.

## 🩺 Diagnostics

`/easy_model_entities validate_profiles` reports two levels. An **error** means the profile is
inactive and cannot be summoned or placed; a **warning** means the profile still works but something
is likely not what you intended:

- Unknown field: a field name that EME does not know is ignored. This is almost always a typo
  (`shadow_radus` instead of `shadow_radius`).
- Missing `schema_version`: the current schema is assumed and **no migration is applied**. Add the
  field to files written for an older EME version.
- One-sided `version`: only the data pack or only the resource pack declares a
  `version`, so the two are never checked against each other. Set it on both sides or on neither.
- Missing texture: reported as an error naming the texture and every location that was tried, but
  the model still renders with a pink placeholder texture so the shape stays recognizable.
- Outdated texture mapping: `textures` points to a file that does not exist, but the model's own
  texture does. The model's texture is used; export the render profile again.
- Unknown texture slot: `textures` maps a slot the model does not have.

Files that cannot be loaded at all are listed as well, instead of being dropped silently:

- A profile outside of `profiles/entity/` or `profiles/block_entity/`.
- A render profile outside of `render_profiles/entity/` or
  `render_profiles/block_entity/`; it can never match a server profile and is not offered in the
  creative tabs.
- A file name that cannot be used as a resource location; use lowercase letters, digits, `_`, `-`
  and `/` only.

## 🎁 Bundled Examples

The current examples use the namespace `easy_model_entities_examples`. Each one demonstrates
something the others do not.

Entities:

- `entity/training_dummy`: `statue` preset, 128×128 texture.
- `entity/little_explorer`: biped with `idle` and `walk` clips.
- `entity/stone_crawler`: `quadruped_wandering`.
- `entity/stone_turtle`: amphibious with `idle` and `walk` clips.
- `entity/custom_strider`: `preset_type: custom` with explicit host settings.
- `entity/coral_drifter`: aquatic with a `swim` clip.
- `entity/dawn_sparrow`: winged with a `fly` clip.
- `entity/perched_sparrow`: a `*_still` preset with `idle_only` behavior.
- `entity/skybound_wanderer`: winged humanoid with arms and wings.
- `entity/dust_skitter`: arthropod with the eight-leg bone naming.
- `entity/rune_cube`: cuboid.
- `entity/wisp_lantern`: floating.
- `entity/disguised_chestling`: multiple textures, a vanilla texture reference, and
  `animation.idle_strength`.
- `entity/orientation_test`: per-face UVs (`box_uv: false`).
- `entity/text_example`: per-face UV mirroring.
- `entity/acorn_trotter`: every automatic clip (`idle`, `walk`, `attack`, `hurt`, `death`, `sit`),
  an `idle_2` variant, a `shoulder` clip, scale keyframes, `once`/`hold` and smooth keyframes.
- `entity/patchwork_traveller`: a body with a gear add-on (`add_ons`), five textures and a lamp that
  glows in the dark (`texture_blends`).

Block entities:

- `block_entity/shrine`: `animated_randomly` preset with `animation.mode` and two idle clips.
- `block_entity/music_box`: `animated` preset whose `idle` clip plays all the time.
- `block_entity/scarecrow`: `static` preset, no `root` group, three textures and `inflate` in both
  directions.
