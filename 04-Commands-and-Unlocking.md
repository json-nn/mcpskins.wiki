# In-Game UI

There are two separate places a player interacts with skins in-game: MCPSkins' own full-screen **Armory**, and a compact skin carousel embedded directly into TACZ's existing **weapon refit screen**. Both apply skins through the same server-validated path, so ownership rules are enforced identically no matter which one a player uses. Both are also drawn from the same set of textures, so reskinning one reskins the other (see [Reskinning the UI](#reskinning-the-ui) at the bottom).

## The Armory (full-screen catalog)

Open it with the **K** key (default, rebindable in `Controls > Key Categories > MCPSkins`) or by typing `/mcpskins armory`. Unlike the carousel below, this one works even with an empty hand, it's a general browser, not tied to whatever's currently equipped.

The Armory is a single panel centred over the world, laid out in three columns: browse on the left, look in the middle, decide on the right.

### Header

A search box on the left, then the filter and sort buttons on the right:

- **Search** filters by skin name or weapon name. While a search is active it goes global across every weapon, not just the selected one, and each matching gun expands so you can see every hit at once.
- **All / Owned / Locked** is one exclusive group.
- **Custom model** is a separate toggle you can combine with any of the three above. It shows only skins shipping a full [geo-model replacement](03-Advanced-Rendering-Overrides#full-geo-model-replacement-advanced) rather than a plain re-texture.
- **Sort** cycles Rarity, A-Z and Newest. Whatever you pick, a weapon's stock "Default" skin always sorts first.

### Arsenal (left)

Every weapon that has at least one registered skin, with a count of how many. Attachments that have skins follow in their own section below the weapons, see [Attachment Skins](08-Skinning-Other-Items). The selected weapon expands in place to list its skins by name, each with a thin rarity-coloured spine and, if you don't own it yet, a padlock. Hovering a weapon shows its full name and skin count.

### Stage (middle)

The actual weapon item, rendered live with the currently selected skin applied. Drag to rotate, scroll to zoom, and it auto-rotates on its own until you touch it, then stays wherever you leave it. A rarity-tinted pool of light sits under it so it doesn't read as floating. Below the model: the collection name if the skin has one, the skin name, its rarity, and its description.

### Skins (right)

The same skins as visual tiles, two across, each with a rarity-coloured ring and the weapon's icon wearing that skin. Tiles carry a "NEW" badge for `is_new`, a "3D" marker for a custom model, a check for the skin you currently have equipped, and a padlock over anything you don't own.

Under the tiles are up to two detail rows, and then the Equip button. The rows show whatever is most useful for the selected skin: if it's locked and the pack gave it a `locked_text` string, that's shown first, then the collection, then the rarity. A skin with nothing to say there simply gets fewer rows rather than blank ones.

The Equip button reads **Equip**, **Equipped**, or **Locked** with a padlock, and is only active when you own the skin and are holding the matching weapon. If you're not holding it, clicking says so rather than failing silently.

### Narrow windows

The panel is capped in size and picks one of three width tiers. On a small window or a high GUI scale it drops a tier, using shorter filter labels and hiding the description, rather than crushing the three columns into unreadable slivers. It stays usable down to a 320x240 GUI.

The header row is measured rather than assumed, which matters most in languages whose button captions are longer than the English ones. The search field always keeps at least about a third of the row; if the buttons will not fit in what is left, they fall back to their short captions, and only if that still does not fit are they shrunk and their captions trimmed. The search field is also clipped to its own box, so a long translated placeholder can never spill out over the buttons beside it. Nothing in the row can overlap in any language, at any window size or GUI scale.

### Keyboard

Tab switches between the arsenal and the tiles, the arrow keys move within whichever has focus, Enter equips, and Esc closes. Typing goes to the search box first.

## The refit-screen carousel

TACZ's own weapon refit/attachment screen gets a small toggle button overlaid onto it (default: top-right corner, next to TACZ's own attachment row, fully repositionable, see [Configuration](06-Configuration)). Clicking it switches the screen into "skin mode," which shows a horizontal, coverflow-style carousel of the currently held weapon's skins in a tray along the bottom of the screen.

This picker only ever operates on whatever weapon you're currently holding (main hand or offhand), there's no weapon selector here, unlike the Armory. Attachment skins are not listed here for the same reason, use the Armory for those.

- Scroll or click through the carousel to browse. The centred skin's name sits at the top of the tray, its status at the bottom, and a position counter in the corner.
- Browsing a locked skin previews it instantly and purely visually, your weapon appears to change in your hands right there in the menu, but nothing is sent to the server and nothing about ownership changes. It's a local-only illusion that's undone the moment you close the screen (or immediately reverts if the preview setting is disabled server-side).
- Clicking an owned skin actually equips it, this does go to the server for validation (see below), and a small confirmation toast appears on-screen once it's applied (configurable duration, can be disabled, see [Configuration](06-Configuration)).

## What "equipping" actually does, under the hood

Whether triggered from the Armory or the refit screen, applying a skin sends a request to the server, which:

1. Confirms the player actually owns that skin ID (or has the configurable "equip bypass" permission, see [Configuration](06-Configuration), useful for admins/testers).
2. Confirms the skin actually belongs to the weapon in the player's hand (you can't request an AK skin while holding an M4A1, the request is just silently ignored).
3. Writes the skin ID onto the weapon's own data (again: the weapon's `GunId` never changes, only this separate value).
4. Adds a small gray lore line to the weapon reading "Skinned by \<PlayerName\>" (with the name in gold), visible in its tooltip. This line is added, replaced, or removed automatically as skins are applied/changed/reverted to stock, you don't need to (and shouldn't) add it by hand in any skin pack.

Because this always round-trips through the server, a locked-skin preview (client-only) and an actual equip (server-validated) are meaningfully different, only the latter is persistent or shows up for other players.

Locked skins stay fully browsable in both UIs (subject to the `allowLockedSkinPreview` setting, on by default, see [Configuration](06-Configuration)). You can look at anything, you just can't equip what you don't own.

## Reskinning the UI

Every panel, tile, button and icon in both UIs is a texture, not a hardcoded colour, so a normal resource pack can repaint the whole thing without touching the mod. The files live at:

```
assets/mcpskins/textures/gui/sprites/armory/
```

Override any of them by shipping a file at the same path in your pack. The set is:

| Sprite | Used for |
|---|---|
| `panel` | the Armory panel |
| `tray` | the carousel tray, with its drop shadow baked into the border |
| `stage` | the 3D preview backdrop |
| `inset`, `inset_focus` | the search field, unfocused and focused |
| `chip`, `chip_on` | filter, sort and Equip buttons, off and on |
| `tile`, `tile_ring` | skin tiles and their rarity ring |
| `row` | row highlights in the arsenal list, and the dimming over a locked tile |
| `glow`, `rule_fade` | the floor pool under the model, and hairline rules |
| `icon_search`, `icon_lock`, `icon_check` | the small 8x8 icons |

The background sprites (`panel`, `tray`, `stage`, `inset`, `tile`, `chip`) are drawn exactly as you paint them. Nothing recolours or darkens them on the way to the screen, so replacing one gives you the result you authored, shadow and all. The only dimming the mod adds itself is the backdrop behind the Armory panel, which is the standard scrim every Minecraft screen draws over the world rather than part of any sprite.

Two things to know before you repaint them.

The panel-shaped sprites are **nine-slice**, described by the `.png.mcmeta` next to each one. Minecraft stretches the corners not at all, the edges along one axis, and **tiles** the middle. It never stretches the middle. So keep all the detail in the border and keep the interior close to flat, or you'll see the pattern repeat across a wide panel. If you change a sprite's pixel size you have to change `width` and `height` in its `.mcmeta` to match.

The white sprites (`row`, `tile_ring`, `rule_fade`, `glow` and the icons) are tinted at draw time by the mod, using the rarity colour or a UI accent. Keep them white and put the shape in the alpha channel. Painting a colour into them multiplies with the tint and won't do what you expect.

If you'd rather start from the originals than from scratch, the generator that produced them ships in the repository at `tools/armory_textures.py`. Editing the colour constants at the top and re-running it regenerates the whole set consistently.

Next: everything above has a knob to turn, button position, toast duration, fuse cost, permission levels, see [Configuration](06-Configuration).