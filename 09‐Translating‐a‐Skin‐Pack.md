# Translating a Skin Pack

The `name`, `description`, `collection` and `locked_text` you write in a skin file are the pack's own wording. A pack can also ship translations of them, and of any rarity tiers it defines, so a player sees the Armory in their own language without installing anything.

Translations live in the skin pack next to the skins. Nobody needs a resource pack, and adding a language to a live server costs a `/reload`.

## The file

```
data/<any_namespace>/skin_lang/<locale>.json
```

One flat object of `key: value`, exactly the shape of a Minecraft language file:

```json
{
  "skin.m4a1_cobra.name": "Кобра",
  "skin.m4a1_cobra.description": "Бей быстро, бей тихо.",
  "skin.m4a1_cobra.locked_text": "250 убийств из AK-47",
  "collection.snake_pack": "Змеиный набор",
  "rarity.rare": "Редкий"
}
```

The file name is the locale, so Russian goes in `ru_ru.json` and Brazilian Portuguese in `pt_br.json`. Use the same codes Minecraft uses in its language menu.

## The keys

You never declare a key anywhere. They are derived from the ids you already chose, so a translation file is just a list of things you want reworded.

| Key | Translates |
|---|---|
| `skin.<skin id>.name` | the skin's display name |
| `skin.<skin id>.description` | its description |
| `skin.<skin id>.locked_text` | its unlock hint |
| `skin.<skin id>.collection` | that one skin's collection label |
| `collection.<slug>` | a collection, everywhere it appears |
| `rarity.<rarity id>` | a rarity tier, including ones you defined yourself |

A `<slug>` is the collection name lowercased with every character that is not a letter or digit turned into `_`. So `"Snake Pack"` becomes `collection.snake_pack`, and `"Ember Works"` becomes `collection.ember_works`. Ids are slugged the same way, which matters only if you used punctuation in one.

Use `collection.<slug>` in almost every case: one entry then covers every skin in the set. The per-skin `skin.<id>.collection` form exists for the rare case where one skin needs different wording, and it wins where both are present.

## What happens when something is missing

Every lookup falls back, in this order:

1. the key in the player's own locale
2. the same key in `en_us`
3. the text written in the skin file

So a half-finished translation is a normal state, not an error. A skin you have not translated yet simply shows its original wording, and nothing logs a warning. That also means `en_us.json` is a good place to put wording you want to override centrally without editing every skin file.

## A pack that only translates

Because keys are derived from skin ids and every pack contributes to the same table, a pack can contain nothing but a language file:

```
russian_translations/
└── data/
    └── my_translations/
        └── skin_lang/
            └── ru_ru.json
```

Drop it in `mcpskins/` alongside the pack it translates and it applies to skins it does not own. This is the intended way to translate somebody else's pack, and the way a server owner reworders skins without forking them.

If two packs define the same key, the one whose namespace sorts later wins, and the result is the same on every reload.

## Rarity tiers

The five built-in tiers use the keys `rarity.common` through `rarity.legendary`. A tier you added in `skin_rarities/` uses its own id, so a tier with id `mythic` is translated by `rarity.mythic`.

A rarity may also carry a `translation_key` field pointing at a key in a real resource pack. That still works and is checked after `skin_lang`, so a pack shipping both gets the `skin_lang` wording.

## How it reaches the player

Skin packs stay on the server, so the client is sent the table it needs rather than the pack. The client asks for its language when it joins and again whenever it changes language, and the server pushes a fresh table on `/reload`. Nothing is cached across servers.

Chat messages the server sends, like a fuse result, are resolved against the language that player's client reported, so they match what the Armory shows them.

## Limits

- 16384 entries per language, keys up to 128 characters and values up to 512. Anything longer is cut rather than dropped, so an over-long entry cannot break a player's connection.
- Values are plain text. Formatting codes and JSON text components are not parsed.
- Weapon and attachment names themselves come from the gun pack, not from here. Translate those in the gun pack's own language files.
