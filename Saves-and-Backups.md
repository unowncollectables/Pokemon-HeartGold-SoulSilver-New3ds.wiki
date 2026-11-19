# Saves and backups

The save is a raw **512 KiB `.sav`**, compatible with a DS cartridge or R4-style flashcart. Save round-trips have been exercised on SoulSilver hardware. Always keep an independent copy off the SD card.

## Import or export

1. Close the game before copying files.
2. Copy your existing port save and the incoming save somewhere safe.
3. To import SoulSilver, copy a compatible raw save to `sdmc:/3ds/soulsilver3ds/soulsilver.sav`. There is no import menu or conversion step for a compatible raw save.
4. To export, copy that file off the SD card. Use your save manager’s normal process to restore it to a cartridge.

HeartGold uses `sdmc:/3ds/heartgold3ds/heartgold.sav`. Do not swap game names or folders accidentally. A save-check tool can read a copy: `python3 tools/ss_savecheck.py /path/to/copy.sav`.

## Files in the game folder

- `soulsilver.nds`: your US ROM, read by the game.
- `soulsilver.sav`: the live save.
- `soulsilver.sav.bak1`: the single automatic backup; current release notes describe backups at launch, after in-game saves, and at exit. A failed backup write preserves the existing backup.
- `config.txt`: settings.
- `hunt.txt`: separate hunt statistics.
- `starme-wfc-*.bin`: per-trainer StarMe network profiles, separate from the save.
- `log.txt`: current run log; `log_crash.txt`: preserved crash log.

HeartGold uses its own folder and `heartgold.nds` / `heartgold.sav` names.

## Recover from a backup

Close the game. Copy the entire game folder off the SD card before relaunching. Preserve the live save and `.bak1` under distinct names. Work on copies; inspect a backup before copying it over the live `.sav`. Keep the untouched originals so a recovery attempt cannot overwrite the only remaining copy.

Automatic backup files can be replaced by later sessions; they do not replace an independent backup. Older documents mention eight rotating backups; current main uses one `.bak1`.
