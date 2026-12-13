# Blockbench Plugin: Quick Guide

From an example model to a working pack in a few minutes. For every step in detail, see the
[Detailed Guide](Blockbench-Plugin-Detailed-Guide). All dialogs and fields are listed in the
[Blockbench Plugin](Blockbench-Plugin) reference.

You need [Blockbench](https://www.blockbench.net/) 5.0 or newer, and Easy Model Entities 2.7.0 or
newer in Minecraft.

## 1. 📥 Install the plugin

Open *File > Plugins...*, search for `Easy Model`, select **Easy Model Entities** and click
**Install**.

![The plugin in the Blockbench plugin list](images/blockbench-plugin/quick-00-install-plugin.png)

## 2. 🆕 Create an Easy Model Entity project

On the start screen, pick **Easy Model Entity** under *Minecraft* and click **Create New Model**.
*File > New > Easy Model Entity* does the same.

![Easy Model Entity on the Blockbench start screen](images/blockbench-plugin/quick-01-new-easy-model-entity.png)

## 3. 🧩 Open an example

The project dialog has an **Examples** button at the bottom left. Use it to start from one of the
mod's example models instead of an empty project.

![Examples button in the project dialog](images/blockbench-plugin/quick-02-project-dialog.png)

The examples are sorted by body type. Each one shows a preview, its preset and its animations.
Select one and click **Load Example**, or double-click it.

![The example dialog](images/blockbench-plugin/quick-03-examples.png)

The example opens as a new project. Its group names, animations and texture already fit the preset,
so you can change it step by step and keep a working model.

![An opened example in the four-panel view](images/blockbench-plugin/quick-04-example-opened.png)

> The examples are licensed under CC BY 4.0. If you publish an example unchanged or only slightly
> changed, credit it, for example "Acorn Trotter model by Markus Bordihn (Easy Model Entities)".
> Models you have clearly made your own need no credit.

## 4. ✏️ Make it your own

Rename the project, change cubes and colors, paint the texture, adjust the animations. Keep the
group names of the required body parts, such as `head`, `body` or `front_left_leg`, because the mod
moves them by name. The [Detailed Guide](Blockbench-Plugin-Detailed-Guide) explains the model, the
texture and the animations.

## 5. 📤 Export

Open *File > Export > Export Easy Model Entity*.

![Export Easy Model Entity in the File menu](images/blockbench-plugin/quick-05-export-menu.png)

Check the preset, set your **Namespace** (your pack or mod name in lowercase) and the **Profile
ID**, pick the **Minecraft Version** and click **Confirm**.

![The export dialog](images/blockbench-plugin/quick-06-export-dialog.png)

The complete export saves one ZIP with a data pack, a resource pack and a `README.md`.

## 6. 🎮 Use it in Minecraft

1. Put `<profile_id>_datapack.zip` into the `datapacks` folder of your world.
2. Put `<profile_id>_resourcepack.zip` into `resourcepacks` and enable it in the game.
3. Run `/reload`, then `/easy_model_entities validate_profiles`.
4. Get the spawn item, for example with
   `/easy_model_entities give @p my_pack:entity/acorn_trotter`. Block entities use
   `block_entity/` instead of `entity/`. The [Pack Usage](User-Guide) page shows how to summon and
   place models with commands.

Install both packs from the same export. If they come from different exports, the game shows the
placeholder model instead.
