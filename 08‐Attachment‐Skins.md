# Attachment Skins

Scopes, grips, muzzles and the rest of TACZ's attachments can be reskinned the same way weapons can. A skin can change the attachment's texture, its inventory icon, and its 3D model, and it shows up wherever that attachment is drawn: in the inventory, in your hand, and mounted on a gun.

If you have already read [Making a Skin Pack](02-Making-a-Skin-Pack), you know almost all of this. Attachment skins use the same pack layout, the same fields, the same rarities, the same ownership and unlock rules, and the same art paths. There is exactly one thing to change.

## The one difference

Where a weapon skin file says `base_gun`, an attachment skin file says `base_attachment`:

```json
{
  "base_attachment": "tacz:scope_1873_6x",
  "skins": [
    {
      "id": "scope_1873_6x_brass",
      "name": "Brass",
      "label_color": "0xC9A227",
      "rarity": "rare",
      "collection": "Ember Works",
      "description": "Turned brass housing, smoked glass.",
      "locked_text": "Fuse two uncommon skins"
    }
  ]
}
```

Everything else in the file behaves exactly as documented for weapons: `id`, `name`, `label_color`, `rarity`, `collection`, `description`, `is_new`, `locked_text`, `unlocked` and `weight` all mean the same things and have the same defaults. See the [schema table](02-Making-a-Skin-Pack#schema) for the full list.

A file uses one or the other. Setting both `base_gun` and `base_attachment` in the same file is an error, and the file is skipped with a line in the log.

## Finding the attachment ID

`base_attachment` is the attachment's registered ID, namespace included. It is the same value TACZ writes into the item, which you can see on any attachment item:

```
tacz:attachment[custom_data={AttachmentId:"tacz:scope_1873_6x"}]
```

In a gun pack, it is the file name of the entry under `data/<namespace>/index/attachments/`. So `data/tacz/index/attachments/scope_1873_6x.json` gives you `tacz:scope_1873_6x`. Copy it verbatim rather than guessing, the same as with `base_gun`.

## Adding the art

Art paths follow the weapon rules with the attachment ID standing in for the gun ID. Using `scope_1873_6x_brass` from above:

| What | Path |
|---|---|
| Texture (UV) | `assets/mcpskins/textures/skins/tacz/scope_1873_6x/scope_1873_6x_brass.png` |
| Inventory icon | `assets/mcpskins/textures/skins/tacz/scope_1873_6x/scope_1873_6x_brass_icon.png` |
| 3D model | `assets/tacz/geo_models/attachment/scope_1873_6x_geo__skin_scope_1873_6x_brass.json` |
| Distance model texture | `assets/mcpskins/textures/skins/tacz/scope_1873_6x/scope_1873_6x_brass_lod.png` |

Every one of them is optional. A skin with only a texture is a plain repaint, which is the common case.

### Texture

Same rule as a weapon: `textures/skins/<attachment id with : turned into />/<skin id>.png`. It replaces the attachment's UV texture, so it has to match the layout of the base attachment's own texture. The quickest way to start is to copy the gun pack's `assets/<namespace>/textures/attachment/uv/<name>.png` and paint over it.

### Inventory icon

The `_icon.png` file replaces the flat sprite TACZ draws for the attachment in inventory slots. This is a separate image from the UV texture, and the base version lives at `assets/<namespace>/textures/attachment/slot/<name>.png` in the gun pack. Without this file, a reskinned attachment keeps the stock icon, which reads as a bug to players, so it is worth shipping even for a simple repaint.

### 3D model

The model path is built from the base attachment's own model location, which you find in the gun pack at `assets/<namespace>/display/attachments/<name>_display.json`:

```json
{
  "slot": "tacz:attachment/slot/scope_1873_6x",
  "model": "tacz:attachment/scope_1873_6x_geo",
  "texture": "tacz:attachment/uv/scope_1873_6x"
}
```

Take the `model` value, `tacz:attachment/scope_1873_6x_geo`, and append `__skin_<skin id>`. The namespace becomes the folder under `assets/`, and the rest becomes the path under `geo_models/`:

```
assets/tacz/geo_models/attachment/scope_1873_6x_geo__skin_scope_1873_6x_brass.json
```

The file is an ordinary Bedrock geometry JSON. The reliable way to author one is to copy the base attachment's model and edit it, which keeps the bone names and UV regions consistent with the texture. A model that fails to load falls back to the base attachment's shape rather than breaking anything.

The same `__skin_` rule applies to the distance model, using the `lod.model` value from the display file instead.

## Where attachment skins show up

**In the world.** The skin renders on the attachment item in your inventory, in your hand, dropped on the ground, and mounted on a gun, including in TACZ's refit screen.

**In the Armory.** Attachments appear in the Armory's arsenal list, in their own section below the weapons, and behave like any other entry: a 3D preview, rarity, collection, unlock hint, filters and sorting all work. Open it with **K** or `/mcpskins armory`.

**Not in the refit carousel.** The carousel embedded in TACZ's refit screen only ever operates on the gun in your hands, so it does not list attachment skins. Use the Armory for those.

To equip an attachment skin, hold the attachment (main hand or offhand), open the Armory, pick the skin and press Equip. That is the same rule weapons follow: the server applies a skin to the item you are actually holding.

## Ownership works identically

Attachment skins live in the same unlock space as weapon skins. `/mcpskins give skin`, `/mcpskins give item`, `/mcpskins take skin`, the fusion system, rarity tiers, `locked_text` and `"unlocked": true` starter skins all behave exactly as described in [Commands & Unlocking](04-Commands-and-Unlocking).

That also means the ID uniqueness rule still applies, and it now spans both kinds of skin. An attachment skin cannot share an ID with a weapon skin. Naming skins `<base item>_<skin name>` keeps you clear of this.

## Things worth knowing

- **One file per attachment.** As with weapons, two files declaring the same `base_attachment` do not merge, the last one loaded wins. Merge the `skins` arrays by hand instead.
- **Guns and attachments are separate ID spaces in TACZ**, so a gun and an attachment can in principle share an ID. If that ever happens, MCPSkins keeps whichever file loaded last and logs a warning naming the ID.
- **Scope behaviour is preserved.** A replacement model keeps the base attachment's scope and sight flags, so a reskinned scope still aims and zooms like the original.
- **Shader PBR works here too.** An attachment texture takes `_n` and `_s` maps exactly as a weapon's does, see [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides#shader-pbr-normal-and-specular-maps).
- **Textures can animate.** An attachment's UV texture and its inventory icon both take a `.png.mcmeta` animation, exactly as a weapon's do, see [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides#animated-textures).
- **Translations work the same.** Attachment skin names, descriptions and collections translate through `skin_lang` exactly as weapon skins do, see [Translating a Skin Pack](09-Translating-a-Skin-Pack).
- **No HUD overrides.** The `_hud.png` and `_hud_empty.png` files documented for weapons in [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides) do not apply here, attachments have no HUD icon.
- **The Armory preview sizes itself.** Attachment models are authored around their mounting point rather than their middle, and they range from a tiny grip to a long scope, so the preview measures the model and both centres and scales it to the panel. Scope reticles and laser beams are ignored while measuring, since TACZ builds those as planes a hundred units away from the optic and they would otherwise decide the framing. Drag to turn and scroll to zoom still work on top of that.

## A complete minimal example

```
my_pack/
├── data/
│   └── mypack/
│       └── skins/
│           └── scope_1873_6x.json
└── assets/
    └── mcpskins/
        └── textures/
            └── skins/
                └── tacz/
                    └── scope_1873_6x/
                        ├── scope_1873_6x_brass.png
                        └── scope_1873_6x_brass_icon.png
```

`scope_1873_6x.json`:

```json
{
  "base_attachment": "tacz:scope_1873_6x",
  "skins": [
    { "id": "scope_1873_6x_brass", "name": "Brass", "label_color": "0xC9A227", "rarity": "rare" }
  ]
}
```

Drop the pack into `mcpskins/`, run `/reload`, then `/mcpskins give skin <player> scope_1873_6x_brass` and open the Armory while holding the scope.