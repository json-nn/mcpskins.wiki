# MCPSkins Wiki

MCPSkins is a NeoForge 1.21.1 add-on for **[TACZ-1.21.1](https://github.com/MUKSC/TACZ-1.21.1)** (the community NeoForge port of *Timeless and Classics Zero*) that adds a full weapon-skin system on top of it: reskinnable guns, an unlock/ownership system, a full-screen "Armory" catalog with a 3D preview, and an in-place skin picker built right into TACZ's own weapon refit screen.

If you've ever played a game with a gun-skin locker (Counter-Strike, Call of Duty, Fortnite...), this is that, but for TACZ.

This wiki is written for three kinds of readers, and you don't need to be a Java programmer for the first two:

- **Modpack / server owners** who just want to drop in some skins for their players.
- **Skin pack authors** who want to make and share their own skins, or ship them alongside a custom gun pack.
- **Contributors / advanced users** who want to know how the mod talks to TACZ under the hood (this is the only part that gets technical).

## What MCPSkins does, in one paragraph

A "skin" in MCPSkins is a re-texture (and, optionally, a full 3D model replacement) of an existing TACZ weapon or attachment. Skins never change *which* gun you're holding, your M4A1 is always the same M4A1, they only change how it looks. Players unlock skins one at a time (via commands, a physical "unlock" item, or a "fuse" reroll system), or get them from the start if the pack ships them as starter skins, and can then apply an owned skin to their weapon in-game, either through TACZ's own refit screen or through MCPSkins' own full-screen Armory (default hotkey **K**).

## Skin packs, no world or config screens required

Skins are added through skin packs: plain folders or `.zip` files you drop into a `mcpskins` folder that shows up next to your `mods` folder. No resource pack menu, no editing a world's data packs, no `pack.mcmeta`. Details on [Getting Started](01-Getting-Started).

## Where to go from here

| I want to... | Read this |
|---|---|
| Install MCPSkins and understand the basic requirements | [Getting Started](01-Getting-Started) |
| Build a skin pack: register a skin and give it art | [Making a Skin Pack](02-Making-a-Skin-Pack) |
| Change a weapon's actual shape or HUD icon, animate a texture, or add shader PBR maps | [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides) |
| Give skins to players, understand the fusion system | [Commands & Unlocking](04-Commands-and-Unlocking) |
| Understand what players actually see and click on, and how to reskin it | [In-Game UI](05-In-Game-UI) |
| Tweak button positions, fuse cost, permissions, etc. | [Configuration](06-Configuration) |
| Reskin a scope, grip or muzzle instead of a gun | [Attachment Skins](08-Attachment-Skins) |
| Show skin names and rarities in another language | [Translating a Skin Pack](09-Translating-a-Skin-Pack) |
| Understand why something silently isn't working, or how the mod works under the hood | [Troubleshooting & Internals](07-Troubleshooting-and-Internals) |

> **Note on the underlying mod ID.** Every internal reference in this wiki uses `mcpskins` as the mod's namespace (its ID), because that's the namespace used throughout the mod's own code and file paths. If your build renames the mod, swap the namespace accordingly everywhere you see `mcpskins:` below.

## The one core idea to keep in your head

Everything else in this wiki builds on a single design decision, so it's worth stating up front:

> **A skin never changes a weapon's `GunId`. It only changes what gets rendered.**

TACZ identifies a weapon by its `GunId` (e.g. `tacz:m4a1`) stored in the item's NBT/data. MCPSkins never touches that. Instead, it stores a *separate* value, which skin is currently applied, in its own data component, and swaps the rendered texture/model for that weapon at the last possible moment, right before it's drawn on screen. This is why re-skinning a weapon doesn't disturb attachments, ammo, upgrades, or anything else TACZ is tracking on that item stack.