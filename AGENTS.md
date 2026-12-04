# AGENTS.md — Receipt

Onboarding for whoever (or whatever) picks this up next. `CLAUDE.md` is the short
command reference; this is the *why*. Read "What is actually verified" before you
tell anybody this works.

---

## What the plugin is

A thermal receipt printer as an FFGL 2.1 effect (`RC01`, shown as `SW Receipt`) for
Resolume Arena and Avenue. C++17 + GLSL 4.10, CMake, universal macOS `.bundle` (and a
Windows `.dll`, which CI builds). MIT; public at `github.com/stoatworks-labs/receipt`.
Released v0.1.0 on 2026-09-25. **v0.1.1** adds six Arena-native presets (below) and the
fixes under "Resolume's habits, found for v0.1.1" in the traps. On macOS Resolume has only
driven it through its REST API (the presets); v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.

Built 2026-09-25 in one session (tranche five, an idea Allan picked) from
`specs/SPEC-receipt.md` with `BRIEF.md` and `BRIEF-ADDENDUM.md`: toner for a print
engine with a supply that runs short and the AGENTS.md shape; filament for the harness's
clock, the software-renderer pass and typed cues; slope for serial state along the scan
(and for the reason not to use its chunked scheme here, below); teletext for a 1-bit
device whose decisions are made on the CPU after a read-back; tinsel for `PassBuffer` and
the trap list; graticule for the notes and the provisional About.

---

## The one idea

**A thermal printer has no ink. A line of heaters sits on heat-sensitive paper and the
paper darkens where it gets hot enough, one dot row at a time, so heat is the whole
look.**

Per row (one strobe of the head), in order, all of it in `Model.h` and `Printer.cpp`:

| stage | what it does |
| --- | --- |
| dither | the row's tones t become fire bits b: Bayer 8×8, Floyd–Steinberg or Atkinson, raster order, over DATA rows (the host's lines), not paper rows |
| history control | a firing heater's strobe is shortened by the heat the firmware predicts is left in it: e = b·max(0, e0 − h·c·θ); at h = 1 a firing heater is always exactly e0 |
| budget | the head is strobed in S blocks; a block with n firing heaters sags, e ×= min(1, 96 / n) |
| heat | each heater is a one-pole: θ ← c·θ + e (c = Heat Carry) |
| paper | the paper under heater x sees q = θₓ + 0.22·(θₓ₋₁ + θₓ₊₁) and develops D = smoothstep(0.35, 1, q) |
| feed | a slip (seeded by row) repeats a data row on m more paper rows, or stalls the paper while m more data rows strike the same one (the darkest strike wins) |
| display | the stock times 10^(−1.3·D·k_rgb): Beer–Lambert on the dye's density; Age fades D away from the tear edge, develops the background near it, yellows the stock and browns the dye |

And what falls out, none of it drawn:

| what the head does | what comes out |
| --- | --- |
| a dot is on or off | tone is a dither pattern, at the head's real 8 dots/mm |
| a heater that fired is still warm on the next row | a vertical line thickens by a dot each side once θ·0.22 reaches the paper's half-density heat, and runs on below its end while the heat decays; dark areas block up |
| history control subtracts the predicted heat | no thickening; the run-on below a line's end stays (nothing can cool a heater that is not fired) |
| the supply sags with the dots a block fires | dense rows print paler; a row whose blocks differ in coverage bands at the block boundaries; dark footage prints a banded grey, not a black slab |
| the roller slips | a repeated row stretches the picture; a stall overprints a dark band and skips rows |
| the receipt comes out of a slot | in Printing each row is printed from the frame showing when the head reached it, so the paper is a slit-scan of time, torn off at the length |

### What does not fall out, and is the honest limit

- **Feed jitter is not modelled.** The spec asks for "feed jitter and slip events". Whole
  rows only: a sub-row displacement cannot land on a whole-pixel grid, and a jitter
  faked as a per-row density wobble would be a texture, not a mechanism. Slips are
  whole-row repeats and stalls.
- **The budget sags; it does not re-strobe.** The spec allows "printed with the
  predicted lower density, OR in the predicted number of strobes". This is the first:
  a fixed block schedule and a sagging supply. A firmware that splits a dense row into
  more strobes (full density, slower) is not here, and nothing slows down.
- **Heat Carry is per row, not per second.** A real head cools in time; the line time
  is set by the print speed. Here the carry is per strobe whatever Print Speed says, so
  Static and Printing heat alike.
- **The lateral spread reaches one heater each side.** Enough for a line to thicken by
  one dot a side (which is what `--history` predicts and measures); a wider bleed from
  a much hotter head is not in the model.
- **The paper's response, the budget and every constant are assumptions**, stated in
  `Model.h`, not measured from a printer: threshold 0.35, saturation 1, spread 0.22,
  budget 96 dots, OD 1.3. The shape (threshold, steep rise, saturation) is the real
  one; the numbers are chosen.
- **Rotate turns the clip one way** (its top to the paper's right edge) and there is no
  option for the other.

---

## The shape of the code

| File | What it is |
| --- | --- |
| `source/Model.h` | The printer, described; the constants; the `Perturb` bits; the option tables; the Bayer matrix; the head's layout on the output; the tear notch; the integer hash and the slip schedule. |
| `source/Controls.{h,cpp}` | Every slider to its physical unit. |
| `source/Printer.{h,cpp}` | **The print engine**: dither, history control, budget, heat, paper — one data row at a time, on the CPU, in double. |
| `source/Shaders.{h,cpp}` | The sample pass (the clip to the head's dots, an exact area average, the input read as premultiplied) and the display pass (dots to pixels, the stock, the dye, Age, Mix). |
| `source/Receipt.{h,cpp}` | The plugin: parameters, the clock (unit voting; from v0.1.1 `repeatDraw()`, the fleet's repeat guard, and the switch onto the host's clock by the host's own step), the feed (slips, Static's window, Printing's ring and tear), the read-back and upload, the `DrawKey` a repeat draw compares, the test hooks. |
| `source/GLState.h` | `HostGLState` (from fax, two units): the host's state saved on entry to InitGL, ProcessOpenGL and DeInitGL and put back on every return; blend, depth, scissor and cull off, unit 0 active and no pixel pack or unpack buffer bound for the passes meanwhile. |
| `source/ArenaPresets.{h,cpp}` | The fleet kit's preset installer, vendored: Resolume's preset folder, once per process, only inside Arena or Avenue. |
| `presets/arena.json` | The six Arena presets, written by hand (there is no Preset control to generate them from). |
| `presets/arena/` | The preset XML, built by the kit from `arena.json`, committed, compiled in by `cmake/ArenaPresets.cmake` (`arena_presets_embed(receipt_core … RC01)`). |
| `source/PassBuffer.*` | tinsel's FFGLFBO with the leak fixed, for the head's image. |
| `source/Diag.{h,cpp}` | A log file, for the shader that will not compile. From v0.1.1 opened by InitGL, never the constructor, and the folder made with mkdir(2), not a shell. |
| `tools/rctest/` | The offline harness: renders, measures, benchmarks, pipes, dumps shaders. |
| `tools/check-shaders.sh` | glslc on the dumped shaders; verify.sh and CI both call it. |
| `tools/sweep.py` | No control is silently dead. |
| `tools/verify.sh` | All of it, at two rasters and on the software renderer, plus the release-time checks. |

Per frame:

0. **clock** — from v0.1.1, `repeatDraw()` first: a draw whose host time moved by less
   than `kRepeatSeconds` (0.0005 s, raw units until the unit is voted) is a repeat, for up
   to `kMaxRepeats` (8) in a row, and moves nothing (not the clock, not the vote's
   baseline). A repeat whose `DrawKey` (every parameter but Age, Paper Tint and Mix, the
   sizes in and out, the test hooks) matches the last draw that printed skips steps 1–4
   and only runs the display, from the geometry kept in members.
1. **sample** (GPU) — the host's picture to the head's image, N × R_img R32F tone. Each
   dot is the exact area average of the source pixels under it: its footprint is
   [c·U, (c+1)·U) in units of 1/N source pixel (U = the source's width for Letterbox and
   Tile, its height for Rotate), every overlap an integer. Tone is Rec. 601 luma over
   paper white with the input read as premultiplied: t = dot(rgb, luma) + (1 − a) (from
   v0.1.1; v0.1.0 took straight alpha, dot(rgb, luma)·a + (1 − a)).
2. **read-back** — `glReadPixels` of the whole image (576 × 324 floats for a 16:9 clip).
3. **print** (CPU) — Static: the receipt, centred on the window, printed afresh from its
   first visible row with a cold head. Printing: `floor( accumulated rows/s × dt )` new
   rows on to the ring, the head's heat and the dither's error carried from the last
   frame, a tear (new receipt, dither reset, heat kept) at Tear Length.
4. **upload** — the window's rows (Static) or the new rows into the ring (Printing).
5. **display** (GPU) — output pixel (X, Y) shows dot floor((X − x0)/p) of window row
   floor(Y/p), p = max(1, floor(W/N)), x0 = floor((W − N·p)/2), in integers.

### Why the CPU, measured

Floyd–Steinberg and Atkinson are serial in BOTH directions: a dot's bit depends on the
dot before it in the row and on three (Atkinson four) in the rows above. GLSL 4.10 has
no image stores, so a fragment can only write itself. The two GPU forms on the table:

- **A wavefront**: dot (x, y) is ready at step x + 2y, so a 576 × 360 window is
  576 + 720 = 1,296 dependent draws a frame, each writing one anti-diagonal and reading
  the three before it. Not built; at the ~10 µs a dependent draw costs through a driver
  that is ~13 ms before any work, against the 1.2 ms below. An estimate, not measured.
- **slope's chunked re-run** (a draw per chunk of 32 along the scan, each fragment
  re-running its chunk from the true state the last draw wrote) is exact along ONE axis
  because slope's lines are independent. Here the rows are not: the error carried down
  is the whole row above. Chunking both axes is the wavefront again.

The CPU runs the whole engine at head resolution — a fifth of a megapixel whatever the
output's size — and the bench (`rctest --bench`, the plugin's own stage timers, M4 Max,
shared machine, best of three) says what it costs:

| case | 720p | 1080p | 4K | of which: sample + read-back | engine | upload |
| --- | --- | --- | --- | --- | --- | --- |
| Static, Floyd–Steinberg (default) | 1.68 ms | 1.94 ms | 2.62 ms | 0.37 / 0.62 / 1.29 | 1.22 | 0.08 |
| Static, Bayer | 0.92 | 1.13 | 1.36 | 0.41 / 0.62 / 0.87 | 0.40 | 0.08 |
| Static, Rotate (576 × 1024 image) | 1.71 | 1.85 | 3.12 | 0.46 / 0.63 / 1.86 | 1.15 | 0.08 |
| Printing | 0.40 | 0.39 | 1.09 | 0.36 / 0.36 / 1.05 | 0.02 | 0.00 |

The engine is flat across rasters (1.2 ms for error diffusion, 0.4 ms for Bayer): it runs
at head resolution. What grows with the raster is the sample pass, whose read waits for
it. **Chosen: the CPU pass over a read-back.** The cost the numbers do not show is the
stall: `glReadPixels` into client memory waits for the GPU to finish everything queued
before it, the host's own layers included. A pixel-buffer read one frame late would hide
it at the price of a frame of latency; not done (open questions).

---

## Traps

Roughly in the order they will bite.

### ☠️ Dark footage printed as a black slab at four strobe blocks

The first defaults (Strobe Blocks 4, Heat Carry 0.4) turned six of the eight demo
clips into near-solid black receipts with a few white features: a solid row in a
144-dot block sags to 2/3 energy, the lateral spread lifts an interior dot to
q = 0.67 × 1.44 = 0.96, and the heat carried saturates it within a row or two. At two
blocks a solid row sags to a third, q = 0.48 steady before the carry, the dark areas
print as a banded grey with the dither's texture in it, the block seam shows down the
middle, and the clips' detail comes back. There is a cliff between 2 and 3 blocks for
the same reason. The default is 2 — the cheap printer's look, and the budget is the
spec's own mechanism for it.

### ☠️ Printing centred a Letterbox image on a 600 mm receipt

Static centres the receipt on the window and the image on the receipt. Printing did
the same, so at a long Tear Length the first 2,238 rows of every receipt were blank
paper and `--printing`'s black frame printed nothing at all (6 rows wrong at 60 fps).
Printing now starts the image `kLeadRows` (24, 3 mm) below the torn edge; Static still
centres it. The printing checks run on Tile, where every row is the frame.

### The flat grey is only on the image

`--dither` and `--budget` at 1280×720 first measured the whole window, which is 360
rows of a 324-row image: 18 rows of blank receipt margin top and bottom, and every
mean came out 10% low (0.45 for 0.5). A harness bug, found because the tolerance was
derived and not fitted. The regions are the image's rows now.

### Letterbox and Tile are the same picture at 320×180

Tile is Letterbox with the margins filled by the next copies. At 320×180 the window
(180 rows) lies wholly inside the image (324), so the sweep reported Fit dead. It
compares Letterbox with Rotate.

### The mix that is not a mix

The display takes `mix( src, receipt, Mix )` only below Mix 1: GLSL does not promise
`mix( a, b, 1.0 ) == b` (an implementation may compute a + t(b − a)), and the grid
check holds every cell's pixels identical.

### A host can leave a pixel buffer bound

A bound `GL_PIXEL_UNPACK_BUFFER` turns a texture call's pointer into an offset into it
and a bound pack buffer takes the read-back; a row length left set tears every row.
`ClientTransfer` in `Receipt.cpp` sets all of that for each transfer and puts back what
the host had, and v0.1.0's notes called the trap "not hit, guarded". Only the transfers
were. The allocations (`makeFloatTexture`'s `glTexImage2D` with a data pointer, and the
head image's FBO texture) also read a bound unpack buffer, and fail: under `--glstate`'s
buffer pass every frame of v0.1.0's code failed (4 of 4, Static and Printing). From
v0.1.1 `HostGLState` unbinds both pixel buffers and zeroes both row lengths round the
whole of InitGL, ProcessOpenGL and DeInitGL; `ClientTransfer` stays as the inner guard.
No real host has been seen to leave one bound.

### Two slices, one dither

The engine runs in double and a dither decides on `v >= 0.5`: one ulp is a different
dot and a different pattern for the rest of the row. Clang contracts `a * b + c` into a
fused multiply-add on arm64 and not on x86_64, so the core builds with
`-ffp-contract=off` (MSVC `/fp:precise`). Measured under Rosetta: the two slices'
`--pipe` output on three frames of IntoTheGlow_02 is byte-identical — and it was also
identical with contraction ON, so on these frames nothing was contracted that mattered.
The flag is a precaution, not a fix for a divergence seen.

### The printing negative control fails at 60 fps too

`kPerturbClockPerFrame` clocks every frame at a 60th, including the priming frame the
plugin otherwise leaves at dt = 0, so even at 60 fps it prints one frame's rows early.
The control was meant to bite at 30 and 50 fps; it bites everywhere, which is still a
failed check.

### Resolume's habits, found for v0.1.1

Each was a real defect, and each has a check that fails on v0.1.0's code (old against
new is in the code commit, 18d3c13).

**Resolume draws each instant two or more times** (its preview, its output, its
thumbnails) at one SetTime. Once the unit was voted that fed no paper (the step was 0),
but until then the clock ran on the wall, which moves between the draws of one instant,
so each draw fed rows of its own and preview and output disagreed; every repeat also
moved the vote's baseline, and every draw ran the sample pass and its read-back (a stall
on everything queued, the host's layers included) and, in Static, the whole print.
**`repeatDraw()` is the fleet's guard** (`kRepeatSeconds` 0.0005, in raw units until the
unit is known; `kMaxRepeats` 8, more is a stopped clock): a repeat moves nothing, and
`nowSeconds()` is called only on the draws that are not repeats. `--instant`: 120
read-backs for 40 instants drawn three times on v0.1.0's code (40 now), and on a
millisecond host before the vote 8 of 12 instants' three draws showed different rows.

**A repeat draw whose inputs match can skip everything but the display pass.** The
`DrawKey` is every parameter below the About block with Age, Paper Tint and Mix zeroed
(the display reads those, the print does not), the source and output sizes, `perturb`
and the forced-slip hook. Equal to the last draw that printed (`shownValid`), the repeat
shows the paper it has: no sample, read-back, print or upload; `Stats.redrawn` says so and
`Stats.readBacks` does not move. Anything that would print differently prints again, on
a step of 0. **A new test hook or anything else that shapes the print must go in
`DrawKey`**, and the geometry the display reads (`receiptTop`, `receiptBottom`, `rowBase`,
`texRows`, `notchBottom`) lives in members for the redraw. At three draws an instant
(`--bench --repeat 3`, a machine at load ~30, rough): Floyd–Steinberg 5.16 / 5.80 / 7.71
ms → 2.61 / 3.10 / 3.65 at 720p / 1080p / 4K; Printing 1.12 / 1.26 / 2.51 → 0.42 / 0.71 /
0.98.

**The frame the unit settled on was a jump across the two clocks.** Their difference is
the host's origin (an hour in, 3,600,000 ms), the 0.25 s frame clamp cut it to a
quarter-second, and Printing fed that many rows at once (about 84 at the default
speed): `--clock` counted 122 rows printed by frame 8 instead of 44, and 22 of 30
frames off schedule from then on, on both hosts an hour
in (the host from 0 has no origin to jump across). **On the settling frame `lastNow` is
restated on the host's clock a frame back by the host's own step** (the one the vote has
just measured), so the frame prints one frame's rows. **The unit vote needs
`SetWallClockForTest` to reproduce the switch**: the harness renders far faster than real
time, so against the real wall clock the vote never agrees on a unit. `--clock`,
`--instant` and `--host-ms` drive it in lockstep with the host's time (4 ms on at each
repeat draw). The harness's declared clock (`SetClockScaleForTest(1)`) never meets the
vote at all.

**An effect's input is premultiplied.** The sample pass took straight alpha,
dot(rgb, luma)·a + (1 − a), so a half-transparent edge, already darkened by its alpha,
was darkened again and printed as grey dither: premultiplied white at half alpha inked
28,756 dots at 320×180, and a grey of ¼ at half alpha fired 0.4375 of Bayer's dots for
0.375. Now t = dot(rgb, luma) + (1 − a), the clip over white paper as it stands. Opaque
clips are byte-identical.

**The host's GL state went back changed.** A frame left the host with no program and no
vertex array (`ffglex::Scoped*` reset to 0, not to what was bound), units 0 and 1 cleared
and unit 0 active, the read framebuffer moved (binding `GL_FRAMEBUFFER` moves both), and,
when it allocated, a clear colour of transparent black; InitGL's quad left the vertex
array and array buffer at 0. The other way, the host's blend, depth test, scissor or
culling changed the picture, and a bound unpack buffer failed every frame (above).
`--glstate` failed 11 of 18 on v0.1.0's code. **`HostGLState` (`GLState.h`) wraps InitGL,
ProcessOpenGL and DeInitGL**; ProcessOpenGL's viewport for the display is the one it
captured.

**The constructor took 4.3 ms**: the first one in a process opened the log, which ran
`mkdir -p '<folder>'` through `std::system()`, and a quote in the path ended the shell's
quoting, so no folder and no log. Arena 7.29 deinitialises one instance on another
thread while it constructs the next, and the SDK's prototype can be deleted mid
instantiateGL behind a slow constructor. **Never call `diag::init` from the
constructor**: InitGL calls it, and the folder is made with mkdir(2), a component at a
time. `--construct` must time the process's FIRST `Receipt`, so `main()` runs it before
anything else and in a context of its own, with `RECEIPT_LOG_DIR` pointed at a fresh
folder with a quote in its name: 15–16 µs now, against a 1 ms bound. Inside Resolume the
constructor still calls `installBundled` (the presets) and may touch the disk once; its
logger, `presetLog`, calls `diag::init` itself so the line is not lost.

### Two traps for the demo's port check

`demo/tools/check_port.mjs` cuts the `nowSeconds()` declaration out of `Receipt.h` with
a regex that needs the one-line `///` comment directly above it ("The host's clock in
seconds…"): put anything new elsewhere. And `refprint.cpp` compiles all of
`ProcessOpenGL` cut from `Receipt.cpp`, so anything new it calls needs a stub there:
v0.1.1 added a `HostGLState` that only reads the viewport and a `repeatDraw()` that
returns false (a script's frame is an instant drawn once), so the redraw path is not
compared; `--instant` holds it.

### Inherited from the fleet, and all still true here

`ScopedFBOBinding` does not restore the viewport (the host's is captured first, from
v0.1.1 by `HostGLState`, and restored before the display, with the host's FBO bound
explicitly); every
`ffglex::Scoped*` clears to 0 on exit, so every `Ensure()` and every texture allocation
happens before anything binds a texture, and the passes use raw binds they clear
themselves; `FFGLFBO::Release()` leaks the colour texture (`PassBuffer::Destroy()`
deletes it first); `SetParamInfo` clamps a STANDARD default into 0..1 and
`SetParamInfof` reads its default out of `params[]`; an option's range reads back 0..1
whatever its element count; the core is an **OBJECT** library; `SetTextParameter` must
return `FF_SUCCESS` for the About block; Resolume's clock overflows a float, so time is
frame-relative and in double; `nm | grep -q` fails under pipefail when grep succeeds; a
closed stdout must be a failed write, so `--pipe` ignores SIGPIPE; zsh has no
`PIPESTATUS`, so `verify.sh` is bash; `packed` (and the rest of the 4.10 reserved list),
`near` and `far` are never identifiers — `verify.sh` greps the dumped shaders for all
of them; `kPi`, not `M_PI`.

---

## Would this hold on another rasteriser, at another raster?

One line per check. Every tolerance is derived, not fitted; every check ran at 320×180
and 1280×720 in `verify.sh`, and at 320×180 on Apple's software renderer; from v0.1.1
every one from `--dither` to `--glstate` also runs at 320×180 under `--host-ms --repeat 3`
(Resolume's clock: milliseconds an hour in, the unit voted, every frame drawn three
times), each to its own tolerance.

What makes them rasteriser-proof by construction: **the print is the CPU's, in double,
with no contraction** — no GPU arithmetic touches a bit or a density; **every GPU
coordinate is an integer computed in integers** (`gl_FragCoord`, never an interpolated
uv) and every read is `texelFetch`; **the sample pass's overlaps are integers**, so a
dot wholly inside black (or white) source pixels is exactly 0 (or 1) — integer sums
below 2²⁴ are exact in float; the only GPU transcendentals on a checked path are the
display's `exp2` (3 ulp, GLSL 4.10 §8.2) and two `exp`s that Age 0 multiplies by zero.

| check | what it measures | tolerance and where it comes from | raster dependence |
| --- | --- | --- | --- |
| `--dither` Bayer | fired fraction over whole 8×8 tiles of a flat grey | exact: #{k : (k + ½)/64 < d}/64, an integer count; the greys sit ≥ 1/640 from every threshold, far outside the sample pass's few-ulp tone error | tiles aligned to the head's column and the data row's phase; 320×180 sees 320×176, 1280 sees 576×320 |
| `--dither` F–S | fired fraction over the visible image | ½·(22h/16 + 18w/16 + 2)/(w·h) + 10⁻⁶: every error is within ±½ by induction for d in [0, 1], so only what crosses the region's edges moves the sum (weights in and out per edge row/column), plus the tone's float error | the bound shrinks with the region: 0.0053 at 320×180, 0.0029 at 576×324; measured 0.0013 and 0.0009 |
| `--dither` Atkinson | the same | ⅛ + ½·(10h + 10w)/(8·w·h) + 10⁻⁶: a quarter of every error is thrown away (at most A/8) plus the edge pairs; and **exactly 0** below d = ⅛ (the carried value is at most d + ¾ of itself, 4d < ½) and exactly 1 above ⅞ | none in the exact half; the bound is loose (0.13 against 0.068 measured) and says so |
| dot reading (all) | fired or not, from the output | exact: a fired dot is at q ≥ e0 = 1 (D = 1) and an unfired one at q ≤ 2 × 0.22 (D ≤ 0.053) on the clean printer (no carry, 8 blocks of 72 dots under the 96 budget) | none |
| density reading (all) | D from a dot's red channel, −log₂(R/paper)/(1.3 log₂ 10) | 10⁻⁶ on D: `exp2` 3 ulp + the paper multiply ½ ulp → 4 × 2⁻²³ relative on R → 1.2 × 10⁻⁷ in D; the R32F store of D, 2⁻²⁴; six-fold margin | none |
| `--history` | per row, the dark dots across a 9-dot line; every density against the closed form | widths exact (integers); densities 10⁻⁶ (above); θⱼ = e0(1 − cʲ⁺¹)/(1 − c) and the decay cᵏθ in double | the line and its rows are source-aligned (9 dots: 576/gcd(W, 576) at 320 and 1280), so the input is exactly 0/1 at both |
| `--budget` | every visible dot of four bands against the stated sag; where the density steps | 10⁻⁶ on D; a "step" is a change > 10⁻³ between interior fired neighbours, 1,000 × the D tolerance, so reading noise cannot make one; a step must sit within one dot of a block boundary (the lateral spread reaches one dot) | 320×180 sees dots 128..447, so block 0 of S = 2..4 is partly out of view; the bands are source-aligned |
| `--slip` | every row of a slipped print against the unslipped one, shifted as stated | 10⁻⁶ on D across two renders: the engine's doubles are identical (heat carry 0 makes a row a function of its own bits); only the display could differ, by an ulp, on a renderer that is not bit-repeatable | none |
| `--grid` | every pixel classified off / paper / ink from the stated layout; every cell uniform; the paper's extent | exact: ink R = 0.048, paper R = 0.955, threshold at half the paper; uniformity is float equality within a cell (the display is a function of the cell alone at Mix 1) | at pitch 1 (320×180) uniformity is trivially true and says so; the placement half is not (x0 = −128) |
| `--printing` | the frame's rows and the receipt's top, in whole rows, at 60/50/30 fps; the tear | exact integers; floor(r·t) in double, asserted ≥ 10⁻⁹ from any whole row at every frame used | window rows differ; the rows printed do not (time, not raster) |
| `--resize` | every dot in view before and after a resize | 10⁻⁶ on D (the same floats through the same shader) | the two rasters' visible dots overlap differently; > 1,000 compared at both |
| `--alpha` | alpha on and off the paper at Mix 1, 0.25, 0; from v0.1.1 two keyed (premultiplied) fields: white at half alpha (0.5, 0.5, 0.5, 0.5), and a grey of ¼ at half alpha (0.125, …, 0.5) on Bayer | 3 × 2⁻²⁴: the mix's two products and a sum at values ≤ 1; Mix 0 colour exact; the white prints no inked dot (the dot reading's tolerance); the grey's tone 0.625 (d = 0.375, 1/128 from every Bayer threshold) fires exactly 24/64 over whole tiles | none |
| `--instant` | 40 instants drawn once and three times in Static (defaults) and Printing (Tile); 12 on a millisecond host before its unit is voted, the wall 4 ms on per draw | rows printed and read-back counts exact (one an instant); pictures equal within 10⁻⁶ as floats (the software renderer is not bit-repeatable; this GPU is); on the ms host, every draw of an instant the same rows printed, and the last the once-drawn session's | none: the guard is on host time, not pixels |
| `--clock` | Printing on Tile, 30 frames at 60 fps, on three hosts (ms an hour in, as Resolume; seconds an hour in; ms from 0), the unit left to the vote with the wall clock injected | exact: the unit settled is the host's (0.001 or 1), and every frame's rows are floor(r·t) in whole rows, r·t asserted ≥ 10⁻⁶ from a whole row on every frame used | none (time, not raster) |
| `--glstate` | a host state that is none of the defaults, in four passes (what a host keeps bound; blend, depth, scissor, cull; pixel buffers and row lengths; all at once), round four frames of Static and Printing, then InitGL and DeInitGL with all of it dirty: 18 checks | exact: every item as it was handed over on every draw; the picture within 10⁻⁶ of a clean context's, and no frame failed | the picture is compared at the raster given; state is API, not raster |
| `--construct` | 50 constructors in a fresh process; the log after InitGL | the first under 1 ms (a shell's fork and exec is milliseconds; the parameter table is microseconds); no log folder made by any constructor; after InitGL the log is in `RECEIPT_LOG_DIR`, a path with a quote in it, and says the plugin loaded | none; must be the first `Receipt` in the process |
| repeat (verify.sh) | 40 `--pipe` frames of a moving bar at 320×180, Static and Printing on Tile: under `--host-ms` drawn once, drawn three times, and on the declared clock | **byte for byte**, all three | its own raster |
| `--laws`, `--names`, `--cues` | control laws, constants, layout laws, Bayer recursion, slip statistics, names, cue kinds | 10⁻¹²; exact; slip counts within 6σ of the binomial (a false alarm 2 × 10⁻⁹) | none (no GL) |
| sweep | any subpixel differs | ≥ 1 | 320×180 here, 160×90 in CI |

Deliberately NOT relied on: `mix( a, b, 1 ) == b` (branched around); `exp2( 0 ) == 1`
(paper is read through the same tolerance as ink); an interpolated varying; a texture
unit's filtering; round-to-nearest in the shaders; the 8-bit read-back (the harness
reads floats). What might still differ elsewhere: a compiler that contracts the engine's
arithmetic despite the flag (MSVC's `/fp:precise` is not a hard guarantee) would move a
dither decision now and then — the checks' inputs are exact 0/1 and would not see it,
footage would; and a driver whose `exp2` is worse than 3 ulp eats into the D tolerance's
six-fold margin.

### The negative controls

`rctest --negative` runs nine (seven before v0.1.1: one new perturbation, against two
checks); `--perturb BITS` runs any check verbosely against one. Each perturbs the
*plugin* — a `Perturb` bit the shipped plugin carries at zero — never the harness's
expectation. `--glstate` and `--construct` have no perturbation; their v0.1.0 failures
(11 of 18; a 4,315 µs constructor and no log) were measured on the old code itself.

| perturbation | what fails, at 320×180 and 1280×720 |
| --- | --- |
| no heat carried (c = 0 whatever Heat Carry says) — the spec's "zero Heat Carry" | `--history`: 2 assertions — no thickening, no run-on |
| no supply budget — the spec's "remove the budget" | `--budget`: all 3 block counts |
| error diffusion that throws its error away | `--dither`: 2 — F–S and Atkinson at a plain ½ threshold |
| a slip one row shorter than it says | `--slip`: all 4 |
| a display pitch of W / N pixels | `--grid`: 2 — pixels misclassified, cells non-uniform |
| Printing advancing a 60th of a second a frame | `--printing`: all 4 (see the trap above for why 60 fps too) |
| a resize that clears the paper | `--resize`: 1 |
| every draw counted and the switch a jump across the clocks: v0.1.0's clock (v0.1.1, `kPerturbEveryDraw`, 128) | `--instant`: all 3 (120 read-backs for 40 instants, Static and Printing; 8 of 12 instants' draws disagreeing on the ms host); `--clock`: 2 of 3, the two hosts an hour in, 22 of 30 frames off (122 rows printed by frame 8, for 44); the host from 0 has no origin to jump across |

### The mutation

One character of the shipped GLSL, on a clean committed tree (cc5a111): in the display
pass's `notch()`, `return d / 2;` → `return d / 4;` — the torn edge's sawtooth half as
deep. Caught by **`--alpha`** at both rasters (200 pixels wrong at 320×180, 1,440 at
1280×720, in the Mix 1 and Mix 0.25 cases: it states which pixels are paper, notch and
all). Correctly not caught by `--printing`'s tear (measured in a column whose notch is
0), `--grid` (a 600 mm receipt's ends are far outside the window), nor anything that
reads dots rather than edges. Reverted with `git checkout source/Shaders.cpp` and a
`touch`; the tree was clean before and after, and `--alpha` passes again on the rebuilt
binary.

---

## Decisions taken without asking

- **The print engine is on the CPU**, over a read-back at head resolution (above, with
  the measurements).
- **The head spans the output's width at a whole pitch**, p = max(1, floor(W/N)),
  centred; the window is ceil(H/p) rows from the top. At 1080p an 80 mm head is 3 px
  dots, 1,728 px wide, 360 rows tall. Narrower than the head (320 wide), p = 1 and the
  head's ends are cut off.
- **Fit**: Letterbox fits the clip's width to the head (a 16:9 clip is 324 rows on
  80 mm); Rotate turns it so its width runs down the paper (1,024 rows); Tile is
  Letterbox with the copies end to end along the receipt.
- **Static prints the window afresh every frame with a cold head**, from the first
  visible row of a receipt centred on the window. Rows above the window are not printed,
  so their heat and error are not carried in.
- **Printing's image starts 3 mm below the torn edge**; its rows come from the frame on
  screen when the head reaches them; a frame prints at most a quarter-second of rows
  (from v0.1.1 the frame the unit vote settles on counts the host's own step, so the
  clamp never meets the switch); a tear drops the dither's error and keeps the head's
  heat.
- **The torn edge** is a sawtooth, period 8 dots, 0–2 rows deep, at both ends of a
  Static receipt and the top of a Printing one (the bottom is the slot).
- **Tone is Rec. 601 luma of the clip over paper white**, the input read as
  premultiplied (Resolume hands an effect colour times alpha): t = dot(rgb, luma) +
  (1 − a), so a transparent region prints nothing and a soft edge fades into the paper.
  v0.1.0 assumed straight alpha and printed soft edges as grey dither (the traps).
  Dithered in the signal, not in linear light, as a printer driver hands an 8-bit grey
  to the head.
- **Output alpha**: the paper is opaque (alpha 1 whatever the clip's), off the paper is
  transparent black, and Mix fades colour and alpha together. Resolume's demo clips
  carry alpha (three of the eight surveyed): the rings and the particles print as marks
  on white paper, and round the strip the layer below shows through.
- **Defaults**: 80 mm, Floyd–Steinberg (the firmware's usual), Density 0.5 (a lone dot
  just saturates), Heat Carry 0.4 (c = 0.36), History Control 0.5, **Strobe Blocks 2**
  (above), Print Speed 0.4 (~42 mm/s), Slip 0.15, Static, Tear Length 0.4 (~121 mm),
  Age 0.15, White, Letterbox, Mix 1. Chosen on eight demo clips through `--pipe`.
- **Slips are hashed per row** (receipt row in Static, absolute row in Printing): at Slip
  1 one row in fifty, half repeats and half stalls, 1–4 rows. A repeat in progress is
  not interrupted by another event.
- **History Control acts on the heater's own predicted heat**, not on the last row's bits
  (the other common firmware scheme); at 1 it is perfect for firing heaters.
- **No feed jitter, no re-strobing** (the limits above).
- **No Preset control.** v0.1.1 adds six Arena-native presets in Resolume's own menu
  instead (see *Arena-native presets*); `presets/arena.json` is written by hand.
- **Parameter names** are the spec's, all ≤ 16 characters (`History Control` is 15).
- **Strobe Blocks is a real integer 1..8**; blocks are floor(kN/S) wide, so 5 and 7
  blocks are unequal by a dot.
- **About and attributions** (`StoatworksAbout.h`, `ATTRIBUTIONS.md`) began as hand copies
  adapted from toner's; at release the project was registered and both were generated
  by the fleet's syncs (four About buttons, the guide's URL in).
- **The FFGL submodule was dissociated from the reference clone** (`repack -a -d`, the
  alternates file removed) so this repo does not depend on a path in `~/Projects`.
- **`--cues`** holds the step rules for booleans and events on the cue code itself: this
  plugin has no boolean, and its only events are the About buttons, which open a
  browser. verify.sh steps a real option and a real integer through `--pipe`.

---

## What is actually verified, and what is assumed

### Verified by measurement, on an M4 Max running macOS 26.4 (2026-09-25)

Every number is `tools/verify.sh` against a fresh universal Release build, at 320×180
and 1280×720 (and 320×180 on the software renderer, all passing).

- **Dither.** Bayer's fired fraction is exactly count/64 at ten greys; Floyd–Steinberg
  within 0.0013 (bound 0.0053) at 320×180 and 0.0009 (0.0029) at 1280×720; Atkinson
  within 0.068 (bound 0.13), and exactly blank below d = ⅛ and solid above ⅞.
- **History.** At Heat Carry 0.81 with History Control 0 a 9-dot line is 11 dots from its
  row 4 on, counting from 0 (predicted row 4), and runs on 11 rows below its end
  (predicted 11); with History Control 1 it stays 9 and runs on 3 (predicted 3); every
  row's width right and every density within 1.0 × 10⁻⁷ of the closed form.
- **Budget.** At 2, 3 and 4 blocks every visible dot of four bands within 1.1 × 10⁻⁷ of
  the stated sag; the palest fired dot in view prints at D = 0.021 (2 blocks), 0.35–0.37 (3, by raster: which dots are in view), 0.80 (4); every
  density step between interior fired dots within one dot of a block boundary.
- **Slip.** Repeats of 1 and 3 and stalls of 1 and 3: every row of the window (177 to
  360) where the stated shift says, 0 wrong, and every row moved distinct from its
  neighbour.
- **Grid.** 57,600 pixels (320×180, pitch 1, head at −128) and 921,600 (1280×720, pitch 2,
  head at 64) classified with 0 wrong; every 2×2 cell uniform; the paper spans exactly
  the stated columns.
- **Printing.** 150, 153 and 155 rows after 0.45, 0.46 and 0.47 s at 60, 50 and 30 fps,
  equal to the plugin's own count; the black frame's rows exactly where stated; the
  receipt tore at 240 rows and the new one's top is where stated.
- **Resize.** 11,160 dots (2,981 ink) at 320×180 → 240×136 and 77,760 (29,122 ink) at
  1280×720 → 960×540, all unchanged across the resize.
- **Alpha.** Paper alpha exactly 1 and off-paper 0 from a half-transparent clip, 0.625
  and 0.375 at Mix 0.25, the source itself at Mix 0; a transparent black clip prints
  blank paper.
- **Negative controls.** All seven fail their check, at both rasters and on the software
  renderer (nine from v0.1.1, below).
- **Mutation.** Caught by `--alpha` (above).
- **No dead controls**, all 14, with the four About entries skipped.
- **Every shader compiles** through `glslc`, all 3, as the plugin hands them to the
  driver; no reserved word, `near` or `far` in them.
- **`--pipe`** returns exactly two frames for two and a half, refuses an unknown cue with
  2, exits 1 on a failed render and on a closed stdout (`| head -c 1`, status read with
  bash's PIPESTATUS), steps an option and an integer, ramps a slider; `--cues` holds
  booleans and events.
- **The two slices agree**: under Rosetta the x86_64 harness passes the checks and its
  `--pipe` output on footage is byte-identical to arm64's.
- **The bundle** is universal (`x86_64 arm64`), exports `_plugMain`, carries
  `com.stoatworks.ffgl.receipt` and version 0.1.0, ad-hoc signs, and `oxbow` reports
  `SW Receipt` / `RC01` / `effect` and renders 120 frames through `plugMain`. (verify.sh's
  plist check looked for a hard-coded 0.1.0 then; from v0.1.1 it reads the `project()`
  VERSION from `CMakeLists.txt`, below.)
- **Render cost** (above): 1.7 / 1.9 / 2.6 ms at 720p / 1080p / 4K at the defaults.
- **On footage, by eye only:** eight of Resolume's bundled demo clips (Beat 001, Bass 003,
  Synth 004, Trinity_09, IntoTheGlow_02, OrganicMotions_06, BattleWeapon_Tank_09,
  FogAndDust_3), one frame each at 1280×720 through `--pipe` at the defaults, and four
  seconds of IntoTheGlow_02 in Printing on Tile. Bright-on-black clips print as a banded
  dark-grey receipt with the lit shapes in paper white and the block seam down the
  middle; the three with alpha print their shapes as marks on white paper; Printing
  grows the receipt from the slot and tears it at about 2.9 s. The first defaults'
  black slabs were found this way.

### Added for v0.1.1 (2026-11-29, same machine, macOS 26.4.1)

`tools/verify.sh` green (76 ok), the oxbow step and the Arena presets step included,
against a fresh universal build. Old against new is in the code commit (18d3c13).

- **Instant.** 40 instants drawn three times are the instants drawn once, in Static at
  the defaults and in Printing on Tile, with 40 read-backs, not 120; on a millisecond
  host before the vote, every instant's three draws show the same rows (v0.1.0: 8 of 12
  disagreed).
- **Clock.** Printing on all three hosts: every one of 30 frames on floor(r·t), across
  the switch (v0.1.0: 22 of 30 off on the two hosts an hour in; 122 rows printed by
  frame 8, for 44); the unit settles on frame 8.
- **GL state.** All 18 `--glstate` checks: every item handed back on every draw of
  Static and Printing and after InitGL and DeInitGL, no frame failed, the picture a clean
  context's (v0.1.0: 11 of 18 failed).
- **Alpha.** Premultiplied white at half alpha prints blank paper (v0.1.0: 28,756 dots
  inked at 320×180, 92,677 at 1280×720); a grey of ¼ at half alpha fires exactly 0.375 of
  Bayer's dots (v0.1.0: 0.4375). The four v0.1.0 alpha checks pass unchanged, and opaque
  clips are byte-identical.
- **Construct.** The first constructor 15–16 µs (v0.1.0: 4,315 µs), no folder; after
  InitGL the log is written through a path with a quote in it (v0.1.0: not written).
- **Resolume's clock.** Every check from `--dither` to `--glstate` passes again at
  320×180 under `--host-ms --repeat 3`.
- **Repeat.** 40 `--pipe` frames, Static and Printing: drawn three times under
  Resolume's clock, and on the declared clock, byte for byte the frames drawn once
  (v0.1.0, Printing: 40 of 40 and 32 of 40 differed).
- **Negative controls.** All nine fail their check, at both rasters and on the software
  renderer.
- **Bench at three draws an instant** (`--bench --repeat 3`, load ~30, rough):
  Floyd–Steinberg 5.16 / 5.80 / 7.71 ms → 2.61 / 3.10 / 3.65; Printing 1.12 / 1.26 / 2.51
  → 0.42 / 0.71 / 0.98 (720p / 1080p / 4K). Drawn once, the bench is as before.
- **The bundle**: verify.sh's plist check now reads the `project()` VERSION from
  `CMakeLists.txt` instead of a hard-coded 0.1.0: `CFBundleVersion` 0.1.1, and
  `StoatworksAbout.h` says v0.1.1.
- **The demo**: shaders re-spliced; `check_port.sh` 473 frames identical.
- **Arena presets.** verify.sh's "Arena presets" step: the compiled-in XML is what
  `presets/arena.json` says.
- **In Arena 7.29 on macOS**, through its REST API: the plugin loaded, all six presets
  are listed and each recalls exactly (`arena_presets.py check`), and each was drawn
  there as a still on a test picture (`arena_presets.py shots`, a contact sheet). None
  was checked moving.

### Assumed, or not done

- ☠️ **In Resolume, only driven through REST.** On macOS, v0.1.1's presets were checked
  in Arena 7.29 (above); the repeat guard, the switch, the premultiplied read,
  `HostGLState` and the quiet constructor are proven by the harness against what Arena
  is known to do, not watched in Arena. The harness now models Resolume's clock
  (milliseconds, the unit voted, three draws an instant) and a host that leaves a PBO
  bound; whether Resolume actually leaves one bound, and what the read-back stall costs
  inside a real composition, are unmeasured. Everything else was compiled, rendered and
  measured offline against the real plugin class in a headless CGL context, plus an
  `oxbow` load.
- **The printer's constants are chosen, not measured** (above).
- **Feed jitter and re-strobing** are not modelled.
- **Windows: gated, not shown.** CI's MSVC build compiled first time (vcpkg GLEW); the
  release DLL passed the fleet's Arena gate 9/9 on win-lab (Arena 7.27.1, Mesa
  llvmpipe, no GPU) with all 14 controls and Opacity live (Print Speed and Tear Length
  under Mode Printing; `plugin-bench/arena/expect/receipt.json`). That was v0.1.0.
  Nothing about a GPU or speed on Windows. v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- **CI runs none of the new v0.1.1 checks**, only what grew inside its old ones: its
  Physics step is still v0.1.0's list (`dither` to `alpha`, whose two keyed-clip checks
  come along, and `negative`, which now holds nine) at 320×180. `--instant`, `--clock`,
  `--glstate`, `--construct`, the pass under `--host-ms --repeat 3`, the `--pipe` repeat
  step and the Arena presets step are `verify.sh` only. The workflow is unchanged.
- **Footage judged by eye**, not measured; eight clips.
- **Not verified at 4K**, only benchmarked there.
- **No OpenFX port, no Preset control** (six Arena-only presets, below). The user guide
  is `docs/USER-GUIDE.md` (the website builds its page and `docs/USER-GUIDE.pdf` from
  it).
- **The GPU wavefront's cost is an estimate**, not a measurement.
- **Nothing has been through a show.**

---

## The browser demo

`demo/` is served at https://receipt-demo.stoatworks-labs.com/ (a Worker route over a
proxied AAAA `100::` record; `deploy.yml` redeploys on a push to main). It is a page, not
the plugin, and its two halves are not equally faithful:

- **The shaders are the plugin's.** `kVertex`, `kSample` and `kDisplay` are spliced into
  `demo/plugin.js` unedited (`demo/tools/splice_shaders.py`); `demo/tools/check_shaders.py`
  compares them character for character and `tools/verify.sh` runs it.
- **The print engine is a JavaScript PORT** (`demo/printer.js`) of `Model.h`, `Controls.cpp`,
  `Printer.cpp` and the CPU half of `Receipt::ProcessOpenGL`, because a browser cannot run
  the C++. Doubles, the same order of operations, no fused multiply-add (matching
  `-ffp-contract=off`), floats wherever the C++ stores one.
- **The port is checked against the C++, exactly.** `demo/tools/check_port.sh` builds
  `refprint.cpp` against the unchanged `Printer.cpp` and `Controls.cpp` and against text it
  cuts out of `Receipt.h` (Stats, ParamID, every private member) and `Receipt.cpp`
  (floorDiv/floorMod, dataTones, printPaperRow, resetPrinting, and all of ProcessOpenGL, with
  GL stubbed), then compares: 12 control laws at 1,012 host values, HashInt, SlipAt over
  600,000 rows; every fired bit, float density and double heat over 566,784 dots of Printer;
  and 473 frames of Static and Printing (every block count, all three dithers and fits, both
  widths, slips at 1, the ring wrapped, a tear every few frames, a resize, a head change, a
  clock that stalls, jumps and runs backwards) — the paper, the uploaded rows and every
  uniform. All identical (2026-09-25, and again on v0.1.1's code, 2026-11-29, with
  `refprint.cpp` stubbing `HostGLState` and defining `repeatDraw()` as false: see the
  traps). Mutations of printer.js it catches: Bayer's `>` as
  `>=`, a stall keeping its last strike, 23 lead rows, a tear keeping the dither's error, a
  slip-hash constant, heat reset each Printing frame, history control reassociated. Not
  caught: two one-ulp reassociations (Floyd–Steinberg's tone plus error, the lateral
  spread) that moved no bit and no float density on these cases, and three that are exact
  equivalents. What it cannot see: the sample pass (its tones are the script's), and the
  page's own GL calls.
- **Gaps the page states:** its tones come from the browser's GPU, so an ulp can move a
  dither decision and the dots are not evidence of the plugin's; Printing runs on the page's
  clock with its unit declared (no unit vote, so no switch, and each frame is drawn once,
  so no repeat guard); Strobe Blocks is a dropdown of 1..8; no clip with transparency (the
  generated clips are opaque; the kit premultiplies, as Resolume does, and from v0.1.1 so
  does the plugin's sample pass, spliced into the page, so a soft edge would print alike);
  the browser scales the canvas; no Perturb hooks, forced slip or About block; no audio
  path. The Arena presets are Resolume's menu, not a control, so the page keeps its own.

---

## Open questions

- **Should the read-back be a frame late?** A pixel-buffer read of last frame's image
  would take the stall out of the host's pipeline for a frame of latency on one layer.
  Worth measuring inside Resolume before deciding.
- **Should Heat Carry be per second** (a cooling time constant) rather than per row, so
  that a slow print carries less heat than a fast one, as a real head does?
- **Should dark footage have a driver curve?** Two blocks make it a banded grey, which
  is the budget's truth; a printer driver would also lighten the image for the dot gain.
  That would change what `--dither` states (the tone after the curve, not the clip's),
  and the spec asks for the input tone, so it is not here.
- **Should the budget re-strobe** (a dense row in more strobes, full density) as an
  option beside the sag?
- **Should Static carry the heat and error of the receipt above the window** instead of
  starting cold at the window's top?
- **Should Rotate turn either way**, and should Tile's copies have a gap (a cut between
  receipts)?

---

## Arena-native presets (v0.1.1)

Six presets in Resolume's own preset menu, written by the fleet kit
(`~/Projects/infrastructure/stoatworks-backend/resolume-presets/`), all Arena-only:
Fresh Till Roll (Heat Carry 0.2, History Control 0.8, 4 blocks, no slip, no age), Flat
Battery (Density 0.3, Heat Carry 0.7, History Control 0.1, 1 block, Slip 0.4), Wallet
Receipt (Atkinson, Density 0.45, Age 0.85, Ivory), Live Slit-Scan (Printing, Print Speed
0.6 ≈ 91 mm/s, Tear Length 0.6 ≈ 235 mm), Slow Ticket (Printing, Bayer, Print Speed 0.15
≈ 7.6 mm/s, Tear Length 0.2 ≈ 53 mm, Heat Carry 0.6, History Control 0.3, 3 blocks, Slip
0.3, Canary) and Pink Ordered Dots (Bayer, Density 0.7, Heat Carry 0.1, History Control
1, 8 blocks, Pink). Every one sets Mode, Dither, Density, Heat Carry, History Control,
Strobe Blocks, Slip, Age and Paper Tint; only the two Printing presets set Print Speed
and Tear Length (which act only in Printing), so the Static ones write those two at
their defaults. Ledger keyed `RC01`.

- **There is no Preset control, so every preset is Arena-only and
  `presets/arena.json` is written by hand.** Edit it, then run
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`,
  which writes `presets/arena/**.xml`. `cmake/ArenaPresets.cmake`
  (`arena_presets_embed(receipt_core … RC01)`) compiles that in, so commit both: the
  build needs nothing but CMake. verify.sh's "Arena presets" step runs the kit's
  `build . --check` and fails if the XML is stale; it is skipped loudly when the kit is
  missing (`ARENA_PRESETS_KIT` overrides the path).
- **Choices are written by option NAME** ("Printing", "Floyd-Steinberg", "Canary"),
  looked up in `presets/arena-schema.json`'s stored values, never by position.
- **`keep` (no preset touches them):** Width (the head, so the dot size and the
  framing), Fit, Mix and Arena's Opacity. The About block is text and buttons: never
  carried. Fit is kept in the Printing presets too, so in Letterbox they print one copy
  of the frame per receipt; the user sets Tile.
- **Against a running Arena:** `arena_presets.py harvest <worktree>` re-reads the
  control list into `presets/arena-schema.json` (15 controls, 3 choices; redo it when a
  control changes); `check` and `shots` need Arena restarted on the new build, because
  it reads the preset folder once, at startup.
- **The install:** the constructor calls `installBundled` once per process, only
  inside Arena or Avenue, so the constructor may touch the disk there (its logger,
  `presetLog`, opens the log itself). It replaces only a preset it wrote and the user
  hasn't edited, and never deletes one, so a renamed or dropped preset stays on users'
  disks: keep the names stable. `STOATWORKS_ARENA_PRESETS=off` stops it.
  `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the kit's
  `sync.sh`: fix the master, never here.
- Names are file names: Arena drops commas from a listed name, and the kit's `build`
  refuses one.
- In Arena 7.29 on macOS all six were listed, recalled exactly and drawn as stills,
  never watched moving.

---

## Siblings

- **toner** — a print engine with a supply that runs short; the AGENTS.md shape; the
  alpha decision (the demo clips carry alpha).
- **filament** — the harness's clock and unit voting, the software-renderer pass, typed
  cues that step.
- **slope** — serial state along the scan, and why its chunked scheme does not reach a
  2-D error diffusion.
- **teletext** — a 1-bit device whose decisions are the CPU's, after a read-back.
- **tinsel** — `PassBuffer`, `sweep.py`, and the fleet's trap list.
- **graticule** — the notes, and the provisional About.
- **oxbow** — `oxbow probe` and `oxbow selftest` are what load this bundle as a host.
