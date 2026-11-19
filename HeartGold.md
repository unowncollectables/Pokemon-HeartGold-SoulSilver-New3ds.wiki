# HeartGold — experimental

HeartGold is built from your own supported US HeartGold dump as a separate game. Its first full build compiled, linked, and packaged with the Ho-Oh banner. **A console playtest and emulator playtest are still pending in the current documentation.** SoulSilver’s hardware results do not establish HeartGold compatibility.

## Separate installation

- Folder: `sdmc:/3ds/heartgold3ds/`.
- ROM: `heartgold.nds`; save: `heartgold.sav`.
- Program: `heartgold3ds.3dsx` or `heartgold3ds.cia`.
- HOME Menu title: `000400000F7D4100` (`CTR-H-HG3D`).
- Settings and hunt statistics: its own `config.txt` and `hunt.txt`.

SoulSilver stays in its own folder and uses title `000400000F7D4000`. Both can be installed together.

## Build and launch

On Windows select your HeartGold ROM in Pokémon 3DS Builder. For Linux or WSL, from the source checkout:

```sh
bash scripts/hg_build.sh /path/to/HeartGold.nds
make -C heartgold3ds/full
make -C heartgold3ds/full cia
```

Put the ROM in the folder above. For Homebrew Launcher put the `.3dsx` in `sdmc:/3ds/`. For HOME Menu put the `.cia` in `sdmc:/cias/` and install with FBI or New3DS FBI’s **Update my Pokemon ports**.

The banner takes Ho-Oh from your ROM at build time and falls back to a flat banner if its check fails. [The full build guide](docs--BUILDING) covers supported ROM checks and separate build trees.
