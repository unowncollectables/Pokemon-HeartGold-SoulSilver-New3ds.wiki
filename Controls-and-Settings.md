# Controls and settings

## Settings menu

Open with **L + R + Y**, or hold the top-left corner of the touch screen.

- Browse tabs with L/R or touch. The player tabs are Display, 3D, Input, Battle, Play, and Setup.
- Select a row with up/down; change it with left/right or A.
- Close with B, START, or L + R + Y to apply and save to `config.txt`.

Debug and Render tabs were removed. The tested performance setup is built in.

## Map and battle tools

- The touch-screen Pokégear provides map, party, bag, phone, and radio panels.
- Pan the map; use `-` and `+` for zoom. Tap a species in a location’s wild list for encounter pins and time filters. LIST shows locations and encounter-slot chances. AREAS tracks recognized sub-area visits separately from the save.
- Press **Y in battle** for the tabbed information overlay. Tap or swipe between available info, catch, hunt, damage, and trainer-party pages. The battle keeps running.
- FIGHT offers move-effectiveness hints. Optional tools include Tap to Fly, roamer sprites, breeding progress, and the Contest helper.
- Press **ZR in the field** for Hunt Stats. The latest overlay has Hunt, Totals, Top, Recent, and Shiny pages. On Hunt, use up/down or swipe to choose a species. X pins or unpins it, Y lets you browse all species, and tapping Reset twice clears that species’ counters. Hunt stats are stored separately in `hunt.txt`. The latest overlay still needs a device check.

## Current fresh-setup defaults

Wide layouts, sharp panel text, sharp game text, seasonal trees, fast tab swaps, and 60 fps field are on. Alive wild Pokémon starts at ON + TOWNS. Finder, Tap to Fly, roamer sprites, Contest helper, breeding tab, reusable TMs, event Pokémon without the event flag, hunt stats, damage check, and Pokéwalker start on. Map zoom is 1X; 3D strength is 1X. Wireless is ONLINE and the GTS server picker is on. FPS counter is on; log detail is SHORT.

**Ambient Weather currently defaults OFF until it is fixed.** It is separate from seasonal trees. Some gallery captures enable it to show the effect.

Saved `config.txt` values override defaults. Normal player choices belong in the settings menu. To reset an older configuration, close the game, back up `config.txt`, remove it from that game’s folder, and relaunch. Keep the `.sav` in place.

[Full technical settings reference](Full-Settings-Reference) includes legacy keys and historical notes; it is not a list of settings players need to edit. [The source README](Project-Overview) records the current default table.
