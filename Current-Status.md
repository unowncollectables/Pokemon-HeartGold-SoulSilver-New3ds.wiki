# Current status

This is an active homebrew project, not a finished retail release. This summary follows main `98cfe18` on 19 November 2026.

## Exercised on SoulSilver hardware

Core gameplay, stereo 3D, save round-trips, local Union Room trading, the original GTS path, WFC Mystery Gift downloads, and Pokéwalker send/return have hardware results. Overworld performance is about 60 fps in mono and close to it in stereo 3D. Busy scenes, battles, fades, and first map loads can dip. Title Lugia remains at 30 fps.

## Recent features needing broader hardware coverage

Sharp game text and panel text, refreshed finder LIST layout, the tabbed Y battle companion, map navigation improvements, visible wild behavior changes, and newer StarMe flows have varying build/emulator checks. These are not blanket hardware certifications. The current handoff records the exact evidence and outstanding checks.

Main also includes the redesigned ZR Hunt Stats overlay, with species pinning, browsing and counter reset. The handoff records host test coverage for pinning. The updated overlay still needs a build and device test.

## Known limits and remaining work

- Poké Ball opening can show a double image with the 3D slider up.
- Wide FX is expensive; keep it off.
- Some screens retain older DS fill in Wide View: Pokéathlon, Photo Album, Hall of Fame, evolution, and Battle Frontier.
- Union Room battles need a two-console test.
- Wi-Fi Club minigames stop; Wi-Fi Plaza shows a closed message.
- HeartGold needs runtime and hardware validation of its own.
- StarMe live GTS deposit/pickup and hardware re-entry remain open.
- New upstream backports and reset teardown fixes have pending device checks documented in the handoff.

## Detailed records

- [Current handoff and exact testing status](Current-Handoff)
- [Changelog](docs--CHANGELOG) and [release notes](docs--RELEASE-NOTES)
- [Roadmap](docs--ROADMAP)
- [Troubleshooting and reporting](Troubleshooting)

Historical research is under [Documentation library](Documentation-Library). Archived status statements describe their original dates.
