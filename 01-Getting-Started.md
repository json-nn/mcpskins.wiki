# Getting Started

## Requirements

- **Minecraft 1.21.1**, **NeoForge**.
- **TACZ for NeoForge 1.21.1**, either of the two ports. The same MCPSkins jar runs on both:
  - the community port, [MUKSC/TACZ-1.21.1](https://github.com/MUKSC/TACZ-1.21.1), 1.1.7 or newer;
  - the official port, [MCModderAnchor/TACZ](https://github.com/MCModderAnchor/TACZ/tree/1.21.1) (branch `1.21.1`), 1.2.0 or newer.

  MCPSkins reaches into TACZ's internals via reflection (more on that in [Troubleshooting & Internals](07-Troubleshooting-and-Internals)), so other TACZ builds aren't guaranteed to work.

  The two ports don't always ship the same model for the same gun. The official 1.2.0 M4A1, for example, has different bones and a different texture layout from the MUKSC one. A texture, model or animation made for one port's version of a gun may not fit the other's, so a pack for both needs its own copy for each.
- At least one TACZ gun pack that adds the weapons you want to skin. MCPSkins doesn't add any guns itself, it re-skins whatever `tacz:modern_kinetic_gun` items already exist in your world.

## Installing

Drop the mod jar in `mods/` next to TACZ and its gun pack(s), same as any other NeoForge mod. There's nothing to configure to get it running, it works with zero setup, showing zero skins, until you add some.

## The `mcpskins` folder

The first time you launch with the mod installed on whatever's actually running the world, a dedicated server, or your own game if you're hosting, a folder named `mcpskins` appears right next to `mods`, `saves` and `resourcepacks`. This is where skin packs live, and it's the only place they need to live.

Drop a plain folder or a `.zip` file straight into `mcpskins`, and it's loaded automatically, no need to open a Resource Packs menu, no need to already have a world created, nothing to enable by hand. Each folder or zip inside `mcpskins` is treated as one independent skin pack, and you can have as many as you like sitting there side by side.

If a pack you just added doesn't show up, `/reload` (or restarting the world) picks up everything at once, the skin registration and the art both, since both live in the same place now. Nothing extra is needed on the client side.

> **A skin pack is a server-side thing.** Only the machine actually hosting the world needs a `mcpskins` folder: a dedicated server, or your own PC if you're playing singleplayer or hosting a LAN game (singleplayer counts, since it's quietly running its own server underneath). A player just connecting to your server never needs a copy of anything, art streams to their client automatically the moment they'd actually see it in-game, and there's no folder to hand out or keep in sync. See [Troubleshooting & Internals](07-Troubleshooting-and-Internals#packs-do-not-live-on-the-client) if you want the mechanics of how that streaming works.

## What a skin pack is made of

A skin pack is just a folder or zip containing an `assets/` folder, a `data/` folder, or both, laid out exactly like a normal resource pack and datapack would be, just merged together under one root instead of split into two separate installs. No `pack.mcmeta` needed, MCPSkins supplies that itself.

Building a skin normally involves two pieces:

1. **A registration entry**, a small JSON file under `data/` that defines the skin: its ID, display name, color, and some optional metadata (rarity, collection, description, a "NEW" badge). Covered in [Making a Skin Pack](02-Making-a-Skin-Pack).
2. **A texture file**, the actual re-painted `.png` for the weapon, under `assets/`. Without this, a registered skin exists (players can own it, see it in menus) but visually looks identical to the base weapon.

Both are covered together on the next page, since in practice you build them as one pack. Past the basics there's a whole extra layer of optional stuff: a custom inventory icon, a full 3D model swap, a custom HUD icon, a different look at a distance. That's its own page for once you're ready to go further: [Advanced Rendering Overrides](03-Advanced-Rendering-Overrides).

## A minimal working example

Before diving into the full schema, here's the smallest possible skin, front to back, so you have something to compare against later. This whole folder would sit directly inside `mcpskins/`:

```
mcpskins/
└── my_first_pack/
    ├── data/
    │   └── mypack/
    │       └── skins/
    │           └── m4a1.json          <- registers the skin(s) for tacz:m4a1
    └── assets/
        └── mcpskins/
            └── textures/
                └── skins/
                    └── tacz/
                        └── m4a1/
                            └── m4a1_cobra.png   <- the re-texture itself
```

`data/mypack/skins/m4a1.json`:

```json
{
  "base_gun": "tacz:m4a1",
  "skins": [
    {
      "id": "m4a1_cobra",
      "name": "Cobra",
      "label_color": "0xFF5533"
    }
  ]
}
```

That's a complete, working skin. Once loaded, `m4a1_cobra` shows up as an ownable skin for `tacz:m4a1`, and once a player owns and equips it, their M4A1 renders with `m4a1_cobra.png` instead of the stock texture. The next page goes through every field and file location in detail.