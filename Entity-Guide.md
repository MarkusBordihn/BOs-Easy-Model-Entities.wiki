# Entities

Entities are the right choice when your model should behave like a Minecraft entity instead of a
block. The EME host entities cover static models, ground entities that stroll and look at players,
and water and amphibious entities that swim.

## ✅ When To Use

Use an entity for:

- Creatures, companions, enemies, or NPCs.
- Models that should stroll on the ground.
- Models with movement, AI goals, pathfinding, or entity collision.
- Custom mod entities that want to use EME only for rendering.

Do not use an entity just for a fixed decoration. If the model stays at one block position,
a [block entity](Block-Entity-Guide) is usually cheaper.

The preset picks one of these host entities:

- `easy_model_entities:static_entity`: stays in place.
- `easy_model_entities:ground_entity`: walks on the ground and looks at nearby players.
- `easy_model_entities:aquatic_entity`: swims around in water, like a fish.
- `easy_model_entities:amphibious_entity`: walks on land, swims in water and breathes underwater.

Winged, arthropod, cuboid, and floating presets are still in development. They have body types,
render defaults, and some automatic part animation, but no flying, hopping, or floating movement
yet.

## 📁 Pack Structure

Entity server profiles go into the data pack:

```text
data/<namespace>/easy_model_entities/profiles/entity/<id>.json
```

Render profiles, models, and textures go into the resource pack:

```text
assets/<namespace>/easy_model_entities/render_profiles/entity/<id>.json
assets/<namespace>/easy_model_entities/models/<id>.bbmodel
assets/<namespace>/textures/entity/<id>.png
```

A server profile at `profiles/entity/little_explorer.json` is used as:

```text
my_pack:entity/little_explorer
```

The render profile uses the same ID, so it belongs at
`render_profiles/entity/little_explorer.json`. There is no field to point it somewhere else.

## 📄 Example Profile

Small profile with default dimensions, movement, behavior, render settings, model path, texture
path, and animation:

```json
{
  "schema_version": "0.2.0",
  "model_type": "entity",
  "preset_type": "humanoid_wandering"
}
```

```json
{
  "preset_type": "humanoid_wandering"
}
```

This expects:

```text
assets/my_pack/easy_model_entities/models/little_explorer.bbmodel
assets/my_pack/textures/entity/little_explorer.png
```

Add explicit fields only when you need to override the generated defaults.

Data pack server profile:

```json
{
  "schema_version": "0.2.0",
  "model_type": "entity",
  "preset_type": "humanoid_wandering",
  "version": "little-explorer-v1"
}
```

Resource pack render profile:

```json
{
  "preset_type": "humanoid_wandering",
  "version": "little-explorer-v1",
  "model": "my_pack:easy_model_entities/models/little_explorer",
  "texture": "my_pack:textures/entity/little_explorer.png",
  "animation": {
    "mode": "automatic",
    "walk_speed_multiplier": 0.85
  }
}
```

## 🪄 Summon

```mcfunction
/easy_model_entities summon my_pack:entity/little_explorer
```

## 🎞️ Animation

`automatic` is the best starting point for most entities. EME uses the body type, movement, and
entity state to apply basic idle and walking animation.

Use `none` when a mod controls the model parts itself.

## 🧩 Developer Integration

Custom entity classes implement `EasyModelRenderable`. Use the entity render delegate in the
renderer:

```java
public class MyEntityRenderer extends EntityRenderer<MyEntity> {

  private final EasyModelEntityRenderDelegate<MyEntity> delegate =
    EasyModelEntitiesClientApi.createRenderDelegate();

  @Override
  public void render(
    MyEntity entity,
    float entityYaw,
    float partialTick,
    PoseStack poseStack,
    MultiBufferSource buffer,
    int packedLight) {
    this.delegate.render(entity, entityYaw, partialTick, poseStack, buffer, packedLight);
    super.render(entity, entityYaw, partialTick, poseStack, buffer, packedLight);
  }

  @Override
  public ResourceLocation getTextureLocation(MyEntity entity) {
    return this.delegate.getTextureLocation(entity);
  }
}
```

For custom part animation, pass an animator with
`EasyModelEntityRenderOptions`:

```java
EasyModelEntityRenderOptions options =
  EasyModelEntityRenderOptions.DEFAULT
    .withPartAnimator(animator)
    .withPartAnimationMode(EasyModelPartAnimationMode.ADD);

this.delegate.render(entity, entityYaw, partialTick, poseStack, buffer, packedLight, options);
```

`ADD` keeps the automatic EME transform and adds your transform. `REPLACE` replaces the automatic
transform for the part. See "Custom Part Animation" on the [Developer Integration](Developer-Guide)
page.

Read the public part structure when needed:

```java
List<EasyModelPartDefinition> roots = this.delegate.rootModelParts(entity);
List<EasyModelPartDefinition> parts = this.delegate.modelParts(entity);
```
