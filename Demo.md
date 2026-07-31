# Demo Commands

This page shows the built-in demo profiles for a development or test world. The examples use the
namespace `easy_model_entities_examples`.

Use the commands under `/easy_model_entities`. They validate the profile and choose the matching
host type automatically.

## 🩺 Diagnostics

List profiles:

```mcfunction
/easy_model_entities list_profiles
```

This shows all loaded server profiles and whether they are active or invalid.

Validate profiles:

```mcfunction
/easy_model_entities validate_profiles
```

Use this first when a demo model is missing, invisible, or falls back to the default model.

Debug one profile:

```mcfunction
/easy_model_entities debug_profile easy_model_entities_examples:entity/little_explorer
```

This prints server status, render status, dimensions, host type, body type, and fallback
information.

## 🧍 Test Entities

### Training Dummy

```mcfunction
/easy_model_entities summon easy_model_entities_examples:entity/training_dummy
```

`entity/training_dummy` is a static wooden marker. It does not move. The command creates a host
entity with the demo profile
`easy_model_entities_examples:entity/training_dummy`.

### Little Explorer

```mcfunction
/easy_model_entities summon easy_model_entities_examples:entity/little_explorer
```

`entity/little_explorer` is a small humanoid ground entity. It uses the
`humanoid_wandering` preset, so it can randomly stroll and use walking animation when it moves. The
command creates the matching ground host from the profile.

### Stone Turtle

```mcfunction
/easy_model_entities summon easy_model_entities_examples:entity/stone_turtle
```

`entity/stone_turtle` is a slow quadruped ground entity. Its profile explicitly enables
`random_stroll` and uses reduced movement speed. The command creates the matching ground host from
the profile.

### All Bundled Entities

Every bundled entity can be summoned the same way. Each one demonstrates a different feature, so
there is no near-duplicate to sift through:

```mcfunction
/easy_model_entities summon easy_model_entities_examples:entity/training_dummy
/easy_model_entities summon easy_model_entities_examples:entity/little_explorer
/easy_model_entities summon easy_model_entities_examples:entity/stone_crawler
/easy_model_entities summon easy_model_entities_examples:entity/stone_turtle
/easy_model_entities summon easy_model_entities_examples:entity/custom_strider
/easy_model_entities summon easy_model_entities_examples:entity/coral_drifter
/easy_model_entities summon easy_model_entities_examples:entity/dawn_sparrow
/easy_model_entities summon easy_model_entities_examples:entity/perched_sparrow
/easy_model_entities summon easy_model_entities_examples:entity/skybound_wanderer
/easy_model_entities summon easy_model_entities_examples:entity/dust_skitter
/easy_model_entities summon easy_model_entities_examples:entity/rune_cube
/easy_model_entities summon easy_model_entities_examples:entity/wisp_lantern
/easy_model_entities summon easy_model_entities_examples:entity/disguised_chestling
/easy_model_entities summon easy_model_entities_examples:entity/orientation_test
/easy_model_entities summon easy_model_entities_examples:entity/text_example
```

What each one shows is listed in
[Bundled Examples](Profile-Reference.md#-bundled-examples).

## 🧱 Test Block Entity

### Shrine

```mcfunction
/easy_model_entities place_block easy_model_entities_examples:block_entity/shrine
```

`block_entity/shrine` is a fixed block entity. It stays at the block position instead of moving
through the world. The profile uses `animated_randomly`, so the client can play short idle animation
bursts for the model. The command places the matching host block at your current position.

With an explicit position:

```mcfunction
/easy_model_entities place_block easy_model_entities_examples:block_entity/shrine ~ ~ ~
```

This places the same shrine at the given block position.

## ♻️ Old Demo Objects

Existing old demo entities should be recreated if they still use an old profile ID such as
`example:*` or an old host type. Minecraft stores the entity type in the world, so an old
`static_entity` does not automatically become a moving
`ground_entity`.

If a newly summoned `little_explorer` or `stone_turtle` from the commands above never strolls at
all, that is likely a bug. Keep in mind that `RandomStrollGoal`
does not run constantly, and the Stone Turtle is intentionally slow.
