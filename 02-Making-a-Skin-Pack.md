# Making a Skin Pack

A skin pack is a folder or `.zip` you drop into the `mcpskins` folder (see [Getting Started](01-Getting-Started)). Inside it, you use the same `assets/` and `data/` layout Minecraft already uses for resource packs and datapacks, just combined under one root with no `pack.mcmeta` required.

Building a skin has two parts: registering it in a JSON file (so it exists as data, players can own it, its name and rarity show up in menus) and giving it art (so it actually looks different). A skin with only the first part is real but invisible, it looks identical to the stock weapon until the matching texture is added. This page covers both. Once that's working, there's a whole extra layer of optional stuff on the next page, a different shape, a custom HUD icon, a different look at a distance, see [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides) when you're ready for it.

## Layout at a glance

```
my_pack/
├── data/
│   └── <any_namespace>/
│       └── skins/
│           └── <any_file_name>.json
└── assets/
    └── mcpskins/
        └── textures/
            └── skins/
                └── <sanitized_base_gun>/
                    ├── <skin_id>.png
                    └── <skin_id>_icon.png
```

This is the layout for a basic skin. [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides) adds a few more optional files on top of this same structure, so it's worth having this one down first.

## Registering a skin

### File location

```
data/<any_namespace>/skins/<any_file_name>.json
```

- `<any_namespace>` can be anything, your pack's own namespace is fine. It doesn't need to match `mcpskins` or the gun pack's namespace.
- `<any_file_name>` can also be anything, but naming the file after the weapon it configures (`m4a1.json`, `ak74.json`, ...) keeps a pack organized as it grows.
- One file describes the skins for **exactly one weapon** (see the warning further down about not splitting a weapon across multiple files).

MCPSkins loads every JSON file under any `data/*/skins/` folder, from every active skin pack, on world load and on `/reload`.

### Schema

```json
{
  "base_gun": "tacz:m4a1",
  "skins": [
    {
      "id": "m4a1_cobra",
      "name": "Cobra",
      "label_color": "0xFF5533",
      "rarity": "RARE",
      "collection": "Snake Pack",
      "description": "Strike fast, strike quiet.",
      "is_new": true
    }
  ]
}
```

**Top level**

| Field | Required | Type | Description |
|---|---|---|---|
| `base_gun` | yes | string | The exact `GunId` of the weapon this file adds skins for, **including its namespace**. This is the same value the gun pack itself registers the weapon under (e.g. `tacz:m4a1`, or `create_armorer:cannon` for a third-party gun pack). Copy it verbatim from the gun pack, don't guess. |
| `skins` | yes | array | The list of skins for this weapon. Can be empty, but there's not much point in that. |

**Each entry in `skins`**

| Field | Required | Type | Default | Description |
|---|---|---|---|---|
| `id` | yes | string | n/a | The skin's unique ID. See "About IDs" below, this is the single most important field to get right. |
| `name` | yes | string | n/a | Display name shown in menus and chat. Plain text, not a translation key, see the note below. |
| `label_color` | yes | string | n/a | A hex color, e.g. `"0xFF5533"` or `"#FF5533"`. This is the single source of truth for the skin's accent/tint color wherever the mod shows one (menus, chat, the unlock item's icon tint). |
| `rarity` | no | string | `"COMMON"` | One of `COMMON`, `UNCOMMON`, `RARE`, `EPIC`, `LEGENDARY`. Purely cosmetic/organizational, used for filtering, sorting, the accent color in the Armory screen, and as the tier system for the [fusion mechanic](04-Commands-and-Unlocking). Unrecognized or blank values fall back to `COMMON`. |
| `collection` | no | string | `""` (none) | A free-text collection/set name, used to group related skins together in the Armory UI. |
| `description` | no | string | `""` (none) | Short flavor text shown in the Armory's detail panel. |
| `is_new` | no | boolean | `false` | Shows a "NEW" badge on the skin in the Armory grid. There's no automatic expiry, turn it off yourself once a skin isn't new anymore. |

> `name` and `description` are literal strings baked straight into the skin data, not translation keys. You won't find `m4a1_cobra` in any `en_us.json`, and you don't need to add one. That keeps skin packs simple, but it also means names/descriptions aren't automatically translated per client language. If you need localization, you'll have to ship a separate file per language yourself.

### About IDs

A skin's `id` does three jobs at once:

1. It's the skin's identity everywhere in the mod, commands, network sync, the "unlocked skins" list.
2. It's the **texture file name** the resource resolver looks for, covered below.
3. It's the key used in each player's personal "unlocked skins" set.

Because of job 3, **skin IDs must be globally unique across your entire server, not just unique per weapon.** Two different weapons cannot both use a skin called `"cobra"`, because unlocking one would silently also unlock the other in the player's eyes. The recommended naming scheme, used throughout this wiki, is:

```
<base_gun_short_name>_<skin_name>
```

e.g. `m4a1_cobra`, `ak74_golden`, `deagle_neon`.

> **Skins from third-party packs.** If your skin lives under its own asset namespace instead of `mcpskins` (see the texture section below), you can prefix the ID with that namespace, e.g. `"id": "mypack:golden_cobra"`. This only affects where the texture files are looked up, ownership is still tracked in one flat global ID space, so the uniqueness rule above still applies.

### The automatic "Default" skin

You never need to (and shouldn't) manually register a "no skin"/stock entry. MCPSkins adds one automatically for every `base_gun` it sees, named `Default`, with ID `default:<base_gun>` (e.g. `default:tacz:m4a1`), white color, `COMMON` rarity, and it's always considered owned by every player. This is also the value the mod treats internally as "no skin applied", you'll see `default:` prefixes referenced elsewhere in this wiki for that reason.

### Optional fields are safe to omit

If you're maintaining an older skin pack, you don't need to backfill `rarity`, `collection`, `description` or `is_new`. A file with only `id`, `name` and `label_color` per skin loads exactly as before, with the optional fields defaulting as documented above.

### One file per weapon

**Don't split a single weapon's skins across two different packs.** MCPSkins rebuilds its entire skin registry from scratch on every reload, keyed by `base_gun`. If two different JSON files (whether in the same pack or two different active packs) both declare a `base_gun` of `"tacz:m4a1"`, the second one processed **completely replaces** the first, their skin lists are not merged. In practice:

- Fine: Pack A configures `tacz:m4a1`, Pack B configures `tacz:ak74`. No conflict.
- Fine: Two files inside the same pack, as long as neither repeats a `base_gun` already used elsewhere.
- Broken: Pack A and Pack B both add skins to `tacz:m4a1`. Whichever loads last wins, and the other pack's skins for that weapon silently vanish from the catalog (players who already unlocked them keep the unlock, they just won't see them as available to preview or select again while the winning pack is active).

If you're combining multiple community skin packs for the same weapon, merge their `skins` arrays into a single file by hand instead of loading both as-is.

## Adding the art

Everything above only makes a skin exist as data, nothing looks different in-game until you add the files below. Everything here is read live off the server and streamed to a client the moment it would actually see it, nothing is baked in, so you can add or swap art just by editing the pack and running `/reload`, no Java involved, and no need to hand the pack to anyone.

### The texture

**Path**

```
assets/<namespace>/textures/skins/<sanitized_base_gun>/<skin_id>.png
```

- `<namespace>` defaults to `mcpskins`. It only changes if the skin's `id` includes its own namespace prefix (see the third-party tip above), in which case use that namespace here instead.
- `<sanitized_base_gun>` is your `base_gun` value with the `:` turned into a `/`. So `tacz:m4a1` becomes the folder `tacz/m4a1`.
- `<skin_id>.png` is the skin's `id` (without any namespace prefix, if it had one) plus `.png`.

For `m4a1_cobra` (`base_gun: "tacz:m4a1"`, default `mcpskins` namespace):

```
assets/mcpskins/textures/skins/tacz/m4a1/m4a1_cobra.png
```

If the skin had instead been registered as `"id": "mypack:m4a1_cobra"`:

```
assets/mypack/textures/skins/tacz/m4a1/m4a1_cobra.png
```

Use the base weapon's own model texture as your starting canvas (pull it from the gun pack's resource pack) and paint on top of it, the UV layout has to line up exactly, since this file replaces the existing texture rather than defining a new model.

If the file is missing, nothing errors or crashes, the weapon just keeps its stock texture, as if no skin were applied. That's intentional: it lets you register skins ahead of the art being finished.

### The inventory icon

TACZ weapons use a separate flat 2D image for their inventory-slot icon, it isn't derived from the 3D model's texture. Re-texturing the model alone won't change the icon: you'll see the new skin in your hands, but the old stock icon in your inventory, unless you also add this file.

**Path**: same folder as the texture, same name, with `_icon` appended.

```
assets/mcpskins/textures/skins/tacz/m4a1/m4a1_cobra_icon.png
```

Optional. If it's missing, the base weapon's stock icon is kept and only the 3D texture changes.

## A complete example

Putting it together, here's `ak74_golden` as a full skin pack folder, including a rarity, description, and an icon:

```
golden_ak_pack/
├── data/
│   └── golden_ak_pack/
│       └── skins/
│           └── ak74.json
└── assets/
    └── mcpskins/
        └── textures/
            └── skins/
                └── tacz/
                    └── ak74/
                        ├── ak74_golden.png
                        └── ak74_golden_icon.png
```

`data/golden_ak_pack/skins/ak74.json`:

```json
{
  "base_gun": "tacz:ak74",
  "skins": [
    {
      "id": "ak74_golden",
      "name": "Golden Eagle",
      "label_color": "0xFFD700",
      "rarity": "LEGENDARY",
      "collection": "Battlefield",
      "description": "For the ones who never miss.",
      "is_new": true
    }
  ]
}
```

`golden_ak_pack` itself, folder or zipped, is what goes straight into `mcpskins/`.

## Summary table

| Asset | Required? | Namespace | Path |
|---|---|---|---|
| Registration JSON | Yes | any | `data/<namespace>/skins/<file>.json` |
| Texture | Yes, to visually differ from stock | `mcpskins` (or the skin id's own namespace) | `textures/skins/<base_gun, ":"→"/">/<skin_id>.png` |
| Inventory icon | No | Same as texture | `textures/skins/<base_gun, ":"→"/">/<skin_id>_icon.png` |

That covers a normal skin from start to finish. If you want to change the weapon's actual shape, its HUD icon, or how it looks at a distance, that's all on the next page: [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides).

Next: now that a skin exists and looks the part, learn how players actually get their hands on it, [Commands & Unlocking](04-Commands-and-Unlocking).