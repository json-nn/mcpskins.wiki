# Advanced Rendering Overrides

[Making a Skin Pack](02-Making-a-Skin-Pack) covers what most skins actually need: a registration entry, a texture, maybe a custom icon. This page is for going further: changing a weapon's actual shape or its animations, giving it a custom HUD icon, reskinning the separate low-detail model TACZ shows at a distance, animating any of its textures, or adding normal and specular maps for players running shaders. Everything on this page is optional, and everything fails quietly back to the base weapon's own asset if a file is missing or something doesn't line up. Adding none of it just means a skin behaves exactly as described on the previous page.

## Full geo-model replacement (advanced)

If you want a skin with an actual different shape, not just a different paint job (a different stock, a longer barrel, a molded-on scope), you need a full geometry replacement in addition to a texture swap.

> This depends on reflecting into TACZ-1.21.1's internal model-loading classes, and quietly falls back to texture-only if it can't find what it needs on your TACZ build. See [Troubleshooting & Internals](07-Troubleshooting-and-Internals) for how to check whether it's active. Don't be surprised if a first attempt just doesn't apply, check the log.

**Step 1: find the base weapon's real model location**

Every gun pack points a weapon at a model file through its own weapon config (the same config that defines animations, sounds and geometry). You need the exact value of that model reference, MCPSkins reads it directly rather than guessing.

Two ways to find it:

- **Preferred**: open the gun pack's resource pack, find the weapon's display/config JSON, and copy the exact value of its model field verbatim.
- **Fallback**: load into the game with any one geo-model skin already attempted (even a guess) and check the client log for a line starting with `[MCPSkins][diag] Base weapon's real model ResourceLocation:`. This prints the exact namespace and path MCPSkins read for whichever weapon first triggered the geo-model code path that session, once per session, not on demand, so treat it as a sanity check rather than a per-gun lookup tool.

This value comes in what this wiki calls "collapsed form": no `geo_models/` prefix, no `.json` suffix. For example, a weapon from the `create_armorer` gun pack (`base_gun: "create_armorer:cannon_40mm_salamander"`) might report `create_armorer:gun/cannon_40mm_salamander_geo`, shorthand for the file physically at `assets/create_armorer/geo_models/gun/cannon_40mm_salamander_geo.json`, not a literal path itself.

The namespace part of that value (`create_armorer` here) is the gun pack's own namespace, the same one that mod uses for all of its assets, and in practice it's the same namespace you already used before the `:` in `base_gun`. It has nothing to do with the individual weapon's own name, so don't expect it to change from one weapon to the next inside the same gun pack, every weapon that pack adds will report this same namespace, just with a different path after it. Still, always pull the exact value from step 1 rather than assuming, a gun pack is free to reference a model from a different namespace if it wants to.

**Step 2: name and place your skin's model file**

Given the base model's collapsed form `<namespace>:<dir>/<base_file_name>` and your skin's `id`, the model must physically exist at:

```
assets/<namespace>/geo_models/<dir>/<base_file_name>__skin_<sanitized_skin_id>.json
```

`<sanitized_skin_id>` is your skin's `id` with any `:` or `/` replaced by `_` (only relevant if the id has a namespace prefix).

For base model `create_armorer:gun/cannon_40mm_salamander_geo` and skin id `cannon_40mm_salamander_galaxy`:

```
assets/create_armorer/geo_models/gun/cannon_40mm_salamander_geo__skin_cannon_40mm_salamander_galaxy.json
```

Note this lives under the **gun pack's own namespace** (`create_armorer` here), not `mcpskins`, unlike the texture files on the previous page. Geometry has to sit at exactly this path, mirroring the base model's own location, so MCPSkins can find it on the server and hand it to TACZ's own model parser under the hood.

**The one hard requirement: matching bone names**

MCPSkins doesn't reimplement TACZ's model parser, it asks TACZ's own code to parse your file exactly like it would a real weapon, by building a copy of the base weapon's config with only the model field swapped. That means your file gets parsed with fully accurate engine behavior, but it also means **your replacement model's skeleton (bone names) has to match what the base weapon's animations expect.** If a bone the animation system looks for is missing, the skin fails to build safely, with a warning in the log, and falls back to the base geometry, rather than crashing anything.

**Everything else stays the base weapon's**

Animations, sounds and the base weapon's icon are untouched by a geo-model swap, only the shape changes. To change animations too, see [Custom animations](#custom-animations) below. Pair it with a texture from [Making a Skin Pack](02-Making-a-Skin-Pack#the-texture) so the new shape is also re-colored, a geo-only skin with no matching texture shows the new shape wearing the old weapon's texture.

The in-game Armory screen (see [In-Game UI](05-In-Game-UI)) marks any skin that loaded a geo-model override with a small badge, with a filter to show only those, handy for double-checking your own work after a `/reload`.

## Custom animations

A gun skin can bring its own animations, for example a flashier reload. They go in a dedicated folder, one file per skin:

```
assets/mcpskins/animations/skins/<base_gun, ":"->"/">/<skin_id>.animation.json
```

So skin `m4a1_spin` on `tacz:m4a1` uses `assets/mcpskins/animations/skins/tacz/m4a1/m4a1_spin.animation.json`. A skin id with its own namespace moves the file to that namespace, the same as its texture.

The file is a normal Bedrock animation file, the same format gun packs use in their own `animations/` folder. You only include the animations you want to change. Each one replaces the weapon's animation of the same name, and everything you leave out keeps playing as before. The easiest start is to copy the weapon's own animation file, keep only the entries you're changing (say `reload_tactical` and `reload_empty`), and edit those.

- Names must match the ones the weapon already uses, since TACZ picks animations by name. Open the gun pack's animation file to see them.
- Bone names must match the model the skin shows: the weapon's own, or the skin's geo-model if it has one. A track for a bone the model lacks is silently skipped. The two TACZ ports can ship different models for the same gun, so check the one you're actually running (see [Getting Started](01-Getting-Started#requirements)).
- Guns only. A weapon animated with glTF instead of Bedrock keeps its own animations, with one warning in the log.
- If TACZ can't load the result, the skin keeps the weapon's animations and the log says why.

Like the art, the file streams from the server, so `/reload` picks up edits. When it first arrives while you're holding the gun, the draw animation plays once.

## The HUD icon

TACZ shows a small icon in the bottom right of the screen while you're holding a gun: a plain silhouette of the weapon next to the ammo count. That's a separate image from both the 3D model's texture and the inventory icon, so neither file from the previous page touches it.

**Path**: same folder as the texture, same skin id, with `_hud` appended.

```
assets/mcpskins/textures/skins/tacz/m4a1/m4a1_cobra_hud.png
```

Keep the base weapon's aspect ratio (3:1), or it'll look squashed or stretched next to the ammo counter.

Optional. If it's missing, the base weapon's stock HUD icon stays, exactly like a missing `_icon.png` leaves the stock inventory icon.

There's also an "out of ammo" variant, shown in place of the normal HUD icon while the magazine is empty. Same idea, `_hud_empty` instead of `_hud`:

```
assets/mcpskins/textures/skins/tacz/m4a1/m4a1_cobra_hud_empty.png
```

Some base weapons don't define one of their own, in which case TACZ just tints the normal HUD icon red once you run dry instead of swapping to a different image. If you don't provide `_hud_empty.png` for your skin either, you get the same behavior: a red tint on your `_hud.png` when the mag is empty.

## Level of detail (LOD)

At a distance, and in third person, TACZ swaps to a separate, lower-detail model and texture for performance. This is a different pair of files from everything covered so far, and one thing is worth knowing up front: not every weapon has one. Whether it does is decided by the gun pack, not by MCPSkins, so if the base weapon never set one up, there's nothing here to override, and adding these files won't do anything.

Every weapon in TACZ's own default gun pack has one, so this is worth doing if you're skinning one of those. A third-party gun pack might not bother.

**Finding out whether it applies, and where the base files live**

Open the gun pack's own display JSON for the weapon (the same file that defines the model, the HUD icon, and the animations) and look for a `"lod"` block:

```json
"lod": {
  "model": "tacz:gun/lod/kar98",
  "texture": "tacz:gun/lod/kar98"
}
```

If that block is missing entirely, stop here, this weapon has no LOD to skin. If it's there, `model` and `texture` are your starting points for the two overrides below.

**The texture**

Same idea as the HUD icon: an extra file, this time with `_lod` appended, sitting right next to your main skin texture.

```
assets/mcpskins/textures/skins/tacz/kar98/kar98_golden_lod.png
```

Optional, and independent from your main texture. You can reskin the close-up model without touching the LOD, or reskin the LOD without touching the close-up model, whichever makes sense for the skin.

**The model**

For an actual shape change at a distance, not just a different paint job, place a geo-model file next to the base weapon's own LOD model, the exact same naming scheme as the main geo-model override above, just anchored to the LOD path instead of the main one.

Given a base LOD model of `tacz:gun/lod/kar98` and a skin id of `kar98_golden`:

```
assets/tacz/geo_models/gun/lod/kar98__skin_kar98_golden.json
```

This lives under the gun pack's own namespace, same as the main geo-model override, not under `mcpskins`.

**One thing that's actually easier here than the main model**

The main geo-model replacement has one hard requirement: the replacement's bone names have to match what the base weapon's animations expect, or it fails to build. The LOD model has no such requirement, it isn't animated the same way, TACZ just needs a valid model and texture pair, nothing about bones. If something's wrong with your LOD model, it simply doesn't get built, and TACZ falls back to rendering the full-detail model at every distance for that skin. You lose the performance benefit, nothing crashes and nothing needs urgent fixing.

**Testing it**

The obvious trap: if you're checking your work by looking at the gun in your own hands, you'll never see the LOD, first-person view never uses it. Step back and look at another player holding it, or drop the weapon on the ground and back away, or ask someone else to check for you.

## Animated textures

Any skin texture can animate, using the same `.png.mcmeta` file a resource pack would use. Put the frames in one image and drop a metadata file next to it:

```
assets/mcpskins/textures/skins/tacz/ak47/ak47_spectrum.png
assets/mcpskins/textures/skins/tacz/ak47/ak47_spectrum.png.mcmeta
```

```json
{
  "animation": {
    "frametime": 2,
    "interpolate": true
  }
}
```

The frames stack vertically in the `.png`, so an eight frame animation of a 256x256 texture is one 256x2048 image. That is the vanilla layout and vanilla defaults apply: frames are square at `min(width, height)` unless you say otherwise, they play in order, and each holds for `frametime` ticks.

| Field | Default | Meaning |
|---|---|---|
| `frametime` | `1` | ticks each frame holds |
| `interpolate` | `false` | blend between frames instead of cutting |
| `width`, `height` | square | frame size, needed only for non-square frames |
| `frames` | all, in order | explicit order, as indices or `{"index": n, "time": t}` |

This works on **every** skin texture: weapons and attachments, the UV texture, the inventory icon, the HUD icon and the LOD texture. Animate the icon and the texture together and the item animates in the inventory and in the world at once.

Nothing about this changes the client-side story. The `.mcmeta` is delivered over the network with the texture it belongs to, so players still install nothing.

**If the frame size does not divide the image, or a frame index is out of range,** the texture is drawn static and one line explains why in the log. The animation is never a hard failure.

**Cost.** A frame change copies one frame into the live texture, so an animation is roughly the price of its frame size, not its whole strip. `interpolate` re-uploads every tick instead of only on a frame change, so use it on small textures (icons, attachment UVs) more freely than on a 512x512 weapon sheet.

## Shader PBR (normal and specular maps)

If your players run a shader mod, a skin can ship LabPBR normal and specular maps and they work
with nothing installed on the client, exactly like the texture itself.

```
assets/mcpskins/textures/skins/tacz/ak47/ak47_cobra.png      the skin
assets/mcpskins/textures/skins/tacz/ak47/ak47_cobra_n.png    normal map
assets/mcpskins/textures/skins/tacz/ak47/ak47_cobra_s.png    specular map
```

The naming is the ordinary shader convention: the texture's name plus `_n` or `_s`. That applies
to every texture a skin can have, so `ak47_cobra_icon_n.png` is the normal map for the icon.

**Channel packing is [LabPBR](https://shaderlabs.org/wiki/LabPBR_Material_Standard)**, the same
standard resource packs use. Nothing here is MCPSkins-specific, so a map authored for a normal
resource pack drops straight in:

| Map | R | G | B | A |
|---|---|---|---|---|
| `_n` | normal X | normal Y | ambient occlusion | height |
| `_s` | perceptual smoothness | F0 / metalness | porosity or subsurface scattering | emission |

### What it needs

- **A shader mod on the client** (Iris or Oculus) with a shader pack loaded. Without one these
  files are never even downloaded, so they cost nothing for players who run no shaders.
- **Resource pack PBR enabled in the shader pack.** This trips people up: most packs default to
  their own generated PBR and ignore resource pack maps until you turn it on. In Complementary
  the setting is `RP_MODE`, and it has to be `2` or higher. Other packs name it differently,
  usually somewhere under a "Material" or "Resource Pack" settings screen.

If either is missing the skin still renders normally, just without the extra maps.

### Sizes

The maps are ordinary PNGs and go over the same delivery channel as everything else, which caps a
single file at 16 MB compressed. A 1024x1024 pair is comfortably inside that. They are fetched
once per skin per session, only for players who can actually use them, and only for skins that
are actually looked at.

### Animated PBR maps

A PBR map can be an animated strip with its own `.png.mcmeta`, the same as any other texture. Keep
the frame count and timing identical to the texture it belongs to, or the maps will drift out of
step with the colours they describe.

## Summary table

| Asset | Required? | Namespace | Path |
|---|---|---|---|
| Geo-model | No, only for a full shape change | The gun pack's own namespace | `geo_models/<base model's dir>/<base model file>__skin_<skin_id>.json` |
| Animations | No, guns only | Same as texture | `animations/skins/<base_gun, ":"->"/">/<skin_id>.animation.json` |
| HUD icon | No | Same as texture | `textures/skins/<base_gun, ":"->"/">/<skin_id>_hud.png` |
| HUD icon, out of ammo | No | Same as texture | `textures/skins/<base_gun, ":"->"/">/<skin_id>_hud_empty.png` |
| LOD texture | No, and only if the base weapon has an LOD | Same as texture | `textures/skins/<base_gun, ":"->"/">/<skin_id>_lod.png` |
| LOD model | No, and only if the base weapon has an LOD | The gun pack's own namespace | `geo_models/<base LOD model's dir>/<base LOD model file>__skin_<skin_id>.json` |
| Animation metadata | No, one per texture you want animated | Same as the texture it names | `<any texture above>.png.mcmeta` |
| Normal map (shader PBR) | No | Same as the texture it names | `<any texture above>_n.png` |
| Specular map (shader PBR) | No | Same as the texture it names | `<any texture above>_s.png` |

Next: [Commands & Unlocking](04-Commands-and-Unlocking), getting these skins into players' hands.