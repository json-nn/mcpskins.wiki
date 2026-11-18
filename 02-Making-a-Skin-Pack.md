# Making a Skin Pack

A skin pack is a folder or `.zip` you drop into the `mcpskins` folder (see [Getting Started](01-Getting-Started)). Inside it, you use the same `assets/` and `data/` layout Minecraft already uses for resource packs and datapacks, just combined under one root with no `pack.mcmeta` required.

Building a skin has two parts: registering it in a JSON file (so it exists as data, players can own it, its name and rarity show up in menus) and giving it art (so it actually looks different). A skin with only the first part is real but invisible, it looks identical to the stock weapon until the matching texture is added. This page covers both. Once that's working, there's a whole extra layer of optional stuff on the next page, a different shape, a custom HUD icon, a different look at a distance, see [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides) when you're ready for it.

## Layout at a glance

```
my_pack/
├── data/
│   └── <any_namespace>/
│       ├── skins/
│       │   └── <any_file_name>.json
│       ├── skin_rarities/            (optional, see "Custom rarities" below)
│       │   └── <rarity_id>.json
│       └── skin_lang/                (optional, see "Translating a Skin Pack")
│           └── <locale>.json
└── assets/
    └── mcpskins/
        └── textures/
            └── skins/
                └── <sanitized_base_gun>/
                    ├── <skin_id>.png
                    └── <skin_id>_icon.png
```

This is the layout for a basic skin. [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides) adds a few more optional files on top of this same structure, including a different shape, a HUD icon, and animating any of these textures with a `.png.mcmeta`, so it's worth having this one down first.

Skinning a scope, grip or muzzle instead of a gun uses this same layout with one field changed, see [Attachment Skins](08-Skinning-Other-Items).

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
      "rarity": "rare",
      "collection": "Snake Pack",
      "description": "Strike fast, strike quiet.",
      "locked_text": "Fuse three rare skins",
      "is_new": true
    }
  ]
}
```

**Top level**

| Field | Required | Type | Description |
|---|---|---|---|
| `base_gun` | yes* | string | The exact `GunId` of the weapon this file adds skins for, **including its namespace**. This is the same value the gun pack itself registers the weapon under (e.g. `tacz:m4a1`, or `create_armorer:cannon` for a third-party gun pack). Copy it verbatim from the gun pack, don't guess. |
| `skins` | yes | array | The list of skins for this weapon. Can be empty, but there's not much point in that. |
| `author` | no | string | Default author for every skin in the file. A skin's own `author` wins. Handy on a server running several packs, since the Armory shows it and its search matches it. |

\* A file names either a `base_gun` or a `base_attachment`, never both. See [Attachment Skins](08-Skinning-Other-Items).

> **Other addons.** `base_gun` and `base_attachment` are the TACZ families. Other TACZ addons get their own keys, for example `base_melee` for a LesRaisins knife. A file still names exactly one. See [Skinning Other Addons](08-Skinning-Other-Items).

**Each entry in `skins`**

| Field | Required | Type | Default | Description |
|---|---|---|---|---|
| `id` | yes | string | n/a | The skin's unique ID. See "About IDs" below, this is the single most important field to get right. |
| `name` | yes | string | n/a | Display name shown in menus and chat. Plain text, not a translation key, see the note below. |
| `label_color` | yes | string | n/a | A hex color, e.g. `"0xFF5533"` or `"#FF5533"`. This is the single source of truth for the skin's accent/tint color wherever the mod shows one (menus, chat, the unlock item's icon tint). |
| `rarity` | no | string | `"common"` | The ID of a rarity tier. Five are built in: `common`, `uncommon`, `rare`, `epic`, `legendary`. You can also define your own, see [Custom rarities](#custom-rarities). Matching ignores case, so an older pack that wrote `"RARE"` keeps working unchanged. Rarity drives filtering and sorting in the Armory, the accent color shown beside a skin's name, and which tier the [fusion mechanic](04-Commands-and-Unlocking) treats the skin as. An ID nothing defines falls back to the lowest tier and logs a warning naming the ID, so a typo costs the skin its sorting position rather than its existence. |
| `collection` | no | string | `""` (none) | A free-text collection/set name, used to group related skins together in the Armory UI. |
| `description` | no | string | `""` (none) | Short flavor text shown in the Armory's detail panel. |
| `is_new` | no | boolean | `false` | Shows a "NEW" badge on the skin in the Armory grid. There's no automatic expiry, turn it off yourself once a skin isn't new anymore. |
| `locked_text` | no | string | `""` (none) | Free text saying how the skin is earned, e.g. `"250 kills with the AK-47"`. Shown beside the padlock while the skin is locked, on the Armory's detail rows and in the skin's tooltip. It is purely descriptive. Writing it here grants nothing and gates nothing, so treat it as a label for whatever progression you actually run. |
| `unlocked` | no | boolean | `false` | Gives the skin to every player automatically, so a pack can ship starter skins without anyone running a command. See [Starter skins](#starter-skins) below. |
| `weight` | no | integer | `1` | How likely this skin is to be the one handed out when a fuse lands on its tier, measured against its tier-mates. Higher means more common. Leave it off everywhere and every skin in a tier is equally likely. See [Custom rarities](#custom-rarities) for how to use it to make a chase skin genuinely rare. |
| `author` | no | string | the file's `author` | Who made the skin. Shown in the Armory's detail panel. |
| `subtitle` | no | string | `""` (none) | A short line under the name, to go with `description`. |
| `limited` | no | boolean | `false` | Shows a "LIMITED" badge, like `is_new` shows "NEW". Purely visual. |
| `variants` | no | array of ids | `[]` | Other skins in this file that are variants of this one. See [Variants and levels](#variants-and-levels). |
| `levels` | no | array | `[]` | Kill goals that unlock variants. See [Variants and levels](#variants-and-levels). |

> `name` and `description` are literal strings, not translation keys, so a skin file on its own needs no language file at all. To show them in another language, add a `skin_lang` file to the pack and MCPSkins derives the keys from the skin's `id`. See [Translating a Skin Pack](02-Making-a-Skin-Pack#translating-a-pack).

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

You never need to (and shouldn't) manually register a "no skin"/stock entry. MCPSkins adds one automatically for every `base_gun` it sees, named `Default`, with ID `default:<base_gun>` (e.g. `default:tacz:m4a1`), white color, `common` rarity, and it's always considered owned by every player. This is also the value the mod treats internally as "no skin applied", you'll see `default:` prefixes referenced elsewhere in this wiki for that reason.

### Optional fields are safe to omit

If you're maintaining an older skin pack, you don't need to backfill `rarity`, `collection`, `description`, `is_new`, `weight`, `locked_text`, `unlocked` or any of the newer fields (`author`, `subtitle`, `limited`, `variants`, `levels`). A file with only `id`, `name` and `label_color` per skin loads exactly as before, with the optional fields defaulting as documented above.

### Starter skins

Set `"unlocked": true` on a skin and every player gets it, with no command and nothing for a server owner to set up:

```json
{ "id": "m4a1_stock_grey", "name": "Field Grey", "label_color": "0x8A8F94", "unlocked": true }
```

The grant runs when a player joins and again after every `/reload`, and only writes anything when the player is actually missing the skin. Existing players pick up a newly flagged skin the next time they join or the next time an operator reloads, so you can add one to a live server without asking anyone to relog.

Flipping it back to `false` does not take the skin away again. Once a player owns a skin it is theirs until something removes it, so use `/mcpskins take skin` if you need to undo one.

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
      "rarity": "legendary",
      "collection": "Battlefield",
      "description": "For the ones who never miss.",
      "is_new": true
    }
  ]
}
```

`golden_ak_pack` itself, folder or zipped, is what goes straight into `mcpskins/`.

## Variants and levels

A skin can have variants, other versions of itself such as a different colourway. Each variant is a normal skin entry in the same file, with its own id, name, rarity and art. The skin that lists them is the root.

```json
{
  "base_gun": "tacz:ak47",
  "author": "Laminate Works",
  "skins": [
    {
      "id": "akm_laminate",
      "name": "Laminate",
      "label_color": "0xC8A060",
      "subtitle": "Built to last.",
      "variants": ["akm_laminate_blue", "akm_laminate_red", "akm_laminate_lv2", "akm_laminate_lv3"],
      "levels": [
        { "variant": "akm_laminate_lv2", "requires": { "kills": 100 } },
        { "variant": "akm_laminate_lv3", "requires": { "kills": 500, "headshots": 50 } }
      ]
    },
    { "id": "akm_laminate_blue", "name": "Laminate Blue", "label_color": "0x4488FF" },
    { "id": "akm_laminate_red",  "name": "Laminate Red",  "label_color": "0xFF4444" },
    { "id": "akm_laminate_lv2",  "name": "Laminate Mk II",  "label_color": "0xFFCC33" },
    { "id": "akm_laminate_lv3",  "name": "Laminate Mk III", "label_color": "0xFF66FF" }
  ]
}
```

**Plain variants** (blue and red above) come free with the root. Whoever gets the root, by any route, gets them too. If you add a variant to a skin players already own, they receive it on their next join or `/reload`. Taking the root away takes its plain variants with it.

**Level variants** are the ones named in `levels`. A player unlocks them by getting kills with a gun wearing the root or any of its variants. Progress is kept per player and per root, and a kill only counts if the player owns the skin the gun is wearing, so a looted gun levels nothing. When a level is reached the variant unlocks, the player gets a chat message, and the held gun switches to it. They can switch back to any level they've already reached.

- The root is level 1, the first entry in `levels` is level 2, and so on. Levels are reached in order.
- `requires` lists counters that must all be met: `kills`, `headshots` and `player_kills`, each a positive whole number. `player_kills` counts only kills on other players.
- A level variant must also be listed in `variants`.
- Level variants are kept when the root is taken away. They were earned.

In the Armory, variants don't get their own tiles. The root's tile shows a dot per variant, and selecting it shows a strip of the variants to preview or equip, with progress toward the next level. Searching for a variant finds its root. In the refit carousel, variants come right after their root. Fusion never hands out a variant.

A broken link is dropped with one warning in the log, and the skin itself still loads. That covers an unknown id, an id from another file, a skin listing itself, a variant with variants of its own, a variant claimed by two roots, and `default:` ids. A level with an unknown counter, a missing `requires`, or a variant not in `variants` is ignored the same way.

## Custom rarities

The five built-in tiers are a starting point, not a limit. A pack can add its own tiers, recolor or rename the existing ones, and reshape what fuses into what.

You don't have to touch any of this. Skip the whole section and the built-ins behave exactly as they always have.

### File location

```
data/<any_namespace>/skin_rarities/<rarity_id>.json
```

The file name is the rarity's ID, which is what a skin's `rarity` field points at. Name a file `mythic.json` and skins can ask for `"rarity": "mythic"`. Name it `legendary.json` and you replace the built-in `legendary` outright, rather than adding a second tier alongside it.

IDs are global, the same way skin IDs are. If two packs both ship a `mythic.json`, whichever loads last wins and the other is logged as a duplicate.

### Schema

```json
{
  "name": "Mythic",
  "color": "#FF4FD8",
  "order": 500,
  "fusable": true,
  "fuse_cost": 5,
  "fuses_into": "eternal"
}
```

| Field | Required | Type | Default | Description |
|---|---|---|---|---|
| `name` | no | string | the file name | Display name, shown as written. No lang file needed, see the note below. |
| `translation_key` | no | string | none | A translation key to use instead of `name`, resolved against the client's real language files. Only useful if you also ship a client resource pack containing the key. For translating a tier from inside the skin pack itself, which needs nothing on the client, use `skin_lang` instead: see [Translating a Skin Pack](02-Making-a-Skin-Pack#translating-a-pack). |
| `color` | no | string | white | Accent color, e.g. `"#FF4FD8"` or `"0xFF4FD8"`. Used wherever the mod prints the rarity's name. |
| `order` | no | integer | `0` | Position on the ladder. Sorting in the Armory and the default fuse chain both read this. |
| `fusable` | no | boolean | `true` | `false` takes the tier out of fusing completely, in both directions. Nothing fuses into it and nothing fuses out of it. |
| `fuse_cost` | no | integer | the server config's `fusion.cost` | How many unlock items of this tier one fuse consumes. |
| `fuses_into` | no | string or array | the next fusable tier by `order` | What this tier fuses into. See below. |

The built-ins sit at orders 0, 100, 200, 300 and 400. The gaps are deliberate, so you can slot a tier between two of them without renumbering anything.

> `name` is a literal string carried in the pack data, so setting it is enough and it displays correctly for everyone. To show that tier in other languages, add a `skin_lang` file to the pack with a `rarity.<id>` entry, which needs nothing installed on the client: see [Translating a Skin Pack](02-Making-a-Skin-Pack#translating-a-pack). Overriding a built-in is still worth a second thought, since the shipped tiers already have translations in English, Russian and Ukrainian. Replacing `legendary.json` swaps those out for whatever literal `name` you wrote, so translate the replacement yourself if your players are not all on one language.

### Shaping the fuse chain

Leave `fuses_into` off and the tier fuses into the next fusable one by `order`, which is what the built-ins do. That gives you the familiar `common` to `uncommon` to `rare` to `epic` to `legendary` ladder, with any custom tiers inserted wherever their `order` puts them.

Name a single tier to skip ahead, or to point somewhere the ordering wouldn't:

```json
"fuses_into": "mythic"
```

Or give several, with weights, when a fuse should be able to land in more than one place:

```json
"fuses_into": [
  { "rarity": "epic",      "weight": 85 },
  { "rarity": "legendary", "weight": 15 }
]
```

Weights are relative, not percentages. The example above works out to roughly 85% and 15% because they happen to add up to 100, but `17` and `3` would behave identically.

Two things happen automatically here, so you don't have to defend against them yourself. A target naming a tier that doesn't exist is dropped at load time with a warning. And a target that has no skins registered under it yet is skipped at the moment of fusing, so a weighted spread can never waste a player's items by rolling into an empty tier. Only when every possible target is empty does the fuse fail, and then nothing is consumed.

Loops are allowed. If you want a tier that fuses back down into a lower one as a deliberate sink, nothing stops you.

### Making one skin rarer than its tier-mates

`fuses_into` decides which tier you land in. The `weight` field on individual skins decides which skin you get once you're there.

Weights are relative likelihoods and every skin defaults to `1`, so the way to make one skin rare is to raise everything around it:

```json
{
  "base_gun": "tacz:ak74",
  "skins": [
    { "id": "ak74_gold",   "name": "Gold",   "label_color": "0xFFD700", "rarity": "legendary", "weight": 20 },
    { "id": "ak74_silver", "name": "Silver", "label_color": "0xC0C0C0", "rarity": "legendary", "weight": 20 },
    { "id": "ak74_dragon", "name": "Dragon", "label_color": "0xFF2200", "rarity": "legendary", "weight": 1 }
  ]
}
```

Here Dragon comes up once in every 41 rolls that land on `legendary`, while the other two are equally common. This is the same convention Minecraft's own loot tables use, so if that feels backwards at first, it's the one that will match your instincts everywhere else.

One caveat: fusing prefers skins the player doesn't already own, and only falls back to the full pool once they own everything in the tier. Weights apply within whichever of those two sets is in play, so a player who is one skin short of completing a tier gets that skin next regardless of how low its weight is.

### A worked example

A tier above `legendary`, costing more to reach, that you can't fuse out of:

`data/mypack/skin_rarities/mythic.json`

```json
{
  "name": "Mythic",
  "color": "#FF4FD8",
  "order": 500,
  "fuse_cost": 5,
  "fusable": true
}
```

Nothing else is needed. `legendary` now fuses into `mythic` on its own, because `mythic` is the next fusable tier by order, and `mythic` becomes the top of the ladder because nothing sits above it. Players fusing a legendary see the cost of 5 in the item's tooltip.

## Translating a pack

The `name`, `description`, `subtitle`, `collection` and `locked_text` you write above are the pack's own wording. A pack can ship translations of them, and of any rarity tiers it defines, so players see the Armory in their own language without installing anything.

```
data/<any_namespace>/skin_lang/<locale>.json
```

One flat object, the same shape as a Minecraft language file. The file name is the locale, so Russian is `ru_ru.json`.

```json
{
  "skin.m4a1_cobra.name": "Кобра",
  "skin.m4a1_cobra.description": "Бей быстро, бей тихо.",
  "skin.m4a1_cobra.locked_text": "250 убийств из AK-47",
  "collection.snake_pack": "Змеиный набор",
  "rarity.rare": "Редкий"
}
```

You never declare a key. They are derived from ids you already chose:

| Key | Translates |
|---|---|
| `skin.<skin id>.name` | the skin's display name |
| `skin.<skin id>.description` | its description |
| `skin.<skin id>.subtitle` | its subtitle |
| `skin.<skin id>.locked_text` | its unlock hint |
| `skin.<skin id>.collection` | that one skin's collection label |
| `collection.<slug>` | a collection, everywhere it appears |
| `rarity.<rarity id>` | a rarity tier, including ones you defined |

A slug is the name lowercased with anything that is not a letter or digit turned into `_`, so `"Snake Pack"` becomes `collection.snake_pack`. Prefer `collection.<slug>`, which covers every skin in the set at once; the per-skin form exists for the odd case where one needs different wording, and it wins where both are present.

Lookups fall back in order: the player's locale, then `en_us`, then the text in the skin file. A half-finished translation is a normal state, not an error, and nothing warns about it. That also makes `en_us.json` a good place to reword things centrally without editing every skin file.

Because keys are derived from ids, a pack can contain nothing but a language file and still translate somebody else's pack. Drop it in `mcpskins/` alongside them. If two packs define the same key, the namespace that sorts later wins, consistently across reloads.

Rarities use `rarity.<id>`, so the built-ins are `rarity.common` through `rarity.legendary` and a tier you added with id `mythic` is `rarity.mythic`. A rarity's optional `translation_key` field still works and is checked after `skin_lang`.

Skin packs stay on the server, so clients are sent the table rather than the pack. A client asks for its language on join and whenever it changes language, and the server pushes a fresh table on `/reload`. Server-sent chat, like a fuse result, is resolved against that same language.

Limits: 16384 entries per language, keys up to 128 characters, values up to 512, anything longer cut rather than dropped. Values are plain text, so formatting codes and JSON text components are not parsed. Weapon and attachment names themselves come from the gun pack, so translate those in its own language files.

## Summary table

| Asset | Required? | Namespace | Path |
|---|---|---|---|
| Registration JSON | Yes | any | `data/<namespace>/skins/<file>.json` |
| Rarity definition | No | any | `data/<namespace>/skin_rarities/<rarity_id>.json` |
| Texture | Yes, to visually differ from stock | `mcpskins` (or the skin id's own namespace) | `textures/skins/<base_gun, ":"->"/">/<skin_id>.png` |
| Inventory icon | No | Same as texture | `textures/skins/<base_gun, ":"->"/">/<skin_id>_icon.png` |

That covers a normal skin from start to finish. To change a weapon's actual shape, its HUD icon or how it looks at a distance, see [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides). To skin an attachment or an item from another addon, see [Skinning Other Items](08-Skinning-Other-Items).

Next: how players actually get their hands on a skin, in [Commands & Unlocking](04-Commands-and-Unlocking).