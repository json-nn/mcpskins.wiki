# Troubleshooting & Internals

This page has two halves: a practical FAQ/troubleshooting section for pack authors and server owners, and a shorter "how it actually works" section for anyone curious (or debugging something the FAQ doesn't cover). You don't need the second half to use the mod, it exists so that if something ever does misbehave, you know where to look instead of guessing.

## FAQ / Troubleshooting

### My skin pack isn't loading at all

Before checking the JSON or the art, make sure the pack itself is actually being found:

1. Is it directly inside `mcpskins`, not nested one folder deeper? A very common mistake when exporting a zip is ending up with `mcpskins/my_pack/my_pack/assets/...`, an extra folder layer from how the zip was created. `assets/` and `data/` need to sit at the pack's own root, one level inside `mcpskins`.
2. Is it actually a `.zip`? Other archive formats (`.rar`, `.7z`) aren't recognized, only plain folders and `.zip` files.
3. Does the pack contain at least one of `assets/` or `data/`? An empty or unrelated folder sitting in `mcpskins` is ignored silently rather than causing an error, so a typo'd folder name won't show up anywhere in the log to hint at the problem.
4. Try `/reload` before assuming it's broken, it rescans `mcpskins` for new or changed packs on the server, both the registration and the art at once, you don't need to fully restart to pick up a pack you just added. There's no separate client-side step for discovery anymore, `F3+T` doesn't find new packs, only `/reload` does (see "Skin packs don't live on the client anymore" below if you're wondering why).

### I added a skin's JSON but it doesn't show up anywhere in-game

1. Did you actually reload it? `/reload` (or a world restart) re-scans every skin pack and rebuilds the registry from scratch, this also covers a pack you only just dropped into `mcpskins`, not only edits to an existing one.
2. Check the log right after loading for a line like `Loaded N TACZ weapon skin configs.` If `N` is lower than you expect, or you see a `Failed to parse TACZ skin config: <file>` error above it, that specific file has a syntax or type error (missing required field, wrong type, etc.) and is being skipped entirely rather than partially loaded.
3. Double check `base_gun` is spelled exactly like the gun pack registers it, including its namespace (`tacz:m4a1`, not `m4a1`). A typo here doesn't error, it just quietly creates skins for a weapon that doesn't exist.
4. Remember two files (in the same pack or two different packs) can't both configure the same `base_gun`, see the [one file per weapon](02-Making-a-Skin-Pack#one-file-per-weapon) note. Whichever loads last wins outright, the other's skins for that weapon disappear.

### The skin is selectable/ownable, but the weapon still looks stock

This is almost always a texture path problem, not a registration problem. Walk through the [texture path rules](02-Making-a-Skin-Pack#the-texture) again carefully, the most common mistakes are forgetting to turn `:` into `/` in the `base_gun` folder name, putting the file under the wrong namespace (it defaults to `mcpskins`, not the gun pack's own namespace, unless your skin `id` explicitly says otherwise), or a mismatched skin `id` between the JSON and the file name.

Also worth knowing, now that art is streamed rather than read from a local pack: each client keeps whatever it's already fetched cached in memory for the rest of the session, so it doesn't ask the server for the same file twice. That's normally invisible, but it means if you're actively repainting a texture that a client has already loaded once this session (yourself, testing, most likely), that client won't see the new version just from you running `/reload`, `/reload` only refreshes what the *server* hands out next. Do a resource reload (`F3+T`) on the client, or just reconnect, and it'll re-fetch. A skin nobody's rendered yet this session doesn't have this problem, `/reload` alone is enough for anything new.

### The 3D weapon changed, but the inventory icon didn't

Expected, if you haven't added an `_icon.png`, see [the icon section](02-Making-a-Skin-Pack#the-inventory-icon). It's a genuinely separate, optional file.

### I added a HUD icon and it's not showing

Same story as the inventory icon above: the HUD icon is a genuinely separate file from both the 3D texture and the inventory icon, so nothing else you've already added pulls it in automatically. Double check the file name ends in `_hud`, sits in the exact same folder as your main skin texture, and that the server's actually picked it up with a `/reload` since you added it. If you already loaded this exact skin earlier in the same client session, also do a resource reload (`F3+T`) or reconnect, otherwise you're still looking at what got cached before the HUD file existed, see the note on this in the previous FAQ entry. See [the HUD icon section](03-Advanced-Rendering-Overrides#the-hud-icon) for the exact path.

If you're relying on the "out of ammo" variant, remember it only ever shows up once the magazine is actually empty, so testing it means running dry, not just switching skins.

### I added a geo-model file and the shape didn't change

Work through this in order:

1. **Is full geo-model replacement even active on your TACZ build at all?** Check the log once at startup (or the first time any geo-model skin is attempted) for a warning starting with `Full geo-model skin replacement disabled`. If you see it, this feature couldn't find what it needs in your specific TACZ build, texture/icon skins are unaffected, but no geometry swap will work until that's resolved (see "Why reflection, and why it's fork-specific" below).
2. **Is the base model location actually right?** Don't guess it, pull it straight from the gun pack's own weapon config, as described in [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides#full-geo-model-replacement-advanced).
3. **Does the file exist on the server at all, and does it actually parse?** These are two different checks. If the path is wrong, the server just doesn't have a file there, and the skin silently falls back to the base geometry exactly like a missing texture would, no warning logged, so a wrong path and a genuinely-missing-on-purpose file look identical from the log. If the path *is* right and the file arrives but isn't valid geo-model JSON (or trips up something MCPSkins didn't expect), you'll instead see a warning like `Failed to parse/inject network-delivered geo-model`, which points at the file's content rather than its location, double check it's valid JSON and actually matches TACZ's geo-model schema before suspecting anything else.
4. **Skeleton mismatch.** If you see `the skin's geo-model skeleton likely doesn't match the base weapon's animations`, your replacement model is missing a bone the base weapon's animations expect. This is the one geo-model requirement that's non-negotiable, see the bone-matching note in [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides#full-geo-model-replacement-advanced).

### I added a LOD model or texture and nothing changes

1. **Does the base weapon actually have an LOD to begin with?** Not every weapon does, it depends on the gun pack, not on MCPSkins. Open the weapon's own display JSON and check for a `"lod"` block before assuming anything's broken, see [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides#level-of-detail-lod).
2. **Are you actually looking at it?** LOD only renders at a distance and in third person. Holding the weapon and looking at it in first person will never show it, no matter how correctly everything's set up. Step back, or have someone else look at you holding it.
3. **Is LOD support active on your TACZ build at all?** Check the log for a warning starting with `LOD geo-model/texture skin replacement disabled`. If you see it, this specific layer couldn't find what it needs on your TACZ build, everything else keeps working, but LOD art won't apply until that's resolved.
4. **Path and namespace right?** The LOD texture and model live at their own paths, anchored to the base weapon's real LOD location, not guessed. Walk back through [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides#level-of-detail-lod) and double check against the actual value from the weapon's display JSON.

Unlike the main model, a broken LOD model doesn't need matching bone names and won't log a skeleton warning, it just quietly fails to build, and the base weapon's full-detail model gets used at every distance instead. So if you see no warning at all and it's still not applying, points 1 or 2 above are the likely cause.

### My custom rarity isn't showing up, or a skin using it looks wrong

The rarity system fails soft in the same way the art does, so the symptom depends on which half went wrong.

1. **The skin sorts and colors as the lowest tier.** That means the rarity ID it asks for isn't defined anywhere. Look for `Skin references undefined rarity` in the log, it names the exact ID it couldn't find, which is usually enough to spot the typo. Check the skin's `rarity` value against the rarity file's name, remembering that the file name is the ID.
2. **The rarity file isn't being read at all.** Check for `Loaded N skin rarity tier(s).` in the log. `N` counts the built-in five plus whatever your packs added, so if it's still 5, nothing was picked up. Confirm the files sit under `data/<namespace>/skin_rarities/` and that you've run `/reload` since adding them.
3. **A file is there but produced an error.** `Failed to parse skin rarity <file>` means that one file has a JSON or type problem and was skipped. Everything else still loaded.
4. **Two packs define the same rarity.** `Duplicate skin rarity id` means both shipped a file with the same name and only the last one loaded survived. Rename one, or accept whichever you meant to win.
5. **A fuse target points nowhere.** `fuses into unknown rarity` means a `fuses_into` entry names a tier that doesn't exist. That one target is dropped and the rest of the definition still works, so a tier with a single bad target ends up behaving like it has none at all, falling back to the next tier by order.

Worth knowing about the fallback in point 1: a skin with an undefined rarity displays as the lowest tier, but it does **not** join that tier's fuse pool. It stays in its own group, keyed on the ID it actually asked for. That's intentional, since silently folding a typo'd skin into `common` would quietly make it a fuse reward you never intended to offer. So a skin that displays as Common but never turns up from fusing Commons is a good sign you have a typo rather than a fusing bug.

### Fuse isn't working / the button or toggle isn't showing

Check [Configuration](06-Configuration), `fusion.enabled` and `refit_toggle_button.enabled` both do exactly what they say, and both default to on, so if either's off it was turned off on purpose somewhere.

If fusing works for some tiers but not others, that's a pack-level setting rather than a server one. A rarity can be marked as not fusable, which takes it out of the chain in both directions, and the top of the ladder is always a dead end by definition. The unlock item's tooltip says which of those applies to the item you're holding.

### Can I skin a weapon from a gun pack that isn't the "main" one?

Yes. Both `base_gun` and the resource file paths explicitly support any `namespace:path` GunId, not just weapons under one particular namespace, this is by design, precisely so third-party/community gun packs work the same as any other weapon.

## How it works, for the curious (and for contributors)

Feel free to stop reading here if you're just running a server, nothing below changes how you use the mod. This section exists mainly so that if you ever see one of the warnings above, you understand why it exists instead of just what to do about it.

### Skin packs don't need a world or a resource pack menu

Normally a resource pack has to be enabled by the player and a datapack has to be selected when a world is created (or added later through "Edit Data Packs"). MCPSkins sidesteps both: it scans `mcpskins` itself, server-side, and registers whatever it finds as a forced-active datapack for the `data/` half, the same mechanism that already makes a mod's own bundled data always active without you doing anything. That's also why it applies to worlds that already exist, there's no separate "enable this datapack" step to forget.

### Skin packs don't live on the client anymore

The `assets/` half used to be scanned the same way, as a forced-active resource pack, which meant every client needed its own copy of the pack's actual textures and models sitting on disk to render anything. That's no longer true. `assets/` is scanned server-side too, but instead of being handed to clients as a pack, it's read as plain files and served over the network: the first time a client actually needs a specific file (a specific skin's texture, icon, HUD art, or geo-model, and only once it's actually about to render one), it asks the server for that one file by path, the server reads it, and sends it down in a few compressed chunks. The client keeps what it's fetched in memory for the rest of the session so it isn't asking twice for the same file, and forgets everything on disconnect or a resource reload.

Two things fall out of that worth knowing if you're debugging something odd: nothing is pushed to a client up front at login, so joining a server isn't slower because it has a huge skin catalog, only what actually gets looked at ever gets sent. And because the fetch happens lazily, the very first time a given player sees a given skin there can be a frame or two where the base weapon shows before the network round-trip finishes, this is expected and not a bug, it resolves itself essentially instantly on any normal connection.

This is also why a full geo-model swap works slightly differently under the hood than it used to: TACZ's own asset pipeline never sees these files at all now, since there's no resource pack for it to scan. MCPSkins reads the geo-model JSON off the server, sends the bytes to the client, and hands the parsed result directly to TACZ's own internal model registry, the same registry TACZ's pipeline would have populated itself if the file had been a real resource pack entry. From TACZ's point of view the model is just there, it has no idea it didn't come from a pack.

### Rarities are data, and they travel with the skins

Rarity tiers aren't an enum baked into the mod. The five familiar ones are registered in code so that a server with no rarity files at all still works and every existing skin pack still loads, but they hold no special status beyond that: a pack can replace any of them by shipping a file with the same name, and add as many more as it likes.

Because a client needs to know a tier's name, color and position to draw the Armory correctly, the whole rarity table is sent to each client alongside the skin registry, in the same packet rather than a separate one. That ordering is deliberate. Skins reference their tier by ID, so splitting the two would open a window where a client held skins whose tiers it couldn't resolve yet.

This is also why rarity names are plain strings rather than translation keys by default. Skin packs are server-side, so a pack author has no way to put a lang file on anyone's client, and a name that only exists in the pack has to be able to travel in the data itself.

### The core trick: a second, independent "what skin is this" value

TACZ identifies a weapon purely by its `GunId`. MCPSkins adds a second, completely separate piece of data to the item stack recording which skin (if any) is applied, and never touches `GunId` itself. This value is persistent (survives a relog/server restart) and server-authoritative (a client can't fake owning or wearing a skin it hasn't been granted, every equip round-trips through server validation, as described on the [In-Game UI page](05-In-Game-UI#what-equipping-actually-does-under-the-hood)).

Actually rendering the skin happens by intercepting the exact moment TACZ asks "what does this weapon look like" and, if a skin is set, substituting a patched copy of the answer, with the substitute texture/icon/HUD icon/geometry, before TACZ ever draws it. This is why re-skinning never disturbs attachments, ammo, or anything else TACZ itself is tracking on the item.

### Why reflection, and why it's fork-specific

TACZ-1.21.1 doesn't expose an official API for "swap this weapon's rendered model." Rather than duplicating a large, private, version-specific chunk of TACZ's own asset-loading and model-parsing pipeline (fragile in its own right, and guaranteed to drift out of sync with TACZ's actual behavior over time), MCPSkins locates the small number of internal fields/constructors it needs via Java reflection, once per session, and, for the full geometry-replacement path specifically (both the main model and the separate LOD model), hands the actual parsing back to TACZ's own code rather than re-implementing it. The result renders exactly as TACZ itself would render a "real" weapon with that model, because it is TACZ's own model-loading code doing the work.

The tradeoff is exactly what you'd expect: this is tied to the internal shape of this specific TACZ-1.21.1 fork build, not a stable public contract. If a future build of the fork renames or restructures the handful of internal fields this depends on, the affected feature, and only that feature, stops working, with a warning logged once rather than a crash. Each layer is independently optional and fails soft:

| If this internal detail changes upstream... | ...this stops working | Everything else keeps working |
|---|---|---|
| The weapon-display constructor/config shape | Full geo-model replacement and LOD replacement, both of them rebuild the same kind of instance | Texture, icon, and HUD re-skinning |
| The nested LOD config field, or its two sub-fields | LOD texture and LOD model replacement specifically | Full geo-model replacement for the main model, plus texture, icon, and HUD |
| The private texture field name | Falls back to a slower public getter (a known minor race-condition risk during resource reloads, logged once) | Everything else |
| The HUD texture field names | HUD icon overrides, both the normal and out-of-ammo variants | Everything else, texture, icon, geo-model, and LOD are all unaffected |
| The 2D icon field (name unverified, several candidates tried) | Icon overrides | Texture, HUD, and any geometry replacement |
| `sun.misc.Unsafe` being blocked by the JVM/environment | All texture/icon/HUD patching, and any geo-model or LOD replacement, all of it relies on the same low-level trick | Nothing, this would be unusual for a normal Minecraft install |

None of these failure modes crash the game or the server, each one degrades to "that particular visual layer stays stock" and logs a one-time warning explaining exactly what to check (all quoted verbatim in the FAQ above). If you're maintaining a fork or updating past a TACZ version bump and skins stop rendering correctly, start by reading whatever warning appeared once at startup, it names the exact class/field it went looking for.