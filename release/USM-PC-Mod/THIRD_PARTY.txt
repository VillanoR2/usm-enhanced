# Third-party credits

[Leer en español](THIRD_PARTY.md)

This repository contains original code and the third-party materials listed
here. Their licenses permit redistribution.

## UltimateSpiderMan.FusionFix (ThirteenAG)

- Project: WidescreenFixesPack, in `source/UltimateSpiderMan.FusionFix`
  (https://github.com/ThirteenAG/WidescreenFixesPack).
- License: GNU General Public License v3.0.
- Used for the addresses and approach behind the draw distance changes
  (`src/bootstrap/draw_distance.hpp`) and expanded city streaming
  (`src/bootstrap/streaming.hpp`, adapted from `ExtremeDrawDistance.ixx`).
  The repository is distributed under GPL-3.0.

## Kenney – Input Prompts 1.5

- Author: Kenney (https://kenney.nl/assets/input-prompts).
- License: Creative Commons Zero (CC0 1.0), public domain.
- Used for the PlayStation and Xbox icons in `src/input/pad_icons.bin`.
  The script `tools/make_pad_atlas.py` crops them, scales them to 64 pixels,
  and adds an outline. Credit is optional under CC0. Thank you, Kenney!

## Game files

You supply Ultimate Spider-Man game files from your own copy. This project
ships no executables, textures, audio, text, or extracted data from either
the PC or PS2 game. See [Requirements](README.en.md#requirements).
