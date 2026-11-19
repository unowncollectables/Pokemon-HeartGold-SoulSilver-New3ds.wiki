# Getting started

## Requirements

- New Nintendo 3DS, New 3DS XL, or New 2DS XL with custom firmware. Older 3DS models are not the supported target. Stereo 3D needs a console with a 3D screen.
- Your own supported US SoulSilver dump, or US HeartGold dump for that build.
- Your console’s SD card. Copy any existing save off the card before installing or updating.

## Build on Windows

Download [Pokémon 3DS Builder](https://github.com/unowncollectables/patch-builder/releases/latest), open it, and choose your US `.nds` dump. SoulSilver and HeartGold can be built in the same run. The builder sets up the toolchain and can copy the results to the SD card. CIA files go in `cias/` for installation.

The repository provides source and tooling. It does not distribute game ROMs or prebuilt game packages.

## Install SoulSilver

1. Put your ROM at `sdmc:/3ds/soulsilver3ds/soulsilver.nds`.
2. For Homebrew Launcher, put `soulsilver3ds.3dsx` in `sdmc:/3ds/`.
3. For HOME Menu, put `soulsilver3ds.cia` in `sdmc:/cias/` and install it with FBI. In [New3DS FBI](https://github.com/unowncollectables/New3DS-FBI), use **Update my Pokemon ports** and confirm the install.
4. To bring an existing save, close the game and follow [Saves and backups](Saves-and-Backups).

SoulSilver’s HOME Menu title is `000400000F7D4000`. [HeartGold](HeartGold) has separate files and a separate title.

## Update an existing installation

Back up the game folder first, especially the `.sav`. Rebuild from current source using the builder and install the new program. Keep your ROM and save in place. Existing settings take priority over new defaults; see [Controls and settings](Controls-and-Settings).

For manual Linux/WSL builds, use [the complete build guide](docs--BUILDING) and [toolchain setup](docs--SETUP). When updating a source checkout, rerun the game-build script before linking so new hooks are included.
