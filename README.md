# Kirby and the Forgotten Land, Switch 2 Edition: 21:9 mod (WORK IN PROGRESS)

> **This mod is not release quality.** It is experimental and was tested only on one
> setup: the Lichii emulator on Linux with a 3440×1440 monitor, using a small save file early in the game.
> Expect visual glitches, things that run too fast or too slow, and possibly crashes or soft-locks.
> Back up your save before you use it. Bug reports are welcome.

Target: **Kirby and the Forgotten Land – Nintendo Switch 2 Edition + Star-Crossed World**,
title `04004D300C5AE001`, version **1.1.0** (exefs build id `395FC326C2E5B165…`).
It will not work on the Switch 1 version (`01004D300C5AE000`) or on other versions.

## What it does

21:9 aspect ratio: renders 1920×804 (handheld) instead of 1920×1080, widens the 3D camera and UI camera from 16:9 to 3440/1440, scales full-screen UI pictures to cover the wider screen, and moves the HUD corner groups out to the 21:9 edges. Set the emulator's aspect ratio to **Stretch to Window**.

## Install (Lichii / yuzu-family emulators)

1. Copy the folder from `mods/` into the game's mod directory, for example
   `~/.local/share/lichii/load/04004D300C5AE001/`.
2. Set the emulator's aspect ratio to **Stretch to Window**.

Works on its own or together with the [High FPS mod](https://github.com/J5Casey/kirby-ns2-high-fps).

## Known issues / not done
- 21:9 is tuned for 3440×1440 (aspect 2.3889). Other ultrawide resolutions are untested.
- Loading screens and stage title cards use a fixed 16:9 black backdrop, so the world shows only in thin strips at the edges. The stage-select card is a 16:9 panel with blurred sides. The attract movie is pillarboxed.
- Figure Collection: the background doesn't reach the edges, and next-page cards peek in at the sides.
- HUD-to-edges is checked in town, on the world map, in the pause menu, Collection, Stage List and the title screen. Not yet checked: every in-stage HUD, file select, the co-op player 2 panel.
- Docked mode had only a light test.
- Touch input with 21:9 is untested.

## Credits
- Inspired by Fl4sh9174's Switch 1 mod pack for Kirby and the Forgotten Land (21:9). This mod was
  written separately for the Switch 2 Edition executable. No code from that pack is included.
- [Lichii](https://github.com/zortos293/Lichii), the emulator used for development and testing.

## Legal
No game code or data is distributed here, only patch offsets and replacement instructions. Kirby and the Forgotten Land is © Nintendo / HAL Laboratory.

## License
GPL-3.0-or-later. See [LICENSE](LICENSE).
