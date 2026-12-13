# Blockbench Plugin: Detailed Guide

This guide builds a model step by step: project, body parts, texture, animations and export. The
short version is the [Quick Guide](Blockbench-Plugin-Quick-Guide). Every field and check is listed
in the [Blockbench Plugin](Blockbench-Plugin) reference.

## 🧰 Before You Start

- [Blockbench](https://www.blockbench.net/) 5.0 or newer with the **Easy Model Entities** plugin
  (*File > Plugins...*, search for `Easy Model`).
- Easy Model Entities 2.7.0 or newer in Minecraft, on the server as well in multiplayer.
- Tip: switch the viewport to the four-panel view (*View > Split Screen > Quad*). Top, front and
  side view show at a glance whether parts line up.

## 🆕 1. Start a Project

Create the project with *File > New > Easy Model Entity*, or pick **Easy Model Entity** on the start
screen. The project dialog asks for a file name and the UV mode. **Box UV** fits most entity models.

To start from a working model instead, click **Examples** in the project dialog, see
[Quick Guide, step 3](Blockbench-Plugin-Quick-Guide#3--open-an-example). An example is the fastest
way to learn which names and animations a body type needs.

The built-in **Modded Entity** format works as well. Block and item formats are not supported.

## 🦴 2. Build the Body

The mod moves your model by its **group names**. Each body type needs a few groups with fixed names,
for example a quadruped needs `head`, `body` and four legs:

![Required groups of a quadruped in the outliner](images/blockbench-plugin/detail-01-bones-quad-view.png)

1. Add a group with the folder button in the outliner and name it, for example `body`.
2. Add cubes into the group. A group can hold several cubes and other groups.
3. Set the group's **pivot point** where the part bends: the shoulder for an arm, the neck for the
   head, the hip for a leg. Animations rotate around this point.
4. Nest parts that move together. A head inside `body` follows the body when it turns.

| Body type                     | Required groups                                                         |
|-------------------------------|-------------------------------------------------------------------------|
| Biped                         | `head`, `body`, `left_arm`, `right_arm`, `left_leg`, `right_leg`        |
| Quadruped                     | `head`, `body`, `front_left_leg`, `front_right_leg`, `back_left_leg`, `back_right_leg` |
| Winged                        | `head`, `body`, `left_wing`, `right_wing`                               |
| Winged humanoid               | `head`, `body`, `left_arm`, `right_arm`, `left_wing`, `right_wing`      |
| Arthropod                     | `head`, `body` and eight legs, see the [reference](Blockbench-Plugin#-required-bones) |
| Aquatic, amphibious, cuboid, floating | `body`                                                          |
| Static                        | none                                                                    |

Extra groups such as `tail`, `cap` or `lid` are fine. A `root` group around everything is optional.
The front of the model points to **north**, the top of the top view.

## 🎨 3. Texture: UV Template and Painting

The fastest way to a texture is a template: Blockbench lays out every face on a new texture and gives
each cube its own color, so you can see which pixel belongs to which face.

1. Click *Create Texture* (second button in the **Textures** panel).
2. Enter a name, keep **Texture Template** selected and click **Confirm**.

![Create Texture with Texture Template](images/blockbench-plugin/detail-02-create-texture-template.png)

The model now has a colored template texture, and the UV editor on the left shows where each face
lies on it. Select a cube to see its faces in the UV editor.

![Template texture on the model, UV map on the left](images/blockbench-plugin/detail-03-template-texture.png)

Then turn the template into a real texture:

- Paint directly on the model or in the UV editor in the **Paint** tab, or
- save the texture (save icon in the Textures panel) and right-click it, *Edit Externally*, to paint
  it in your image editor; Blockbench reloads it when you save there. Right-click it and choose
  *Change File* to swap in a finished PNG.

### Switch between texture and UV preview

The viewport can show the texture or a UV test pattern. Open the view mode menu (image icon in the
viewport header) and choose **Textured** or **UV Preview**.

![View mode menu with UV Preview](images/blockbench-plugin/detail-04-view-mode-menu.png)

| Textured                                                              | UV Preview                                                                 |
|-----------------------------------------------------------------------|----------------------------------------------------------------------------|
| ![Textured view](images/blockbench-plugin/detail-05-view-textured.png) | ![UV preview](images/blockbench-plugin/detail-06-view-uv-preview.png) |

In **UV Preview**, every pixel of the texture is one checker square. Stretched or squashed squares
show faces whose UV size does not match the cube, and arrows that point the wrong way show mirrored
or rotated faces. Switch back to **Textured** when you are done.

Textures without a namespace are packed into your resource pack on export. Vanilla `minecraft:`
textures are only referenced, see [Textures](Blockbench-Plugin#-textures).

## 🎬 4. Animations

Switch to the **Animate** tab. Animations with a standard name play on their own:

| Clip                           | Plays                                 |
|--------------------------------|---------------------------------------|
| `idle`                         | standing still                        |
| `walk`, `swim`, `fly`          | moving on the ground, in water, in the air |
| `attack`, `hurt`, `death`      | attacking, after a hit, dying         |
| `sit`, `shoulder`              | riding, sitting on a player's shoulder |

![Animate tab with the walk clip](images/blockbench-plugin/detail-07-animate-clips.png)

- Numbered clips such as `idle_2` are variants; the mod picks a different one each cycle.
- Other names only play through the `animation play` command or the API. The plugin warns about
  them, so a typo such as `wlak` does not go unnoticed.
- Rotation, position and scale keyframes are supported. Molang expressions are not.
- A missing standard clip falls back to a procedural motion for the body type.

### Inherit animations

Models in the Easy Model Entity format with the same group names can share animations. Save both
models, open the child, then choose *Animation > Inherit Animations...* and pick the parent file.
The parent's animations are copied into the child and saved with it. When the parent changes, the
child offers a sync the next time you open it. Details are in the
[reference](Blockbench-Plugin#-inherited-animations).

![Inherit Animations in the Animation menu](images/blockbench-plugin/detail-08-inherit-animations-menu.png)

## 📤 5. Export

Open *File > Export > Export Easy Model Entity*.

| Field             | What to enter                                                           |
|-------------------|-------------------------------------------------------------------------|
| Export Type       | **Complete** for the first export, see the table below                  |
| Type              | **Entity** for mobs, **Block Entity** for models placed at a block      |
| Preset            | suggested from your group names; it sets body type, movement and AI     |
| Namespace         | your pack or mod name, lowercase, for example `my_pack`                 |
| Profile ID        | taken from the project name, for example `frost_fox`                    |
| Minecraft Version | the version your world runs                                             |

| Export type                     | Use it                                              |
|---------------------------------|-----------------------------------------------------|
| Complete: Data Pack + Resource Pack | first export, or when the model and the entity data changed |
| Update: Resource Pack only      | after changing the model, texture or animations     |
| Update: Data Pack only          | after changing size, movement or other entity data  |
| Standalone: write into mod project | loose files into a mod's `src/main/resources`    |
| Model only: mod integration     | render files for a mod with its own entity classes  |

### Advanced settings

Two plugin settings under *File > Preferences > Settings* (search for `Easy Model`) are off by
default:

![Plugin settings](images/blockbench-plugin/detail-09-plugin-settings.png)

- **Show advanced customization** adds **Customize settings** to the export dialog. It opens extra
  sections for host, dimensions, movement, behavior, attributes, rendering, animation and shoulder.
- **Show experimental presets** adds the custom preset and presets that are still in development.

![Export dialog with Customize settings](images/blockbench-plugin/detail-10-export-customize.png)

### When the export is blocked

The plugin checks the model before it writes anything. Errors block the export; warnings do not.
The red counter in the status bar at the bottom right opens the list. Here the preset expects a
biped, but the model has four legs:

![Missing groups for the chosen preset](images/blockbench-plugin/detail-11-blocked-missing-bones.png)

Fix it by choosing the matching preset or by adding and renaming the groups. Cubes outside of any
group block the export too; the dialog then offers **Wrap in root bone**.

## 🎮 6. Test in Minecraft

1. Put the data pack into the world's `datapacks` folder and the resource pack into
   `resourcepacks`, then enable the resource pack.
2. Run `/reload` and `/easy_model_entities validate_profiles`.
3. Spawn it: `/easy_model_entities summon my_pack:entity/frost_fox`, or for a block entity
   `/easy_model_entities place_block my_pack:block_entity/<id>`.

After a change, export again with the matching update type and run `/reload`. Changes to the
resource pack also need a resource reload (`F3` + `T`).

## 🩺 Troubleshooting

| Problem                          | Check                                                              |
|----------------------------------|--------------------------------------------------------------------|
| Pink box or placeholder model    | Both packs from the same export? Required groups present?          |
| Model faces the wrong way        | The front must point north, see [Build the Body](#-2-build-the-body) |
| A part rotates around the wrong spot | Move the group's pivot point to the joint                      |
| An animation never plays         | Standard clip name? Not `static` body type or `animation.mode: none`? |
| Texture looks scrambled          | Check the faces in **UV Preview**                                  |

More checks are on the [Supported Blockbench Features](Supported-Blockbench-Features) page.
