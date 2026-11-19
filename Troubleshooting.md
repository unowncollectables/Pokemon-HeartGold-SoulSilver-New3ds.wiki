# Troubleshooting

## The game will not start

Check the console model, installed program, supported US dump, filename, and game folder. SoulSilver expects `sdmc:/3ds/soulsilver3ds/soulsilver.nds`; HeartGold expects `sdmc:/3ds/heartgold3ds/heartgold.nds`. Install the CIA after copying it, or launch the `.3dsx` through Homebrew Launcher.

## Build stops or a feature says a hook is missing

Use [the build guide](docs--BUILDING). Read the first failing compiler/hook message. After updating source, run the game-build step before linking: new patches cannot appear in old game objects through a platform-only link. Copied generated trees may contain absolute paths to another checkout; regenerate them in the correct location.

## Text is missing or doubled

Turn **Settings → Display → Sharp game text** off and check whether the original text returns. Include the log and a screenshot in a report. Panel/menu sharp text is a separate setting.

## Settings or performance differ after updating

Old settings override fresh defaults. Close the game and back up `config.txt` before resetting it as described in [Controls and settings](Controls-and-Settings). Keep the save in place. The tuned performance setup is built in. A busy scene or first map visit can still dip.

## Save missing or damaged

Stop and preserve the game folder before relaunching. Follow [Saves and backups](Saves-and-Backups). Work on copies. Never upload a save just to make an ordinary bug report.

## Online or local connection fails

Check LOCAL versus ONLINE and the chosen server. Local mode connects ports using native 3DS wireless, not DS cartridges. Service availability can differ for GTS and Mystery Gift. See [Wireless and online](Wireless-and-Online) and preserve profile files before changing them.

## Report a bug

Use [the bug report form](https://github.com/unowncollectables/Pokemon-HeartGold-SoulSilver-New3ds/issues/new/choose). Include the console model, SoulSilver or HeartGold, build/run ID from the log, exact steps, what happened, and any relevant screenshot. Copy `log.txt` or `log_crash.txt` from that game’s folder before launching again, since a new run replaces `log.txt`. Review logs for personal details before sharing. Do not attach ROMs, extracted assets, game packages, or private save files.

[Discussions](https://github.com/unowncollectables/Pokemon-HeartGold-SoulSilver-New3ds/discussions) is available for general questions. [The security policy](github--SECURITY) explains reporting security issues.
