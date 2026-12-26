# Ultimate Spider-Man (2005) PC reverse-engineering notes

I'm working on **USM Enhanced**, a mod for the Windows PC release of Ultimate
Spider-Man. These are the findings I'd like to compare with the Expanded team,
along with the limits of what I've tested. The mod uses the original game
executable. My separate experiments in reconstructing parts of the engine in
C++ are still in progress.

[USM Enhanced source and English README](https://github.com/VillanoR2/usm-enhanced/blob/v1.0.4/README.en.md)

## Executable revision and game languages

The notes refer to the 32-bit PC 1.0 executable with an image base of
`0x00400000`. The reference `USM.exe` has SHA-256
`d31ff9ce63b43e17b8c12d125fe901d5cc101f0655253b2e636482a4db664719`.
Addresses below are virtual addresses for that layout. Compare the executable
revision and check the surrounding instructions before using an address from
these notes.

- **Voices and text have separate selection paths.** English voice selection
  is at `0x0050EF30`. The optional Spanish text change is at `0x0062EF5E`.
  The installer checks both the voice and scene stream banks under
  `Data/sound/pc/STREAMS/`, and checks both the language pack and text table
  for text. On the editions I examined, selecting a language with missing
  assets could stall the first loading screen. Checking the files first lets
  the mod preserve the original language on English-only copies.
- **The original game gives the mod two useful entry points.** It loads
  `binkw32.dll` at startup. My proxy forwards Bink calls to the original DLL
  and applies in-memory changes. The game's DirectInput load is also a point
  where the mod can provide its own input backend.
  [Technical notes](https://github.com/VillanoR2/usm-enhanced/blob/v1.0.4/docs/NOTAS-TECNICAS.en.md)

## City streaming, draw distance, and stability

- **Draw distance and streaming are separate controls.** The loader uses the
  original class-distance tables at `0x00921E48` and `0x00921E88`. The mod
  points selected draw instructions at scaled copies while leaving the loader
  tables in place. The city can also keep up to 32 zones loaded instead of 8
  through separate changes to streaming slots, caches, and district tables.
- **Population settings exposed fixed-size arrays.** The code at
  `0x0052A130` copied active characters into a 32-entry table and could
  overwrite its counter. The routine at `0x00565BA0` had a similar issue
  with a 15-entry table. The mod uses 512- and 256-entry tables and checks
  capacity when appending. I also found an unchecked pose pointer in a
  skeleton path at `0x004D6050`.
- **A higher preset can stall a new game.** The old Ultra preset combined a
  7× draw distance with 32 pedestrians and 55 cars. It could stall loading
  on some PCs, so the published mod caps draw distance at 6×. That result
  applies to the combined preset and does not isolate a single setting as
  the cause.
- The draw distance and streaming changes build on ThirteenAG's FusionFix.
  [Technical notes and addresses](https://github.com/VillanoR2/usm-enhanced/blob/v1.0.4/docs/NOTAS-TECNICAS.en.md) ·
  [Credits](https://github.com/VillanoR2/usm-enhanced/blob/v1.0.4/THIRD_PARTY.en.md)

## Frame pacing and rendering

- **There are two frame-timer construction sites.** The constructor is at
  `0x00582100`. The game calls it from `0x005AC399` at startup and from
  `0x0076E7DF` when the frame lock changes. The stock target is 30 FPS
  from `60 / 2`. To keep the new rate after a frame-lock change, the mod
  handles both sites. The published setting supports up to 60 FPS. That is
  a timer target and does not measure achieved FPS or prove that every
  mission, animation, or cutscene behaves identically at both rates.
  [Frame-timer code](https://github.com/VillanoR2/usm-enhanced/blob/v1.0.4/src/bootstrap/frame_rate.hpp)
- **An anisotropy limit alone does not identify the filter in use.** In the
  routine at `0x00401E00`, one branch sets the maximum anisotropy while
  selecting linear minification. Another branch selects point mip filtering.
  The engine also caches sampler states. When debugging a flickering surface,
  the useful baseline is the effective D3D9 state at the actual draw, plus
  its textures, geometry, and depth state. In a fixed-camera A/B/A test, an
  experimental filter visibly changed some facade patches and reverted when
  disabled. The moving-camera captures did not establish whether it reduced
  shimmer.
- **The PC build can use alternate shadow and mask textures.** USM Enhanced
  can generate substitutes or read the original textures from the user's own
  PS2 disc image. The repository ships the code, with no game textures.
  [Rendering and mask notes](https://github.com/VillanoR2/usm-enhanced/blob/v1.0.4/docs/NOTAS-TECNICAS.en.md)

## Input and button prompts

- The PC input backend can be replaced independently. USM Enhanced uses
  keyboard and mouse input, Raw Input/HID for supported Sony controllers,
  and XInput for Xbox-compatible controllers.
- **Binding lookup and icon drawing are separate.** The path through
  `0x0060A4A0` resolves action tokens such as `~cross`. The mod preserves
  a token through the path that generates button-font characters, then
  maps it back to an action at draw time so it can display the active
  device's glyph. The fixed pause prompt has a separate path.
  [Input and prompt notes](https://github.com/VillanoR2/usm-enhanced/blob/v1.0.4/docs/NOTAS-TECNICAS.en.md#button-prompts-and-icons-srcinput)

## Reconstruction experiments

I inspected the PC executable with Ghidra and REA, then used isolated native
x86 comparisons to check selected C++ routines against the original. The
historical checkpoint includes tests for an engine lookup against a
prebuilt index. Those tests cover a bounded set of inputs and effects.

In a separate private runtime test, the original executable reached the
main menu, opened a new game, and reached the first Venom fight. The test
showed the tutorial and a change in Venom's health after input. It did not
measure audio or frame rate. The original executable still powered the game
in that test. Reaching gameplay in the private host does not establish that
the reconstructed functions can run the game on their own.

## Where I'd like to exchange notes

If you're comfortable sharing details, I'd like to compare which PC
executable revision Expanded targets and how your changes are split between
game data and runtime code. I'd be particularly interested in how you add
mission triggers and character behaviors, and which gameplay and cutscene
scenarios you use to check timing at 30 and 60 FPS. I can share the PC
function notes and observations above as a starting point.
