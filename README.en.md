# Ultimate Spider-Man Enhanced (PC)

[Leer en español](README.md)

An unofficial mod for **Ultimate Spider-Man** (Activision, 2005, PC version
1.0) that brings elements of the PS2 version to PC. It adds modern controller
support with matching button prompts, a more active city with longer draw
distances, PS2-style shadows, configurable display modes and resolutions,
and stability fixes. It also supports English voices with Spanish text on
compatible copies. The graphical installer detects your game installation,
checks your PC, and lets you adjust each option.

> This fan project is unaffiliated with Activision, Marvel, Treyarch, and Sony.
> Ultimate Spider-Man and its trademarks belong to their respective owners.

## Requirements

| What you need | Required? | How it is used |
|---|---|---|
| Your own legally purchased copy of Ultimate Spider-Man for PC, version 1.0, already installed | Yes | The installer backs up and patches your `USM.exe` and adds the mod's DLLs. |
| An ISO from your own PS2 copy of Ultimate Spider-Man | No | The installer can extract the original PS2 shadow and mask textures into your game folder. It only reads the ISO. The mod generates equivalent textures when no ISO is provided. |

The repository contains the mod's code and original or freely licensed
artwork. You supply the game executable and assets.
See [third-party credits](THIRD_PARTY.en.md).

## Install

1. Get the package from [Releases](https://github.com/VillanoR2/usm-enhanced/releases)
   or download the files in [`release/USM-PC-Mod`](release/USM-PC-Mod).
2. Extract the ZIP if you downloaded one, then run `Instalar-USM-Mod.exe`.
   The installer requests administrator privileges because the game is often
   installed in Program Files.
3. Follow the installer prompts and launch the game as usual. Run the same
   installer again to change settings or uninstall. The Spanish options
   **Cambiar solo los ajustes** and **Desinstalar** mean “Change settings
   only” and “Uninstall.”

See the [English user guide](docs/LEEME.en.txt) for more details.

## Features

- English voices with Spanish or original text. The installer detects
  English-only and multilingual editions and uses the languages available in
  your copy.
- DualSense, DualShock 4, Xbox, and other XInput-compatible controllers, with
  PS2 button layouts and prompts that match your controller. Keyboard and
  mouse prompts are drawn in-game.
- Up to six times the draw distance with gradual fade-in, 32 loaded city
  zones instead of 8, and more pedestrians and traffic visible farther away.
- Windowed, borderless windowed, and fullscreen modes with configurable
  resolution.
- PS2-style shadows and masks, anisotropic filtering, and reduced distant
  flickering.
- Fixes for crashes caused by fixed-size internal lists and memory limits
  when increasing draw distances and crowd sizes.

The installer checks the game revision before applying disk patches for
language settings and support for up to 4 GB of address space. The proxy
applies the other changes in memory when the game starts.
See the [English technical notes](docs/NOTAS-TECNICAS.en.md).

## Build from source

Use Windows, Python 3.9 or later, and Visual Studio 2019 or later with the
**Desktop development with C++** workload, MSVC x86 tools, and a Windows SDK.

```sh
python build.py            # Build in build/ and create build/USM-PC-Mod.zip
python build.py --release  # Also update release/
```

The generated controller icons are included in `src/input/pad_icons.bin`.
To regenerate them, download Kenney's icon pack and run
`tools/make_pad_atlas.py`.

| Directory | Contents |
|---|---|
| `src/bootstrap/` | The `binkw32.dll` proxy that patches the game in memory without the C runtime. |
| `src/input/` | The `usm_native_input.dll` module for controller input, prompts, icons, and masks. |
| `src/installer/` | The Win32 graphical and command-line installer. |
| `tools/` | The controller icon atlas generator. |
| `docs/` | The user guide and technical notes. |
| `release/` | The ready-to-use package built from this source. |

## License and credits

The mod is licensed under [GPL-3.0](LICENSE). The draw distance and expanded
city loading work builds on ThirteenAG's *UltimateSpiderMan.FusionFix*, also
licensed under GPL-3.0. Kenney's controller icons are CC0.
