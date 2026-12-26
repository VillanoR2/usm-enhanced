# Technical notes

[Leer en español](NOTAS-TECNICAS.md)

All addresses refer to PC version 1.0 of `USM.exe`, with image base
0x400000. Each patch checks the original bytes before writing. A mismatch
causes the patch to be skipped and logged in `%TEMP%\usm_mod.log`.

## How the mod loads

- The game imports the `binkw32.dll` proxy (`src/bootstrap`) at startup.
  It forwards calls to `binkw32_original.dll` and applies in-memory
  patches in `DllMain`. The proxy runs without the C runtime.
- The mod redirects `LoadLibraryA("…\dinput8.dll")` to
  `usm_native_input.dll` (`src/input`). This replaces DirectInput for
  keyboard, mouse, Sony controllers via Raw Input/HID, and XInput controllers.
- The `[Graficos]` section of `usm_mod.ini` beside `USM.exe` stores graphics
  settings. The `USM_PC_*` environment variables override them for testing.

## On-disk patches (installer)

| Address | Change |
|---|---|
| 0x50EF30 | Sets the voice language to English. |
| 0x62EF5E | Optionally sets text to Spanish independently of the voice language. |
| PE header | Sets `LARGE_ADDRESS_AWARE` for up to 4 GB of address space on 64-bit Windows. |

Before patching, the installer checks which languages the game includes.
Voice files are in `Data\sound\pc\STREAMS\STREAMS_VOICE_XX.WBK`. Text
files are in `Data\packs\pc\GLOBALTEXT_<IDIOMA>.PCPACK` and
`Data\usm_lt?.usm`. Forcing a language with missing files can hang the
game on the first loading screen, so each patch requires the corresponding
files. The US edition ships with English only.

## Draw distance and streaming (`draw_distance.hpp`, `streaming.hpp`)

- The loader at 0x4CB45E uses the per-class distance tables at 0x921E48
  and 0x921E88 to assign classes. The draw operands at 0x53D1B2, 0x51E8B9,
  0x51E8E6, and 0x53A2E7 point to scaled copies of those tables.
- The mesh distance of 167 (0x88A430, 0x53CF0A, 0x53D381) and squared
  radius of 167² (0x88A46C) are scaled. The limit is 6x. The former Ultra
  profile, with 7x distance, 32 pedestrians, and 55 cars, could stall
  loading a new game.
- At 0x53D1B6, the fade distance becomes proportional to draw distance
  using `clamp(0.25 * L, 10, 150)`. The original fade distance was 10 units.
- Resident zones increase from 8 to 32 (0x921E40, 0x9222D4+0x10, 0x55544C).
  Streaming slots are quadrupled, the loaded-region cache and per-district
  tables are enlarged, and the package search radius increases to 1200
  (0x54EC50). This is based on FusionFix's `ExtremeDrawDistance.ixx`.

## Population (`population.hpp`)

- Spawn radii at 0x937FA4 and 0x937FA8 are initialized at 0x6BC126,
  0x6D1CF2, and 0x6D1CFC. The 55 m cutoff is at 0x8A5AF4.
- The pedestrian count uses `cmp ebp,0Ah` at 0x6D1A98. The car count uses
  `mov esi,1Dh` at 0x6D1D49, with a cap of density × 30 at 0x6D81DA.

## Stability (`stability.hpp`, `streaming.hpp`)

- The routine at 0x52A130 copied every active character into a fixed
  32-entry table (0x95CB50) without checking capacity. Under large crowds,
  the overflow overwrote the table's counter. The routine at 0x565BA0
  had the same issue with a 15-entry table (0x95D420). The mod uses 512-
  and 256-entry tables and checks capacity before appending entries.
- A guard at 0x4D6050 handles skeletons whose pose has yet to be
  calculated and whose pose pointer is null.
- Single-block allocations at 0x544300 and 0x502F60 can grow.

## Display (`bootstrap.cpp`, `d3d9_refresh.hpp`)

- `ModoPantalla` selects 0 for windowed, 1 for borderless, or 2 for
  fullscreen. `Resolucion` sets the resolution. The mod intercepts reads
  of `Settings\Resolution` from 0x41CED0 and 0x41CF15, then creates a
  windowed or exclusive fullscreen Direct3D 9 device according to the
  setting. It changes the depth format from D16 to D24S8, adjusts the near
  clipping plane, and adds anisotropic filtering.

## Button prompts and icons (`src/input`)

- The routine at 0x60A4A0 replaces tokens such as `~cross` with key names.
  The mod intercepts its 12 calls to 0x609580 to return uppercase tokens.
  The routine at 0x609BF0 converts those tokens into button-font characters.
  During drawing (vtable 0x48EBB4 and call site 0x37E778), the mod maps each
  character to an action and draws the active device's icon, such as a
  keyboard key, PS5 symbol, colored PS2 symbol, or Xbox button.
- The fixed pause prompt (`RESUME` from `Data\usm_lt?.usm`, 11 calls to
  0x81C580) is replaced with an icon.

## PS2 masks (`mask_ab.hpp`, `mask_generated.hpp`)

- The mod uses `mask-0dc218aa.bgra` and `mask-6064aa59.bgra` when
  available from the user's PS2 ISO. Otherwise it generates a ring and a
  rounded opening from a few shape parameters, draws the 32×32 mip level
  separately as on PS2, and averages the remaining levels.
