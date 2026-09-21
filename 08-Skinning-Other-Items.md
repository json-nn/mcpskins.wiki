# Skinning attachments and other addons

MCPSkins is not limited to guns. TACZ attachments work, and so do items from other TACZ addons. They all use the same pack layout, the same schema, the same rarities and the same ownership rules as a weapon skin. Only one thing changes: the key that names the base item.

| Family | Key | Provided by | Example |
|---|---|---|---|
| Gun | `base_gun` | TACZ | `tacz:ak47` |
| Attachment | `base_attachment` | TACZ | `tacz:scope_1873_6x` |
| Melee weapon | `base_melee` | LesRaisins Tactical Equipments | `lrtactical:karambit` |
| Throwable | `base_throwable` | LesRaisins Tactical Equipments | `lrtactical:flash_grenade` |
| Consumable | `base_consumable` | LesRaisins Tactical Equipments | `lrtactical:surv12` |

A file names exactly one. Setting two is an error and the file is skipped with a line in the log.

If the mod providing a family is not installed, its skins are hidden rather than shown broken. See [Some of my skins vanished](07-Troubleshooting-and-Internals#some-of-my-skins-vanished-and-the-log-says-they-are-hidden).

```json
{
  "base_attachment": "tacz:scope_1873_6x",
  "skins": [
    {
      "id": "scope_1873_6x_brass",
      "name": "Brass",
      "label_color": "0xC9A227",
      "rarity": "rare",
      "collection": "Ember Works"
    }
  ]
}
```

Every other field means what it means for weapons. See the [schema table](02-Making-a-Skin-Pack#schema).

## Finding the base ID

The ID is whatever the mod writes into the item, namespace included. Hold one and look:

```
tacz:attachment[custom_data={AttachmentId:"tacz:scope_1873_6x"}]
lrtactical:melee[custom_data={MeleeWeaponId:"lrtactical:karambit"}]
```

In a TACZ gun pack it is also the file name under `data/<namespace>/index/attachments/`. Copy it verbatim rather than guessing: a typo does not error, the skins just never appear.

## Art paths

Same rule as weapons, with the base ID standing in for the gun ID: the colon becomes a slash.

| What | Path |
|---|---|
| Texture (UV) | `assets/mcpskins/textures/skins/tacz/scope_1873_6x/scope_1873_6x_brass.png` |
| Inventory icon | `assets/mcpskins/textures/skins/tacz/scope_1873_6x/scope_1873_6x_brass_icon.png` |
| 3D model (TACZ only) | `assets/tacz/geo_models/attachment/scope_1873_6x_geo__skin_scope_1873_6x_brass.json` |
| Distance texture (TACZ only) | `assets/mcpskins/textures/skins/tacz/scope_1873_6x/scope_1873_6x_brass_lod.png` |

All optional. A texture alone is a plain repaint, which is the common case.

The fastest way to get the UV layout right is to copy the base item's own texture and paint over it. In a TACZ gun pack those are `textures/attachment/uv/<name>.png` and `textures/attachment/slot/<name>.png`; in LesRaisins they are `textures/<family>/<item>_uv.png` and `textures/<family>/slot/<item>.png`, both inside the mod jar.

Ship the `_icon.png` even for a simple repaint. Without it a reskinned item keeps its stock inventory sprite, which reads as a bug.

### 3D models, TACZ only

The model path comes from the base item's own model location, found in the gun pack at `display/attachments/<name>_display.json`. Take its `model` value and append `__skin_<skin id>`, so `tacz:attachment/scope_1873_6x_geo` becomes:

```
assets/tacz/geo_models/attachment/scope_1873_6x_geo__skin_scope_1873_6x_brass.json
```

Copy the base model and edit it, which keeps bone names and UV regions consistent. A model that fails to load falls back to the base shape. The same `__skin_` rule applies to the distance model using the display file's `lod.model` value.

Geometry replacement goes through TACZ's model registry, so it does not work for other addons. Their skins are texture and icon only, and a geo-model file next to one has no effect.

## Where these skins appear

Everywhere the item is drawn: inventory, in hand, dropped, and mounted on a gun including TACZ's refit screen.

They also appear in the Armory, in their own section below the weapons, with the usual preview, rarity, collection, filters and sorting. To equip one, hold the item, open the Armory with **K**, pick a skin and press Equip. The server applies a skin to the item you are actually holding.

They do **not** appear in the refit carousel, which only ever operates on the gun in your hands.

The Armory's 3D podium measures each model and scales it to fit, since attachments are authored around their mounting point rather than their middle and range from a tiny grip to a long scope. Scope reticles and laser beams are ignored while measuring, because TACZ builds those as planes a hundred units from the optic and they would otherwise decide the framing. Items from other addons use a different model format, so expect a flat icon there rather than a turnable model.

## Ownership and everything else

Identical to weapons. `/mcpskins give skin`, unlock items, fusing, rarity tiers, `locked_text` and `"unlocked": true` starter skins all behave as described in [Commands & Unlocking](04-Commands-and-Unlocking).

Skin IDs share one namespace across every family, so an attachment skin cannot reuse a weapon skin's ID. Naming them `<base item>_<skin name>` keeps you clear of it.

A few smaller points:

- One file per base item. Two files declaring the same base do not merge, the last loaded wins. Merge the `skins` arrays by hand.
- A replacement model keeps the base attachment's scope and sight flags, so a reskinned scope still aims and zooms.
- Shader PBR maps and `.png.mcmeta` animation both work here, see [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides).
- Translations work here, see [Translating a pack](02-Making-a-Skin-Pack#translating-a-pack).
- No HUD overrides. `_hud.png` and `_hud_empty.png` are weapon-only; nothing else has a HUD icon.

## Supporting a further addon

Every mod in this family stores identity the same way: one registered container item, with the real ID in a `custom_data` tag. Adding another means four small changes in the mod, not a rewrite:

1. An entry in `SkinnableItemType` naming its container item, its tag, and the key skin files will use.
2. A value appended to the `SkinTarget` enum, since it travels over the network as a byte ordinal.
3. An availability check, so skins for items it does not provide stay hidden.
4. A mixin on its display lookup, matching `LrTacticalAPIMixin`.

The mixin targets the class by name rather than importing it, which is what lets the addon stay optional without shipping its jar as a build dependency.

## Minimal example

```
my_pack/
├── data/mypack/skins/scope_1873_6x.json
└── assets/mcpskins/textures/skins/tacz/scope_1873_6x/
    ├── scope_1873_6x_brass.png
    └── scope_1873_6x_brass_icon.png
```

```json
{
  "base_attachment": "tacz:scope_1873_6x",
  "skins": [
    { "id": "scope_1873_6x_brass", "name": "Brass", "label_color": "0xC9A227", "rarity": "rare" }
  ]
}
```

Drop it in `mcpskins/`, run `/reload`, then `/mcpskins give skin <player> scope_1873_6x_brass` and open the Armory holding the scope.