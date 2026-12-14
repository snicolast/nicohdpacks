# Nico HD Packs

The art of the Nico native ports, kept apart from the games' code: HD
textures, HUD and text pictures, backdrops, menu pictures, music and sounds.
Each game has its own folder, laid out as the game's own folder is, and the
game downloads it when it is built.

| Folder | Game | Where it lands |
| --- | --- | --- |
| `nicotlw/` | Nico TLW | the game's folder (`textures/`, `res/menu/`, `res/sound/`, `res/preview/`) |
| `nicoswt/` | Nico SWT | the game's folder (`res/menu/`, `res/pad/`) |
| `nicosr2/` | Nico SR2 | the game's folder (`textures/`, `res/menu/`, `res/forest/`, `res/pad/`, `res/wheel/`) |
| `nicovc2/` | Nico VC2 | the game's folder (`textures/hud/`, `res/menu/`, `res/pad/`) |
| `nicosb/` | Nico SB | the game's folder (`textures/hud/`, `res/menu/`, `res/pad/`, `res/wheel/`) |

## How a game gets its pack

Each folder is published as a release of its own (`.github/workflows/packs.yml`):
`<folder>-<commit>`, named after the last commit that changed that folder, with
one file, `<folder>.zip`. So a game downloads only its own art. The game fixes
one release in its `third_party/deps.txt` (and in its `hub.toml`, for
NicoLauncher), with the file's SHA256; its `tools/pin_pack.py` writes both. Its
build downloads the zip, as it does NicoEngine, and copies it into the game's
folder. A new version of a pack reaches the players when the game is moved to
its newer release.

## Rules

- **Nothing taken from a ROM.** No extracted textures, models, music, sounds
  or anything made from them. Every file here is made for the ports.
- Files of others keep their own licenses and credits, next to them (for
  example `nicotlw/res/sound/CREDITS.md`, `nicoswt/res/pad/README.md`).
- The names of the games and their characters belong to their owners. This is
  an unofficial, non-commercial fan project, not affiliated with them.
