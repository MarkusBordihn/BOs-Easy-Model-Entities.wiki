# Block Entities

Block entities are the right choice for models that stay at a fixed block position. They are often
cheaper than entities for decorations and machines because they do not need mob movement,
pathfinding, or entity tracking.

## ✅ When To Use

Use a block entity for:

- Shrines, statues, decorations, and displays.
- Machines, chests, altars, or mimic-style block models.
- Models that only need occasional idle animation.
- Fixed models that do not walk around or use entity pathfinding.

A block entity cannot walk through the world like a mob. If the model needs real movement or AI, use
an [entity](Entity-Guide).

## ⚖️ Block, Block Entity Or Entity

| Choice            | Cost                       | Use it for                                     |
| ----------------- | -------------------------- | ---------------------------------------------- |
| Plain block model | Lowest, part of the chunk  | Decorations that never animate                 |
| EME block entity  | Low, `static` never ticks  | Fixed models with animations or runtime state  |
| EME entity        | Highest, ticks as a mob    | Movement, AI, free rotation, the shoulder      |

- A plain block model is baked into the chunk mesh, so it costs nothing per frame. It cannot
  animate, and EME does not create it. Exporting a Blockbench model as a plain block is planned for
  the Blockbench plugin.
- An EME block entity with the `static` preset has no ticker. Its texture, opacity, light level and
  animation are saved and synchronized. It turns towards the player once, when it is placed.
- An EME entity runs a full mob tick and is tracked by every nearby player, even when it stands
  still. Use it when the model must move, turn freely or sit on a shoulder.

Both EME choices use the same renderer, so a model costs about the same to draw either way.

## 📁 Pack Structure

Block entity server profiles go into the data pack:

```text
data/<namespace>/easy_model_entities/profiles/block_entity/<id>.json
```

Render profiles, models, and textures go into the resource pack:

```text
assets/<namespace>/easy_model_entities/render_profiles/block_entity/<id>.json
assets/<namespace>/easy_model_entities/models/<model>.bbmodel
assets/<namespace>/textures/block/<texture>.png
```

A server profile at `profiles/block_entity/shrine.json` is used as:

```text
my_pack:block_entity/shrine
```

The render profile uses the same ID, so it belongs at
`render_profiles/block_entity/shrine.json`. There is no field to point it somewhere else.

## 📄 Example Profile

Small shrine or mimic-style profile:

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

This expects the model at:

```text
assets/my_pack/easy_model_entities/models/shrine.bbmodel
```

Add `dimensions` and `rendering` only when the default 1-block bounds do not fit the model.

Data pack server profile:

```json
{
  "schema_version": "0.2.0",
  "model_type": "block_entity",
  "preset_type": "animated_randomly",
  "version": "shrine-v1",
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
  "version": "shrine-v1",
  "model": "my_pack:easy_model_entities/models/shrine",
  "texture": "my_pack:textures/block/shrine.png",
  "animation": {
    "mode": "random_idle"
  }
}
```

## 🪄 Place

```mcfunction
/easy_model_entities place_block my_pack:block_entity/shrine
```

With an explicit position:

```mcfunction
/easy_model_entities place_block my_pack:block_entity/shrine ~ ~ ~
```

The model faces the player who places it, with the spawn item or the command. It keeps that
direction afterwards and never turns again. Run from the console or a command block, the command
places it facing south; `execute as <player> rotated as @s run …` uses the direction of that
player.

## 🎞️ Random Idle

Use `animated_randomly` in the server profile for EME host block entities. The client plays short
animation bursts and rests between them, which is useful for shrines, mimics, and small decoration
movement.

For render-only integrations, such as your own block entity rendered through EME, use `random_idle`
in the render profile.

## 🧩 Developer Integration

Custom block entities implement `EasyModelRenderable`. Use the block entity render delegate in the
renderer:

```java
public class MyBlockEntityRenderer implements BlockEntityRenderer<MyBlockEntity> {

  private final EasyModelBlockEntityRenderDelegate<MyBlockEntity> delegate =
    EasyModelEntitiesClientApi.createBlockEntityRenderDelegate();

  @Override
  public void render(
    MyBlockEntity blockEntity,
    float partialTick,
    PoseStack poseStack,
    MultiBufferSource buffer,
    int packedLight,
    int packedOverlay) {
    EasyModelBlockEntityRenderOptions options =
      EasyModelBlockEntityRenderOptions.DEFAULT.withYawDegrees(180.0f);

    this.delegate.render(blockEntity, partialTick, poseStack, buffer, packedLight, options);
  }
}
```

For custom part animation, pass an animator with
`EasyModelBlockEntityRenderOptions`:

```java
EasyModelBlockEntityRenderOptions options =
  EasyModelBlockEntityRenderOptions.DEFAULT
    .withPartAnimator(animator)
    .withPartAnimationMode(EasyModelPartAnimationMode.ADD);

this.delegate.render(blockEntity, partialTick, poseStack, buffer, packedLight, options);
```

`ADD` keeps the automatic EME transform and adds your transform. `REPLACE` replaces the automatic
transform for the part. See "Custom Part Animation" on the [Developer Integration](Developer-Guide)
page.

Read the public part structure when needed:

```java
List<EasyModelPartDefinition> roots = this.delegate.rootModelParts(blockEntity);
List<EasyModelPartDefinition> parts = this.delegate.modelParts(blockEntity);
```
