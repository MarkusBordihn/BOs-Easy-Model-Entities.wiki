# Developer Integration

This page is for mod developers who want to render their own entities or block entities through Easy
Model Entities. EME handles profile loading, model baking, basic animation, and rendering; your mod
keeps ownership of its gameplay logic.

## 📦 Dependency

Artifacts are split by loader. Use the artifact that matches your Minecraft and EME version.

Common:

```gradle
compileOnly "de.markusbordihn.easymodelentities:easy_model_entities-common-${minecraft_version}:${easy_model_entities_version}"
```

Fabric:

```gradle
modImplementation "de.markusbordihn.easymodelentities:easy_model_entities-fabric-${minecraft_version}:${easy_model_entities_version}"
```

Forge:

```gradle
implementation fg.deobf("de.markusbordihn.easymodelentities:easy_model_entities-forge-${minecraft_version}:${easy_model_entities_version}")
```

The current published version is `1.7.0`. When you cannot bundle the common artifact, integrate the
loader-specific code only against the Forge/Fabric jars and keep your shared/common module free of
any EME references.

## 🔒 API Stability

`EasyModelApiContract.apiVersion()` returns the version of the Java API, which is independent of
`schemaVersion()` (the data pack and resource pack format) and of the mod version. A breaking change
to the API raises its major part, so an integration can check it at runtime:

```java
if (!EasyModelApiContract.apiVersion().startsWith("2.")) {
  // built against a different EME API, disable the integration
}
```

Stable packages are `de.markusbordihn.easymodelentities.api` and its `api.client`, `api.data` and
`api.data.client` subpackages. Every other EME package is internal and can change in any release.

## 🧩 Renderable Objects

Custom entities or block entities implement `EasyModelRenderable`.

```java
public class MyBlockEntity extends BlockEntity implements EasyModelRenderable {

  private static final ResourceLocation PROFILE_ID =
    new ResourceLocation("my_mod", "disguised_chest");

  @Override
  public ResourceLocation getEasyModelProfileId() {
    return PROFILE_ID;
  }
}
```

If the server profile and render profile use the same ID,
`getEasyModelProfileId()` is enough. Override `getEasyModelRenderProfileId()`,
`getEasyModelVersion()`, or `getEasyModelAnimation()` only when the runtime state differs from the
server profile.

## 🧍 Entity Renderer

Use the entity render delegate for custom entity renderers:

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

Pack-side setup and command examples are in [Entities](Entity-Guide).

Current EME host entities only provide static and generic ground behavior. Mods that need swimming,
flying, projectiles, vehicles, or custom AI should keep their own entity class and use EME as the
render/profile layer.

## 🎯 Render Without A Renderable Host

When your object cannot implement `EasyModelRenderable` (for example a foreign entity you do not
own, or a GUI preview), render a profile directly by its ID. The host object is not needed at all:

```java
boolean rendered =
  EasyModelEntitiesClientApi.render(
    profileId, poseStack, buffer, packedLight, yaw,
    EasyModelEntityRenderOptions.DEFAULT);

if (!rendered) {
  // profile not available on this client, draw your own fallback
}
```

`render` returns `false` when neither a server profile nor a client render profile is available for
the ID, so you can fall back cleanly. It resolves the model client-side and therefore also works on
clients connected to a dedicated server, where the datapack profile list is not present.

Pass the host entity to the entity overload to keep the automatic locomotion and idle animation
(limb swing, airborne motion) that EME derives from the entity:

```java
boolean rendered =
  EasyModelEntitiesClientApi.render(
    entity, profileId, poseStack, buffer, packedLight, bodyYaw, partialTick, options);
```

The plain profile-id overload is motion-free and is the right choice for GUI previews; the entity
overload is the right choice for in-world hosts.

## 📏 Overall Scale

`EasyModelEntityRenderOptions` carries an optional uniform scale. Prefer it over scaling the
`PoseStack` yourself so the ground offset stays consistent:

```java
EasyModelEntityRenderOptions options =
  EasyModelEntityRenderOptions.DEFAULT.withScale(2.0f);
```

The default (`null`) leaves the profile's own render scale unchanged. The option scale multiplies it
and stacks with per-part `EasyModelPartTransform` scale.

## 🧱 Block Entity Renderer

Use the block entity render delegate for custom block entity renderers:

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

Pack-side setup and command examples are in [Block Entities](Block-Entity-Guide).

## 🎞️ Random Idle

For EME host block entities, use `animated_randomly` in the server profile:

```json
{
  "schema_version": "0.2.0",
  "model_type": "block_entity",
  "preset_type": "animated_randomly"
}
```

For render-only integrations, use `random_idle` in the render profile:

```json
{
  "preset_type": "static",
  "model": "my_mod:easy_model_entities/models/disguised_chest",
  "texture": "my_mod:textures/block/disguised_chest.png",
  "animation": {
    "mode": "random_idle"
  }
}
```

The block entity delegate schedules the idle animation client-side when
`animation.mode` is `random_idle` and no explicit `animationTicks` override is provided.

## ⚙️ Custom Part Animation

Mods can return transforms per model part. The baked model is unchanged; the transform is applied
only for the current render call.

```java
EasyModelPartAnimator animator =
  context -> {
    if ("crystal".equals(context.partName())) {
      float spin = context.ageInTicks() * 0.04f;
      return new EasyModelPartTransform(0.0f, spin, 0.0f);
    }

    return EasyModelPartTransform.NONE;
  };

EasyModelBlockEntityRenderOptions options =
  EasyModelBlockEntityRenderOptions.DEFAULT.withPartAnimator(animator);

this.delegate.render(blockEntity, partialTick, poseStack, buffer, packedLight, options);
```

The animator receives an `EasyModelPartAnimationContext` with part name, body type, `limbSwing`,
`limbSwingAmount`, `ageInTicks`, and `automaticTransform`. Use `automaticTransform` when your
transform should build on EME's automatic animation.

## ➕ Add Or Replace

`EasyModelPartAnimationMode.ADD` is the default. The animator result is added to the automatic EME
transform.

```java
EasyModelBlockEntityRenderOptions options =
  EasyModelBlockEntityRenderOptions.DEFAULT
    .withPartAnimator(animator)
    .withPartAnimationMode(EasyModelPartAnimationMode.ADD);
```

`EasyModelPartAnimationMode.REPLACE` replaces the automatic transform for that part.
`context.automaticTransform()` is still available if the animator wants to reuse it manually.

```java
EasyModelBlockEntityRenderOptions options =
  EasyModelBlockEntityRenderOptions.DEFAULT
    .withPartAnimator(animator)
    .withPartAnimationMode(EasyModelPartAnimationMode.REPLACE);
```

For entities, use the same animator through `EasyModelEntityRenderOptions`:

```java
EasyModelEntityRenderOptions options =
  EasyModelEntityRenderOptions.DEFAULT
    .withPartAnimator(animator)
    .withPartAnimationMode(EasyModelPartAnimationMode.REPLACE);

this.delegate.render(entity, entityYaw, partialTick, poseStack, buffer, packedLight, options);
```

Set `animation.mode` to `none` in the render profile when EME should not create automatic transforms
at all.

## 🧩 Offset, Scale, And Visibility

`EasyModelPartTransform` carries more than rotation. It also has a per-part offset (additive, in
model/pixel units), scale (multiplicative, `1,1,1` is unchanged), and a visibility flag. An
invisible part hides its whole subtree. Use the helper methods so you never write the full
constructor:

```java
EasyModelPartAnimator animator =
  context ->
    EasyModelPartTransform.NONE
      .withOffset(0.0f, 2.0f, 0.0f)
      .withScale(1.5f)
      .withVisible(!"left_arm".equals(context.partName()));
```

In `ADD` mode offsets add, scales multiply, and visibility is AND-ed with EME's automatic transform;
in `REPLACE` mode the animator transform is used directly.

Host mods that already track per-part pose (for example Easy NPC) map 1:1:

| Host pose data            | `EasyModelPartTransform`          |
|---------------------------|-----------------------------------|
| rotation `x/y/z`          | `xRotation/yRotation/zRotation`   |
| position `x/y/z`          | `offsetX/offsetY/offsetZ` (added) |
| scale `x/y/z`             | `scaleX/scaleY/scaleZ` (multiply) |
| part visibility `boolean` | `visible`                         |

```java
EasyModelPartAnimator animator =
  context -> {
    HostPose pose = lookupHostPose(context.partName());
    return EasyModelPartTransform.NONE
      .withOffset(pose.posX(), pose.posY(), pose.posZ())
      .withScale(pose.scaleX(), pose.scaleY(), pose.scaleZ())
      .withVisible(pose.visible());
  };

EasyModelEntityRenderOptions options =
  EasyModelEntityRenderOptions.DEFAULT
    .withPartAnimator(animator)
    .withPartAnimationMode(EasyModelPartAnimationMode.REPLACE);
```

## 🔎 Reading Model Parts

Renderers can read the public, read-only part structure:

```java
List<EasyModelPartDefinition> roots = this.delegate.rootModelParts(blockEntity);
List<EasyModelPartDefinition> parts = this.delegate.modelParts(blockEntity);
```

Entity delegates expose the same methods for entity models. Each part exposes name, offset,
rotation, and children. Cube and renderer internals stay hidden.

Each part also maps its name to a semantic slot, so hosts do not need their own bone-name table:

```java
ModelPartType slot = part.semanticType();
```

Names follow the canonical `ModelPartType` set (`head`, `body`, `left_arm`,
`right_arm`, `left_leg`, `right_leg`, `front_left_leg`, `back_right_leg`,
`left_wing`, `right_wing`, `tail`, `tail_fin`, ...). Unknown names resolve to
`ModelPartType.UNKNOWN`. Author your models with these bone names for consistent automatic animation
and host mapping.

## 👀 Head Look

By default the renderer reads the look direction from the rendered entity and turns a `head` bone
within the same limits as a vanilla head. Supply your own direction, or keep the head fixed to the
body:

```java
EasyModelEntityRenderOptions looking =
  EasyModelEntityRenderOptions.DEFAULT.withHeadLook(EasyModelHeadLook.of(yaw, pitch));

EasyModelEntityRenderOptions fixed =
  EasyModelEntityRenderOptions.DEFAULT.withHeadLook(EasyModelHeadLook.NONE);
```

Yaw and pitch are in degrees and relative to the body. `EasyModelHeadLook.NONE`
keeps the head fixed; leaving the option unset (`null`) keeps the automatic behavior.

## 🎬 Selecting And Playing Animations

Instead of implementing `getEasyModelAnimation()`, an integration can force a state per render call:

```java
EasyModelEntityRenderOptions options =
  EasyModelEntityRenderOptions.DEFAULT.withAnimation(EasyModelAnimation.ATTACK);
```

`EasyModelAnimation` provides `AUTO`, `IDLE`, `WALK`, `RUN`, `SWIM`, `FLY`, `ATTACK`, `HURT`,
`DEATH`, and `SIT`. Custom Blockbench clips are selected with
`EasyModelAnimation.named("wave")`. Missing standard clips use body-type-aware procedural fallbacks;
a model-defined clip with the same name takes precedence.

For playback that survives across render calls, use the client API:

```java
EasyModelEntitiesClientApi.playAnimation(
  entity,
  EasyModelAnimation.named("wave"));

EasyModelEntitiesClientApi.playAnimation(
  entity,
  EasyModelAnimation.named("wave"),
  EasyModelAnimationPlaybackMode.LOOP,
  EasyModelAnimationTransition.DEFAULT);

EasyModelEntitiesClientApi.playAnimation(
  entity,
  EasyModelAnimation.named("wave"),
  EasyModelAnimationPlayback.DEFAULT
    .withMode(EasyModelAnimationPlaybackMode.REPEAT)
    .withRepeat(3)
    .withDuration(80.0f),
  EasyModelAnimationTransition.DEFAULT);

EasyModelEntitiesClientApi.restartAnimation(entity);
EasyModelEntitiesClientApi.stopAnimation(entity);
```

The two-argument overload plays once, crossfades over 5 ticks, and returns to the host animation.
The same overloads accept a `BlockEntity`. `LOOP` plays until stopped, while `REPEAT` uses a fixed
repeat count. A positive duration in ticks caps every mode. After-current transitions wait for the
next clip boundary and only one waiting request is retained.

A multi-step sequence travels as a single request, so every step boundary is decided on the client
and no follow-up call can arrive late:

```java
EasyModelEntitiesClientApi.playAnimationSequence(
  entity,
  EasyModelAnimationSequence.of(
      EasyModelAnimation.named("wake"),
      EasyModelAnimation.named("ready"))
    .withFallback(EasyModelAnimation.IDLE));
```

A sequence holds up to 16 steps. Every step after the first starts at the clip boundary of its
predecessor, and only the last step may loop. The fallback loops after the last step;
`EasyModelAnimation.AUTO` hands control back to the host animation instead. A plain `playAnimation`
or `stopAnimation` discards the remaining steps.

The same call exists on the server side and sends the sequence to every client tracking the target:

```java
EasyModelEntitiesApi.playAnimationSequence(entity, sequence);
EasyModelBlockEntitiesApi.playAnimationSequence(blockEntity, sequence);
```

Both return `false` when the target is not on a server level.

Operators and command blocks can send equivalent live playback events to clients currently tracking
an entity or block entity:

```mcfunction
/easy_model_entities animation play entity @e[tag=performer] wave
/easy_model_entities animation play entity @e[tag=performer] wave repeat 3 immediate 5 0
/easy_model_entities animation play block ~ ~1 ~ idle loop immediate 5 40
/easy_model_entities animation stop block ~ ~1 ~ after_current 5
/easy_model_entities animation restart entity @e[tag=performer]
/easy_model_entities animation set entity @e[tag=performer] idle
/easy_model_entities animation set entity @e[tag=performer] sit
/easy_model_entities animation play entity @e[tag=performer] random "wave,wave_2,bow"
/easy_model_entities animation play entity @e[tag=performer] sequence "wake,ready" fallback idle
```

Commands require permission level 2. `play`, `stop`, and `restart` are not persisted or replayed to
players who begin tracking later. `animation set` changes the synchronized host fallback state. The
built-in fallback durations are 0.6 seconds for `attack`, 0.5 seconds for `hurt`, and one second for
`death`, movement cycles, and `sit`. Explicit `loop` playback keeps looping movement poses and holds
persistent poses such as `death` and `sit` until stopped.

## 🎨 Swapping Textures

A model can use more than one Blockbench texture, for example a body texture and a separate face
texture. Every one of those textures is a slot and can be replaced at runtime without rebaking the
model:

```java
EasyModelEntityRenderOptions options =
  EasyModelEntityRenderOptions.DEFAULT
    .withTexture("screen", new ResourceLocation("my_pack", "textures/entity/echo/screen_sad.png"));

EasyModelEntityRenderOptions plain = options.withoutTextureOverride();
```

`EasyModelBlockEntityRenderOptions` has the same `withTexture`, `withTextureSetting` and
`withoutTextureOverride`. A slot is addressed by its Blockbench texture name in lower case without
the `.png` ending, by `default` for the first texture, or by `#1` for the texture at that index.

A half-transparent texture needs `EasyModelTextureBlend.TRANSLUCENT`, otherwise partly transparent
pixels are drawn fully opaque or dropped completely:

```java
EasyModelEntityRenderOptions options =
  EasyModelEntityRenderOptions.DEFAULT
    .withTexture("screen", screenOn, EasyModelTextureBlend.TRANSLUCENT)
    .withTextureBlend("visor", EasyModelTextureBlend.TRANSLUCENT);
```

`withTexture(slot, texture)` keeps the blend the slot already has, and `withTextureBlend` changes it
without touching the texture, so a slot renders its own texture translucent.
`EasyModelTextureBlend.CUTOUT` is the default and resets a slot.

`EasyModelTextureBlend.EMISSIVE` draws a slot fullbright, for a screen, a rune or a lantern pane that
should stay visible at night. It still respects the opacity override, but there is no backface-culled
emissive render type, so an emissive slot always draws both sides of a face even when the model is
culled otherwise.

An object that keeps its own state overrides `getEasyModelTextureSetting()` instead, the same way it
overrides `getEasyModelAnimation()`:

```java

@Override
public EasyModelTextureSetting getEasyModelTextureSetting() {
  return EasyModelTextureSetting.of("screen", this.screenTexture);
}
```

`EasyModelTextureSetting` is immutable and carries one `EasyModelTextureSlot` per slot;
`withSlot`, `withoutSlot` and `withoutSlots` return a new setting. It has a codec and
`createTag()`/`fromTag(...)`, so a mod can persist and synchronize it with its own entity. EME's own
host entities and block entities already do that and expose it through the `texture` command.

The server API reads the override that is actually set, which is what `texture get` prints:

```java
EasyModelTextureSetting setting = EasyModelEntitiesApi.getTextureSetting(entity);
```

`EasyModelBlockEntitiesApi.getTextureSetting(blockEntity)` does the same for a block entity. Both
return `EasyModelTextureSetting.EMPTY` for a target without an override.

To build a selection list, ask the client API which slots a model has and which textures sit next to
the slot texture or in a `variants/` subfolder of it:

```java
List<String> slots = EasyModelEntitiesClientApi.listTextureSlots(profileId);
List<ResourceLocation> faces =
  EasyModelEntitiesClientApi.listTextureVariants(profileId, "screen");
```

Options take precedence over `getEasyModelTextureSetting()`. A texture that is missing or larger
than 2048 pixels is ignored and the slot keeps its original texture, and a model that already
renders its missing-texture fallback ignores overrides entirely, so the diagnostic stays visible.
The `render` overloads that take a `VertexConsumer` instead of a `MultiBufferSource` also ignore
overrides, because the caller has already bound a single render type.

## 👻 Opacity, Light Level And Overlay

EME owns the whole render manipulation, so a mod only supplies values and never wraps a
`MultiBufferSource` or a `VertexConsumer` of its own:

```java
EasyModelEntityRenderOptions options =
  EasyModelEntityRenderOptions.DEFAULT
    .withOpacity(0.4f)
    .withLightLevel(15)
    .withOverlay(OverlayTexture.pack(0.6f, true));

EasyModelEntityRenderOptions plain =
  options.withoutOpacityOverride().withoutLightLevelOverride().withoutOverlayOverride();
```

Opacity is `0.0f`–`1.0f`. Below `1.0f` EME switches the model to a translucent render type, because
a cutout render type would drop the alpha; `0.0f` skips the model entirely. The light level is a
block light level of `0`–`15` and acts as a minimum, so a model in brighter light is never darkened.
`withOverlay` is the escape hatch — the hurt and death overlay of a `LivingEntity` is applied
automatically and needs no option.

An object that keeps its own state overrides `getEasyModelOpacity()` and `getEasyModelLightLevel()`
instead, returning `EasyModelDisplaySettings.NO_OPACITY` / `NO_LIGHT_LEVEL` for "no override".

The same values are available on the server API, which is what the `display` command writes:

```java
EasyModelEntitiesApi.setOpacity(entity, 0.4f);
EasyModelEntitiesApi.setLightLevel(entity, 15);

float opacity = EasyModelEntitiesApi.getOpacity(entity);
```

`EasyModelBlockEntitiesApi` has the same four methods for a `BlockEntity`. That state is saved and
synchronized, so it survives a reload and reaches players who join later; the render options stay
the additional per-frame channel that wins over it. A render profile can set `rendering.opacity` as
the default both fall back to.

The `render` overloads that take a `VertexConsumer` instead of a `MultiBufferSource` still apply the
alpha to the vertex color, but cannot switch the render type, so a faded model needs a translucent
render type from the caller there.

## 🖐️ Part Poses And Item Anchors

To attach held items or other objects to an animated bone, register a pose listener. It is called
with the final pose of the requested parts while the model is rendered:

```java
EasyModelPartPoseListener listener =
  new EasyModelPartPoseListener() {

    @Override
    public boolean wantsPart(String partName) {
      return "right_hand".equals(partName);
    }

    @Override
    public void onPartPose(EasyModelPartPose partPose) {
      MyRenderer.this.rightHandPose = partPose;
    }
  };

EasyModelEntityRenderOptions options =
  EasyModelEntityRenderOptions.DEFAULT.withPartPoseListener(listener);
```

`EasyModelPartPose` carries the part name and its accumulated transform, so the item can be drawn in
the same `PoseStack` frame. Restrict `wantsPart` to the bones you actually need; it is called for
every part of every rendered model.

When you only need the resolved anchor bone for an arm, ask the client API. A dedicated
`right_item`/`left_item` bone takes precedence over the `*_hand` and
`*_arm` fallback, and the lookup is cached per profile:

```java
Optional<EasyModelItemAnchor> anchor =
  EasyModelEntitiesClientApi.getItemAnchor(profileId, HumanoidArm.RIGHT);
```

The anchor is resolved in this order, so a model without arms still gets one:

| Order | Bone | Anchor point |
| --- | --- | --- |
| 1 | `right_item` / `left_item` | bone origin |
| 2 | `right_hand` / `left_hand` | lower end of the bone |
| 3 | `right_arm` / `left_arm` | lower end of the bone |
| 4 | `head`, otherwise `body` | front, vertically centered |
| 5 | — | no anchor |

Steps 4 and 5 are new in 2.4.0. A `biped` or `winged_humanoid` model always has arms and is therefore
never affected; a `quadruped`, `aquatic` or `static` model that previously had no anchor now carries
the item in front of its head or body.

### Hand Items

EME can draw the held items itself, anchored to the resolved bone and animated with the model:

```java
EasyModelEntityRenderOptions options =
  EasyModelEntityRenderOptions.DEFAULT.withHandItems(livingEntity);
```

This is opt-in — without `withHandItems(...)` nothing is drawn, so a mod that already renders the
items in its own layer keeps doing that. `opacity`, `lightLevel` and the overlay apply to the item as
well. Pass `EasyModelHandItems` directly to draw items without a holding entity, or
`withoutHandItems()` to turn it off again.

## 🧱 Block Entity Options

`EasyModelBlockEntityRenderOptions` supports the same building blocks as the entity options — yaw,
uniform scale, animation ticks, part animator and mode, pose listener, texture override, and a
forced animation:

```java
EasyModelBlockEntityRenderOptions options =
  EasyModelBlockEntityRenderOptions.DEFAULT
    .withYawDegrees(180.0f)
    .withScale(0.75f)
    .withPartPoseListener(listener)
    .withAnimation(EasyModelAnimation.IDLE);
```

## 📐 Client Metadata

Client-side model metadata resolves through render profiles, so it is available even when the
datapack profile list is not (dedicated-server clients):

```java
Optional<EasyModelBounds> bounds = EasyModelEntitiesClientApi.getModelBounds(profileId);
Optional<EasyModelBounds> displayed = EasyModelEntitiesClientApi.getDisplayedBounds(profileId);
Optional<EasyModelBodyType> bodyType = EasyModelEntitiesClientApi.getBodyType(profileId);
List<EasyModelAnimationInfo> animations = EasyModelEntitiesClientApi.listAnimations(profileId);
Optional<EasyModelAnimationInfo> wave =
  EasyModelEntitiesClientApi.getAnimationInfo(profileId, "wave");
List<String> idleVariants = EasyModelEntitiesClientApi.listAnimationVariants(profileId, "idle");
```

`getModelBounds` returns the raw baked width/height/depth; `getDisplayedBounds`
returns the same bounds already multiplied by the profile's render scale, which is what a preview
needs to fit the model uniformly. `getBodyType` returns the body type used for automatic animation
and part mapping. Animation info contains duration in seconds and ticks, loop behavior, Blockbench
FPS and derived frame count, keyframe count, animated bone count, and whether the clip has a
standard automatic name. `EasyModelAnimationInfo.type()` derives `STANDARD` or `CUSTOM` directly
from the clip name, so callers cannot provide a conflicting classification; a numbered variant is
classified like its base clip, so `idle_2` is `STANDARD`. `EasyModelAnimationInfo.baseName()` and
`isVariant()` expose that relation, and `listAnimationVariants` returns every clip of a group in
playback order.

To build a selection or preview list on a client connected to a dedicated server, where the datapack
profile list is empty, list the render profiles instead:

```java
List<ResourceLocation> ids = EasyModelEntitiesClientApi.listRenderableProfileIds();
List<ResourceLocation> entities =
  EasyModelEntitiesClientApi.listRenderableEntityProfileIds();
```

## 🧰 Server API

Server-side helpers:

```java
boolean known = EasyModelEntitiesApi.hasProfile(profileId);
Optional<EasyModelProfileInfo> profile = EasyModelEntitiesApi.getProfileInfo(profileId);
Optional<Entity> entity = EasyModelEntitiesApi.createEntity(level, profileId, position);

Optional<ResourceLocation> currentProfile = EasyModelBlockEntitiesApi.getProfileId(blockEntity);
boolean changed = EasyModelBlockEntitiesApi.setProfileId(blockEntity, profileId);
```

`EasyModelProfileInfo` exposes the stable profile ID, model and body types, entity dimensions, and
standing eye height without exposing EME's internal profile representation.

To discover available profiles, for example to build a selection or preview list, use the read-only
catalog helpers. They return only active profiles:

```java
List<EasyModelProfileInfo> all = EasyModelEntitiesApi.listProfileInfos();
List<EasyModelProfileInfo> quadrupeds =
  EasyModelEntitiesApi.listProfileInfos(EasyModelBodyType.QUADRUPED);
List<ResourceLocation> ids = EasyModelEntitiesApi.listProfileIds();
```

A mod can then keep its own entity, store the chosen profile ID, and render it through
`EasyModelRenderable` plus the render delegate.

`listProfileInfos`/`listProfileIds`/`getProfileInfo` read datapack (server) profiles. They are
populated on the server and, in single-player, on the integrated client. On a client connected to a
**dedicated server** they are empty, because datapack profiles are not shipped to clients. If you
need a selection list on such clients, sync it yourself (for example through your menu/screen data)
the same way Easy NPC does. Rendering and client metadata (`render`,
`getModelBounds`, `getBodyType`) do not need this list and work from render profiles.

For custom entities and block entities, `EasyModelRenderable` plus the render delegate is usually
the only integration needed.

`external_owner` and several non-ground presets are currently WIP from a host behavior perspective.
They are useful for schemas, render defaults, and mod-owned integrations, but should not be
documented as complete built-in mob behavior yet.
