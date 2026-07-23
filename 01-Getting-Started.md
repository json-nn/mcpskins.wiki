# Getting Started

## Requirements

- **Minecraft 1.21.1**, **NeoForge**.
- **[TACZ-1.21.1](https://github.com/MUKSC/TACZ-1.21.1)**, the community NeoForge fork/port of TACZ that MCPSkins is built against. This is *not* the same as any official Fabric/Forge build of TACZ; MCPSkins reaches into this fork's internals via reflection (more on that in [Troubleshooting & Internals](06-Troubleshooting-and-Internals)), so results on a different TACZ build aren't guaranteed.
- At least one TACZ gun pack that adds the weapons you want to skin. MCPSkins doesn't add any guns itself, it re-skins whatever `tacz:modern_kinetic_gun` items already exist in your world.

## Installing

Drop the mod jar in `mods/` next to TACZ and its gun pack(s), same as any other NeoForge mod. There's nothing to configure to get it running, it works with zero setup, showing zero skins, until you add some.

## The `mcpskins` folder

The first time you launch with the mod installed, a folder named `mcpskins` appears right next to your `mods`, `saves` and `resourcepacks` folders. This is where skin packs live.

Drop a plain folder or a `.zip` file straight into `mcpskins`, and it's loaded automatically, no need to open a Resource Packs menu, no need to already have a world created, nothing to enable by hand. Each folder or zip inside `mcpskins` is treated as one independent skin pack, and you can have as many as you like sitting there side by side.

If a pack you just added doesn't show up, a resource reload (`F3+T`) picks up new textures/models, and `/reload` (or restarting your world) picks up new skin registrations. A full relaunch always works too if you'd rather not think about which one you need.

> **Dedicated servers.** Skin registrations (the JSON side of a pack) load server-side, so a dedicated server needs the same pack folder or zip dropped into its own `mcpskins` folder as well, not just the client's. Textures and models only matter on the client.

## What a skin pack is made of

A skin pack is just a folder or zip containing an `assets/` folder, a `data/` folder, or both, laid out exactly like a normal resource pack and datapack would be, just merged together under one root instead of split into two separate installs. No `pack.mcmeta` needed, MCPSkins supplies that itself.

Building a skin normally involves two pieces, plus an optional third:

1. **A registration entry**, a small JSON file under `data/` that defines the skin: its ID, display name, color, and some optional metadata (rarity, collection, description, "NEW" badge). Covered in [Making a Skin Pack](02-Making-a-Skin-Pack).
2. **A texture file**, the actual re-painted `.png` for the weapon, under `assets/`. Without this, a registered skin exists (players can own it, see it in menus) but visually looks identical to the base weapon.
3. *(Optional)* **A geo-model file**, a full replacement 3D model for skins that change the weapon's actual shape, not just its paint job.

All three are covered together on the next page, since in practice you build them as one pack.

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