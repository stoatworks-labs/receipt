# receipt

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. The printer is measured rather than
> asserted: an offline harness drives the real plugin code and reads each claim back out of the
> picture it made (the dither's tone, the heat's thickening and run-on, the supply's sag, the
> slips, the dot grid, the print clock, a resize mid-print, and Resolume's clock and repeated
> draws), with negative controls that prove the checks can fail, at two rasters and on the
> software renderer. In Resolume on macOS it's only been driven through Arena's REST API:
> v0.1.1 loads in Arena 7.29, and its six presets are listed, recalled exactly and drawn there
> as stills on a test picture, never watched moving. On Windows v0.1.0 ran in Resolume Arena
> 7.27.1 on software rendering; v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. It's also loaded by
> [oxbow](https://github.com/stoatworks-labs/oxbow), which is a real FFGL host but isn't
> Resolume. The numbers are under [Status](#status).

A thermal receipt printer as an FFGL effect for [Resolume](https://resolume.com) Arena and
Avenue. Your clip comes out dithered, smeared with heat and a bit faint wherever the head ran
out of puff, like every till receipt you've ever tried to claim on expenses.

![The test card printed on an 80 mm receipt: dithered greys, vertical lines that run on below their ends, a full-width rule printed pale grey where the thin vertical lines stay black, a large solid printed as a mottled, sagging dark grey, and text-like marks each trailing a smear of heat below it](docs/hero.png)

<sub>One frame, rendered by `rctest`, the offline harness, rather than captured from
Resolume. It's the defaults on the harness's test card, over a dark background so the
paper's edges show (off the paper is transparent). None of the smears or bands are drawn:
the rule across the whole head is pale because a row that fires that many dots sags the
supply, and every mark trails a tail because its heaters are still warm on the rows after
it.</sub>

[![Receipt — the clip printed by a thermal receipt printer, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=LjLpCcH3WSE)

*[Watch it](https://www.youtube.com/watch?v=LjLpCcH3WSE) (73 seconds): the skulls at the
defaults, a receipt printing out of the slot in real time on the dancers (Printing, Tile) and
tearing off, the three dithers on the skulls, heat carried until the rings thicken and trail
tails and then History Control thinning them, dark footage at one, two, four and eight strobe
blocks, slips breaking the rings into steps, an aged receipt on canary and pink paper, and a
58 mm roll with Mix down to the clip. It's all the plugin's own output. An FFGL plugin doesn't
have a window to film, so the footage comes from this repo's own offline harness
(`rctest --pipe`, driven by a cue sheet) rather than a screen recording, and the clips are
Resolume's bundled demo media.*

<!-- downloads:start -->

## Download

**[v0.1.1](https://github.com/stoatworks-labs/receipt/releases/tag/v0.1.1)** — prebuilt for macOS and Windows. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`receipt-0.1.1-macos-universal.dmg`](https://github.com/stoatworks-labs/receipt/releases/download/v0.1.1/receipt-0.1.1-macos-universal.dmg) | 260 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`receipt-macos-universal.zip`](https://github.com/stoatworks-labs/receipt/releases/latest/download/receipt-macos-universal.zip) | 215 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`receipt-0.1.1-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/receipt/releases/download/v0.1.1/receipt-0.1.1-windows-x86_64-setup.exe) | 268 KB |
| x64 · .zip archive | [`receipt-windows-x86_64.zip`](https://github.com/stoatworks-labs/receipt/releases/latest/download/receipt-windows-x86_64.zip) | 140 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/receipt/releases](https://github.com/stoatworks-labs/receipt/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## The one idea

A thermal printer has a fixed line of tiny heaters (8 to the millimetre, 576 across an
80 mm roll) and no ink. The paper darkens wherever it gets hot enough. The head prints one
row of dots at a time as the stepper pulls the paper through, so the physics of heat is the
whole look. Here's what falls out of it, none of it drawn on:

- **Tone is a dither.** A dot is on or off, so a grey is a pattern: an 8×8 Bayer
  matrix, Floyd–Steinberg or Atkinson, in raster order, the way the firmware does it.
- **Heat history.** A heater that fired on the last row is still warm, so the next
  row's dot there darkens more and the heat reaches the paper beside it: vertical
  lines thicken, every mark runs on below itself, and dark areas block up. The
  firmware's `History Control` shortens a warm heater's strobe to compensate, but it
  can't cool a heater that isn't firing.
- **The head's energy budget.** The supply can only fire so many dots at once, so the
  head is strobed in blocks and a block with lots of black dots sags. Dense rows print
  paler, and a row whose blocks differ in coverage bands at the block boundaries. On dark
  footage you get a banded grey with a seam down the head.
- **The feed.** A slipping roller repeats a row, or stalls while the data moves on
  and overprints a dark band.
- **Age.** An old receipt is pale and yellowed, with the dye gone brown, and darkest at
  the tear edge where it was held.

`Static` prints the frame as a receipt. `Printing` scrolls the receipt out of the slot at
`Print Speed`, with each new row printed from whichever frame was showing when the head
reached it, and tears it off at `Tear Length`.

## Controls

| Group | | |
| --- | --- | --- |
| **Printer** | Width | 58 mm (384 dots) or 80 mm (576) |
| | Dither | Bayer, Floyd-Steinberg, Atkinson |
| | Density | the strobe energy: half the paper's saturation to one and a half times it |
| | Heat Carry | how much of a heater's heat is left at the next row |
| | History Control | how much of that the firmware takes off a firing heater |
| | Strobe Blocks | 1 to 8 blocks across the head; fewer blocks, more sag |
| **Feed** | Print Speed | 2 to 250 mm/s (Printing) |
| | Slip | how often the roller slips: up to one row in fifty |
| | Mode | Static or Printing |
| | Tear Length | 30 to 600 mm |
| **Paper** | Age | fade, yellowing, and the held edge |
| | Paper Tint | White, Ivory, Canary, Pink, Blue, Green |
| | Fit | Letterbox, Rotate (the clip's width down the paper), Tile |
| | Mix | |

The dots are square and a whole number of output pixels across (3 px at 1080p on 80 mm).
The paper's opaque and everything off it is transparent, so the layer below shows round
the receipt. A transparent clip prints blank paper, and a keyed clip's soft edges fade into
the paper.

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu (the dropdown at the top of the effect's panel)
has six presets for SW Receipt. Receipt has no Preset control, so all six are Arena-only:

- **Fresh Till Roll**: a new printer on fresh white paper. Little heat carried and most of
  it taken off by History Control, four strobe blocks, so dark areas print near black, no
  slips and no age.
- **Flat Battery**: a sagging supply. One strobe block, so the whole head sags and dark
  footage prints pale; a weak strobe; heavy heat carry with little History Control (thick
  lines, long tails); and the roller slipping.
- **Wallet Receipt**: an old, faded receipt out of a wallet. Atkinson's dither, Age near the
  top, on ivory.
- **Live Slit-Scan**: Mode Printing, about 91 mm/s, tearing at about 235 mm, on fresh white
  paper.
- **Slow Ticket**: Mode Printing, slow, about 7.6 mm/s, and short, tearing at about 53 mm,
  with Bayer dots on canary paper, a warm head and three strobe blocks.
- **Pink Ordered Dots**: Bayer at full History Control, eight strobe blocks (no sag) and
  little heat carry, on pink.

Print Speed and Tear Length only act in Printing, so the four Static presets put them back
to their defaults. `presets/arena.json` has the exact names and values; the
[user guide](docs/USER-GUIDE.md) says what each control does.

There's nothing to install: the first time Arena or Avenue loads Receipt, it writes them
into `Documents/Resolume Arena/Presets/Video Effects/SW Receipt/` (Avenue's own folders in
Avenue) before Resolume reads that folder. Loaded anywhere but Resolume, it writes nothing.
No preset touches Width (the head, so the dot size and the framing), Fit, Mix or Arena's
Opacity. The two Printing presets leave Fit alone too, so set it to Tile for a slit-scan of
the whole frame. Receipt only replaces a preset it wrote and you haven't changed: edit one
and yours stays, delete one and it stays gone. Delete the `SW Receipt` folder to get them
all back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

## Status

**v0.1.1, and still early days.** v0.1.0 came out on 25 September 2026, built from the
fleet's templates in one session. v0.1.1 adds the presets above, and:

- **Every view shows the same receipt.** Resolume draws each instant more than once, for
  its preview, its output and its thumbnails. In the first frames after the effect started,
  while it was still working out Resolume's clock, each extra draw fed paper of its own in
  Printing, so the views showed different rows and the receipt that followed came out
  different from one drawn once. A repeat draw now feeds nothing.
- **An extra view costs only the display pass.** A repeat draw with nothing changed that
  shapes the print (Age, Paper Tint and Mix only touch the display) no longer samples the
  frame, reads it back, prints it or uploads it again. At three draws an instant that
  roughly halves the cost or better (figures below).
- **No jump a few frames in.** When the plugin moved onto Resolume's clock it took the
  difference between the two clocks as elapsed time and printed a quarter-second of paper in
  one frame (the eighth: by then 122 rows had printed instead of 44). That frame now prints
  one frame's rows.
- **Soft edges fade into the paper.** The half-transparent edges of a keyed clip printed as
  grey dots, because the plugin read its input as straight alpha; Resolume hands an effect
  premultiplied colour, and the plugin now reads it that way. Opaque clips print byte for
  byte as before.
- **It gives Resolume's drawing state back as it found it.** Before, a frame left the host
  with its program, vertex array, textures, active texture unit, read framebuffer and clear
  colour changed; the host's blend, depth, scissor or culling changed the picture; and a host
  that left a pixel-upload buffer bound would have stopped it drawing at all.
- **Adding it no longer runs a shell command.** The first instance made its log folder
  with `mkdir -p` through a shell, about 4 ms, and an apostrophe in your home folder's name
  stopped the log. The log now starts when the plugin first sets up its graphics. Inside
  Resolume the first instance still touches the disk, once a launch, for the presets.

**macOS, v0.1.1 in Resolume Arena 7.29**: Resolume has only driven it through its REST
API. It loads, and every one of the six presets is listed under SW Receipt and recalls
exactly the values `presets/arena.json` asks for, read back through the API. Each was drawn
there as a still on a test picture; none was watched moving, so the fixes above are proven
by the harness, not in Resolume.

The [user guide](https://stoatworks-labs.com/software/receipt/guide/) covers every
control. Here's what `tools/verify.sh` shows on this Mac (Apple M4 Max, macOS 26.4.1), on a
fresh universal build, at 320×180 and 1280×720, again at 320×180 on Apple's software
renderer, and from v0.1.1 once more at 320×180 as Resolume clocks a plugin (SetTime in
milliseconds an hour in, the unit left to the plugin's vote, every frame drawn three times):

| check | what it establishes |
| --- | --- |
| `--dither` | on ten flat greys Bayer fires exactly count/64 of its dots, Floyd–Steinberg is within 0.0013 of the tone (bound 0.0053) at 320×180 and 0.0009 (0.0029) at 1280×720, Atkinson within 0.068 (bound 0.13) — and Atkinson prints nothing at all below an eighth, exactly |
| `--history` | at Heat Carry 0.81 a 9-dot line is 11 dots wide from its fifth row, as the heat model predicts, and runs on 11 rows below its end; under full history control it stays 9 dots and runs on 3; every density within 10⁻⁷ of the closed form |
| `--budget` | at 2, 3 and 4 strobe blocks every dot of four bands of chosen coverage prints at the stated sag to 10⁻⁷ (the palest dot of a solid row at D = 0.02, 0.35 and 0.80), and every density step sits within a dot of a block boundary |
| `--slip` | forced repeats and stalls of 1 and 3 rows move exactly the stated rows and no others |
| `--grid` | every pixel is ink, paper or off the paper exactly as the dot grid says (921,600 of them at 1280×720, pitch 2), every cell uniform |
| `--printing` | the rows printed after 0.45 s are the same at 60, 50 and 30 fps, and a frame's rows sit exactly where elapsed time puts them; the receipt tears at the length |
| `--resize` | 77,760 dots (29,122 of them ink) unchanged across a resize mid-print |
| `--alpha` | paper alpha 1 and off-paper 0 from a half-transparent clip; Mix fades both; a clear clip prints blank; from v0.1.1 a keyed clip is read as premultiplied: white at half alpha prints blank paper (v0.1.0 inked 28,756 dots at 320×180) and a grey of ¼ at half alpha fires exactly 24/64 of Bayer's dots (v0.1.0: 28/64) |
| `--instant` | from v0.1.1: 40 instants drawn three times are the instants drawn once, the same rows and the same picture, with **one** read-back an instant in Static and in Printing (v0.1.0: three); on a millisecond host before its unit is settled, the three draws of each instant show the same rows (v0.1.0: 8 of 12 instants disagreed) |
| `--clock` | from v0.1.1: Printing on hosts in milliseconds and in seconds an hour in, and in milliseconds from 0, the unit left to the vote: every one of 30 frames prints exactly the rows elapsed time says, across the switch onto the host's clock (v0.1.0: 22 of 30 off on the two hosts an hour in) |
| `--glstate` | from v0.1.1: a host state that is none of the defaults (blend, depth test, scissor and culling on, its own program, vertex array, buffers and textures on four units, pixel pack and unpack buffers bound, odd alignments and row lengths, a clear colour, a separate read framebuffer) comes back unchanged from InitGL, every draw in Static and Printing, and DeInitGL, and the picture is a clean context's: 18 checks (v0.1.0 failed 11) |
| `--construct` | from v0.1.1: the process's first constructor takes **16 µs** (bound 1 ms; v0.1.0: 4,315 µs) and makes no folder; after InitGL the log is written, through a path with a quote in it (v0.1.0: not written) |
| Resolume's clock | from v0.1.1: every check from `--dither` to `--glstate` passes again at 320×180 with `--host-ms --repeat 3` |
| repeat | from v0.1.1: 40 frames through `--pipe` in Static and Printing, drawn three times under Resolume's clock, are byte for byte the frames drawn once and on the declared clock (v0.1.0, Printing: 40 of 40 and 32 of 40 differed) |
| `--negative` | nine negative controls, each of which **fails** its check: seven perturbed printers (no heat carried, no budget, diffusion that loses its error, a short slip, a fractional pitch, a per-frame clock, a resize that clears the paper) and, from v0.1.1, v0.1.0's clock (every draw counted, the switch a jump), against `--instant` and against `--clock` |
| Arena presets | from v0.1.1: the preset XML compiled in is what `presets/arena.json` says (the preset kit's `build . --check`) |
| mutation | one character of the shipped GLSL (the tear notch's depth) was caught by `--alpha` at both rasters, then reverted |
| `tools/sweep.py` | all **14** controls measurably change the picture |
| shaders | all 3, as the plugin compiles them, through `glslc`; no reserved word |
| `--pipe` | 2.5 frames in, exactly 2 out; an unknown cue refused (2); a failed render and a closed stdout (`\| head -c 1`) each exit 1; options and integers step, sliders ramp |
| the bundle | universal (`x86_64 arm64`, the two slices' output byte-identical under Rosetta), exports `plugMain`, ad-hoc signs, carries the version `CMakeLists.txt`'s `project()` declares (0.1.1; until v0.1.1 the check looked for a fixed 0.1.0); `oxbow` reports `SW Receipt` / `RC01` / `effect` and renders 120 frames |

Render cost at the defaults, best of three runs of 60 frames, `glFinish` both
sides, on a machine shared with other builds: **1.7 ms** at 720p, **1.9 ms** at
1080p, **2.6 ms** at 4K (Bayer 0.9 / 1.1 / 1.4 ms; Printing 0.4 / 0.4 / 1.1 ms).
That's one draw a frame. Resolume draws each instant two or three times, and at three
draws an instant (`rctest --bench --repeat 3`, on a heavily loaded machine, so take them
as rough) Floyd–Steinberg went from 5.2 / 5.8 / 7.7 ms to **2.6 / 3.1 / 3.7 ms** in
v0.1.1, and Printing from 1.1 / 1.3 / 2.5 ms to **0.4 / 0.7 / 1.0 ms**.
The print itself (dither, heat, budget, paper) runs on the CPU at the head's resolution,
1.2 ms whatever the output's size. Floyd–Steinberg is serial in both directions, and a GPU
version would be over a thousand dependent draws a frame ([AGENTS.md](AGENTS.md) has the
numbers). These are macOS figures only.

On footage: eight of Resolume's bundled demo clips through `--pipe`, judged by eye.
Bright-on-black clips print as a banded dark-grey receipt with the lit shapes left in paper
white, and the clips with alpha print their shapes as marks on white paper. That part isn't
measured.

### Not established

**In Resolume on macOS it's only been driven through Arena's REST API** (above): it
loads, and its presets list, recall and draw as stills. Everything in the table was
compiled, rendered and measured offline against the real plugin class in a headless CGL
context, plus an `oxbow` load; the harness plays Resolume's clock and its repeated draws,
but nobody has watched Printing feed in Arena's own window. The read-back that feeds the
CPU waits for the GPU, and what that costs inside a real composition hasn't been measured.
The printer's constants (the paper's threshold and saturation, the heat's spread, the
supply's budget) were chosen rather than measured from a printer. Feed jitter isn't
modelled (slips are whole rows), and a dense row sags rather than being re-strobed. On
Windows, a build of v0.1.0 loads, registers and renders in Resolume Arena 7.27.1 on
software rendering (win-lab, no GPU), with every control as declared and all 14 moving the
picture (the fleet's Arena gate, 9 of 9), which says nothing about a GPU or about speed.
v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. There's no OpenFX port, and no Preset control: the six
presets are only in Resolume's own menu.

## Browser demo

**[receipt-demo.stoatworks-labs.com](https://receipt-demo.stoatworks-labs.com/)** is a
page, not the plugin. The sample and display shaders are the plugin's own GLSL, run in
WebGL2 (`demo/tools/check_shaders.py` fails verify if the page's copy drifts). The print
engine, which the plugin runs on the CPU in C++, is ported to JavaScript (`demo/printer.js`)
because a browser can't run the C++. `demo/tools/check_port.sh` compiles the plugin's own
`Printer.cpp` and `Controls.cpp`, plus the feed and `ProcessOpenGL` cut out of
`Receipt.cpp`, and finds the port's bits, densities, heat, paper and uniforms identical on
its cases. The page lists what it doesn't reproduce. Among them: its tones come from the
browser's GPU, so a dot pattern there isn't evidence of the plugin's; Printing runs on the
page's clock; Strobe Blocks is a dropdown; and there's no clip with transparency on offer.

## Build

Needs CMake 3.15+, a C++17 compiler, and the FFGL SDK submodule.

```bash
git clone --recursive https://github.com/stoatworks-labs/receipt
cd receipt
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
cmake --install build     # into ~/Documents/Resolume Arena/Extra Effects
```

macOS builds are universal (Apple Silicon + Intel) by default; add
`-DCMAKE_OSX_ARCHITECTURES=arm64` for a faster dev build. Windows needs GLEW via vcpkg.

## Building and testing

The offline harness renders the real plugin class headless:

```bash
./build/rctest --out /tmp/frame.png --size 1920x1080   # the moving card
./build/rctest --list                                  # every control, kind and default
./build/rctest --dither --history --budget --slip --grid --printing --resize --alpha
./build/rctest --instant --clock --glstate             # repeat draws, Resolume's clock, the host's GL state
./build/rctest --printing --host-ms --repeat 3         # any check as Resolume clocks it
./build/rctest --construct                             # the constructor is quick (run it alone)
./build/rctest --negative                              # and the checks can fail
./build/rctest --offline                               # what needs no GL (CI)
./build/rctest --bench                                 # 720p, 1080p and 4K, by stage (--repeat 3 too)
python3 tools/sweep.py                                 # no control is silently dead
tools/verify.sh                                        # all of it, on a fresh universal build
```

Every check takes `--size`; run it at 320×180 as well as the raster you care
about, and with `RCTEST_RENDERER=software` for what CI sees. CI runs `--offline`, the
shaders, the checks from `--dither` to `--alpha` and `--negative` at 320×180, and the
sweep; `--instant`, `--clock`, `--glstate`, `--construct`, the pass under Resolume's clock,
the `--pipe` repeat step and the Arena presets step are only in `tools/verify.sh` (CI's
`--alpha` and `--negative` do run the new keyed-clip checks and negative controls inside
them). Footage goes through the real plugin
with `--pipe`, in the fleet's frame format; `--fps` is the clock Printing scrolls by:

```bash
ffmpeg -i in.mov -f rawvideo -pix_fmt rgba - \
  | ./build/rctest --pipe --size 1920x1080 --fps 30 --script cues.txt \
  | ffmpeg -f rawvideo -pix_fmt rgba -s 1920x1080 -r 30 -i - out.mov
```

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under
`presets/arena/`, which is committed and compiled into the plugin, and
`tools/verify.sh` checks it is current.

[`CLAUDE.md`](CLAUDE.md) has the full command reference, and [`AGENTS.md`](AGENTS.md) the
model and the traps.

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->

## Licence

MIT — see [LICENSE](LICENSE).
