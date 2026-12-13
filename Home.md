# BOs Easy Model Entities

Easy Model Entities lets you use Blockbench models as Minecraft entities and block entities without
writing a custom renderer, registry setup, or animation pipeline for every common case.

## 🚀 Start Here

- [Pack Usage](User-Guide): for resource pack and data pack authors who do not want to write Java
  code.
- [Demo Commands](Demo): built-in demo entities and the demo block entity.
- [Entities](Entity-Guide): for moving models with entity behavior.
- [Block Entities](Block-Entity-Guide): for fixed models at block positions.
- [Blockbench Plugin](Blockbench-Plugin): export a Blockbench model as a ready data pack and
  resource pack, without writing the profile JSON by hand. New to it? Read the
  [Quick Guide](Blockbench-Plugin-Quick-Guide) or the
  [Detailed Guide](Blockbench-Plugin-Detailed-Guide) with screenshots.
- [Supported Blockbench Features](Supported-Blockbench-Features): what the renderer supports, known
  limitations, and what to check when a model does not show up.
- [Developer Integration](Developer-Guide): for mods that use EME as a render and profile system.
- [Profile Reference](Profile-Reference): fields, presets, animation modes, and file paths.

## 🧭 Entity Or Block Entity?

Use an entity when the model needs to stand as an entity, look at players, stroll on the ground, use
pathfinding goals, or run other entity logic. Entities are flexible, but they cost more runtime
because Minecraft tracks and ticks them like normal entities.

Use a block entity when the model stays at one block position. This is usually the better fit for
decorations, mimics, shrines, machines, statues, displays, and other fixed models. Block entities
are cheaper for those cases, but they do not walk through the world like mobs.

## 📦 Typical Pack Setup

Pack authors put server profiles into the data pack and render profiles, Blockbench models, and
textures into the resource pack. Most fields have preset defaults, so small profiles are enough for
common cases. After that, profiles can be checked, entities can be summoned, and block entities can
be placed with commands.

Mod developers can connect their own entities or block entities to EME by implementing
`EasyModelRenderable` and using the public render delegates. Simple automatic animation modes such
as `automatic` and `random_idle` are available, and Java code can add or replace transforms per
model part.
