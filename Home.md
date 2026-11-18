# MCPSkins Wiki

MCPSkins is a NeoForge 1.21.1 add-on for *Timeless and Classics Zero*. It runs on both NeoForge ports of TACZ, the community **[MUKSC](https://github.com/MUKSC/TACZ-1.21.1)** one and the **[official](https://github.com/MCModderAnchor/TACZ/tree/1.21.1)** one. It adds a skin system on top of it: reskinnable guns and attachments, unlock and ownership tracking, a full-screen Armory with a 3D preview, and a skin picker built into TACZ's own refit screen. If you have played a game with a gun-skin locker, this is that, for TACZ.

Skins come from skin packs: folders or `.zip` files dropped into a `mcpskins` folder next to `mods`. No resource pack menu, no world data packs, no `pack.mcmeta`. See [Getting Started](01-Getting-Started).

## The one idea to keep in your head

> **A skin never changes a weapon's `GunId`. It only changes what gets rendered.**

TACZ identifies a weapon by its `GunId`, stored on the item. MCPSkins never touches that. It keeps which skin is applied as a separate value and swaps the rendered texture or model at the last possible moment before drawing. That is why reskinning never disturbs attachments, ammo, upgrades, or anything else TACZ tracks on the stack.

Players unlock skins one at a time through commands, a physical unlock item, or the fuse reroll system, or start with them if a pack ships them as starter skins. They apply an owned skin through TACZ's refit screen or through the Armory, default hotkey **K**.

## Where to go from here

| I want to... | Read this |
|---|---|
| Install it and check the requirements | [Getting Started](01-Getting-Started) |
| Build a skin pack: register a skin, give it art, add rarities, translate it | [Making a Skin Pack](02-Making-a-Skin-Pack) |
| Change a weapon's shape or HUD icon, animate a texture, add shader PBR maps | [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides) |
| Give skins to players, understand fusing | [Commands & Unlocking](04-Commands-and-Unlocking) |
| See what players click on, and reskin the UI itself | [In-Game UI](05-In-Game-UI) |
| Tweak button positions, fuse cost, permissions | [Configuration](06-Configuration) |
| Work out why something silently is not working, or how the mod talks to TACZ | [Troubleshooting & Internals](07-Troubleshooting-and-Internals) |
| Skin an attachment, or a knife or grenade from another TACZ addon | [Skinning Other Items](08-Skinning-Other-Items) |
| Drive unlocks, equipping and fusing from scripts or another mod | [Scripting with KubeJS](09-Scripting-with-KubeJS) |

> **On the mod ID.** Everything here uses `mcpskins` as the namespace, because that is what the mod's own code and paths use. If your build renames the mod, swap it wherever you see `mcpskins:`.
