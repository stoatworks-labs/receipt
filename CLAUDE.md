# receipt

A thermal receipt printer as an FFGL **effect** for Resolume Arena/Avenue.
C++/GLSL, CMake MODULE → universal `.bundle` (macOS) + Windows `.dll`. MIT.

Read `AGENTS.md` before changing the model (`Model.h`, `Printer.cpp`), the feed
(`Receipt.cpp`), the shaders, the control laws, the defaults or the harness's
tolerances.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Universal (what ships, and what `verify.sh` builds): `cmake -B build-universal -DCMAKE_BUILD_TYPE=Release`
- Build: `cmake --build build --parallel 4`
- Install into Arena: `cmake --install build` — **not run from a session**, it writes
  into `~/Documents/Resolume Arena/Extra Effects`
- Render a frame offline: `./build/rctest --out /tmp/f.png --size 1920x1080`
- Set anything by name: `--set "Strobe Blocks=6" --set "Heat Carry=0.8" --set "Mode=1"`
  (0..1 for sliders, the element index for options, the integer for Strobe Blocks)
- List parameters, kinds, defaults and ranges: `./build/rctest --list`
- The exact GLSL the plugin compiles: `./build/rctest --dump-shaders DIR`
- Footage through the real plugin — **`--pipe`**, raw RGBA frames in, raw RGBA frames
  out, with `--size WxH`, `--fps N` (frame n is clocked at n / fps seconds: Printing
  scrolls in that time) and an optional `--script` of `frame Parameter Name value`
  cues. A slider ramps linearly between a name's cues; an option, a boolean and an
  integer STEP (they hold the last cue at or before the frame); an event fires on its
  cue frame only; every track holds before its first cue and after its last. A cue
  naming no parameter exits 2 before any frame; a partial frame at the end of stdin
  ends the stream with exit 0; a failed render or a closed stdout exits 1 (SIGPIPE is
  ignored so a closed stdout is a failed write, not a 141):
  `ffmpeg … -f rawvideo -pix_fmt rgba - | ./build/rctest --pipe --size 1920x1080 --fps 30 [--script cues.txt] | ffmpeg …`

## Verify
- Everything: `tools/verify.sh` (fresh universal build + glslc + reserved words + the
  offline checks + every rendered check at 320x180 AND 1280x720 AND on the software
  renderer + the rendered checks again under Resolume's clock (`--host-ms --repeat 3`)
  at 320x180 + `--construct` + the --pipe repeat step + the --pipe contract + the sweep +
  the bench + the bundle (its version read from `project()`) and oxbow + the Arena
  presets; about 30 s here)
- The dither's tone on flat greys, within each dither's bound: `./build/rctest --dither`
- A line thickens by what the heat carry predicts, not under history control: `./build/rctest --history`
- A block over the budget sags as stated; banding on block boundaries: `./build/rctest --budget`
- A forced repeat or stall moves exactly the stated rows: `./build/rctest --slip`
- Every dot on its whole-pixel cell: `./build/rctest --grid`
- Printing in elapsed time at 60/50/30 fps, and the tear: `./build/rctest --printing`
- A mid-print resize keeps the paper: `./build/rctest --resize`
- The output alpha, and a keyed (premultiplied) clip's tone: `./build/rctest --alpha` (6)
- The host's habits (Arena 7.29), GL: `--instant` (three draws of an instant are one:
  same rows, same picture, one read-back; 3), `--clock` (a ms host an hour in, a
  seconds host an hour in, a ms host from 0, the unit voted: Printing on schedule across
  the switch; 3), `--glstate` (a dirtied host round InitGL, Static and Printing draws and
  DeInitGL: every item handed back, the picture a clean context's; 18)
- `--repeat N` (any check, the bench, `--out`, `--pipe`) draws every frame N times at one
  SetTime; `--host-ms` sends SetTime in milliseconds an hour in and leaves the unit to
  the vote (the wall clock injected in lockstep, 4 ms on per repeat draw). verify.sh runs
  dither..glstate with `--host-ms --repeat 3` at 320x180. `--bench --repeat 3` reports ms
  per instant
- `./build/rctest --construct`: the process's FIRST constructor under 1 ms, no log
  folder; after InitGL the log is written through a path with a quote in it. `main()`
  runs it first, in its own context; run it alone
- The checks can fail: `./build/rctest --negative` (9); one perturbation verbosely:
  `./build/rctest --history --perturb 1` (bits in `Model.h`; 128 is v0.1.0's clock,
  every draw counted and the switch a jump, against `--instant` and `--clock`)
- No GL (what CI runs first): `./build/rctest --offline` = `--laws --names --cues`
- Every rendered check takes `--size WxH`; CI runs v0.1.0's list (dither..alpha and
  negative) at 320x180 with `--allow-no-gl`. `--instant`, `--clock`, `--glstate`,
  `--construct`, the `--host-ms --repeat 3` pass, the repeat step and the Arena presets
  step are verify.sh only
- CI's renderer on this Mac: `RCTEST_RENDERER=software ./build/rctest --dither --size 320x180`
- Shaders through glslc: `tools/check-shaders.sh build/rctest`
- No dead controls: `python3 tools/sweep.py` (`--size WxH`, `--jobs N`)
- Render cost by stage: `./build/rctest --bench` (720p, 1080p, 4K; best of three; shared machine)
- What a host sees: `~/Projects/resolume/oxbow/build/oxbow probe build-universal/Receipt.bundle`
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's
  `arena_presets.py build . --check` (kit path overridable with `ARENA_PRESETS_KIT`;
  skipped loudly without the backend checkout)

## Arena presets
- SW Receipt (`presets/arena/Video Effects/SW Receipt/`) has six, all Arena-only (there
  is no Preset control): Fresh Till Roll, Flat Battery, Wallet Receipt, Live Slit-Scan,
  Slow Ticket, Pink Ordered Dots. Ledger `RC01`
  (`arena_presets_embed(receipt_core … RC01)`).
- **`presets/arena.json` is hand-written.** Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit both:
  the build only embeds the XML. Choices are by option NAME, looked up in
  `presets/arena-schema.json`.
- `keep`: Width, Fit, Mix, Opacity. Print Speed and Tear Length only act in Printing:
  the two Printing presets set them, the Static ones write their defaults. The About
  block is never carried.
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a
  running Arena; redo it when a control changes. `check` and `shots` need Arena
  restarted on the new build.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the
  kit's `sync.sh`; edit the master. The constructor calls `installBundled`, which
  writes only inside Arena/Avenue, once per process, and never deletes: keep preset
  names stable once shipped.

## Notes
- **The print is the CPU's.** The sample pass (GPU) fits the clip to the head's dots and
  is read back; `Printer.cpp` dithers, applies history control, the supply's budget, the
  heat and the paper's response, in double, row by row; the display pass (GPU) draws the
  dots. Floyd–Steinberg and Atkinson are serial in both directions and GLSL 4.10 has no
  image stores (AGENTS.md has the measurements). 1.2 ms a frame whatever the raster.
- **The core is built with `-ffp-contract=off`** so the arm64 and x86_64 slices dither
  alike (a fused multiply-add is one ulp, and one ulp is a different dot). Measured
  identical under Rosetta with it; also identical without it, on the frames tried — it
  is a precaution.
- **The printed paper lives at head resolution**, a ring of 4096 rows of N dots on the
  CPU and in a texture whose size depends only on the head. An output resize keeps it;
  a change of Width (a new head) clears it.
- **Printing's time is the host's, frame-relative, in double**, with the fleet's unit
  voting (seconds or milliseconds); a frame prints at most a quarter-second of rows; the
  first frame primes the clock and prints nothing. `SetClockScaleForTest(1)` declares
  the harness's unit, so the harness's declared clock never meets the vote: anything
  about the vote or the switch needs `--host-ms`, `--clock` or `--instant`, which pace the
  vote's wall clock with `SetWallClockForTest` (against the real wall the vote never
  agrees, the harness is too fast). `ClockScaleForTest()` is 0 until the unit is voted.
- **The frame the unit is settled on steps by the host's own frame** (the one the vote
  just measured), never across the two clocks: their difference is the host's origin,
  and the quarter-second clamp turned it into a lurch of paper (122 rows printed by frame 8, for 44).
- **Repeat draws:** Resolume draws every instant 2+ times at one SetTime. `repeatDraw()`
  (before `nowSeconds()`, which only the draws that count call): a step under
  `kRepeatSeconds` (0.0005; raw units until the unit is known) moves nothing, not the
  clock and not the vote's baseline, for up to `kMaxRepeats` (8) in a row; more is a
  stopped clock.
- **A repeat whose `DrawKey` matches the last draw that printed runs only the display
  pass**: no sample, read-back, print or upload (`Stats.redrawn`; `Stats.readBacks`
  counts the read-backs). `DrawKey` is every parameter but Age, Paper Tint and Mix (the
  display's), the sizes in and out and the test hooks: anything new that shapes the
  print goes in it. The display's geometry lives in members for the redraw.
- **`HostGLState` (`GLState.h`)** wraps InitGL, ProcessOpenGL and DeInitGL: the host's
  viewport, clear colour, blend/depth/scissor/cull, program, VAO, array buffer, units 0-1
  and the active unit, draw and read framebuffers, pack/unpack buffers, alignments and
  row lengths saved on entry and restored on every return; blend, depth, scissor and
  cull off and no pixel buffer bound for the passes. **A host's bound pixel-unpack buffer
  makes the texture allocations fail** (every frame, on v0.1.0's code): `ClientTransfer`
  only ever covered the transfers. `--glstate` dirties all of it first.
- **Never call `diag::init` from the constructor**: InitGL calls it, and the folder is
  made with mkdir(2), never a shell (a quote in the path broke `mkdir -p '…'`). The one
  disk touch the constructor makes is the preset installer inside Arena/Avenue, whose
  logger (`presetLog`) calls `diag::init` itself.
- **Static centres the receipt, and the image on it, on the window; Printing starts the
  image 24 rows (3 mm) below the torn edge.** Fit's Letterbox and Tile print the same
  rows wherever the window lies inside the image (at 320x180 always), so the sweep
  compares Letterbox with Rotate.
- **The paper is opaque and off the paper is transparent black** (alpha 0), whatever the
  clip's alpha; Mix fades colour and alpha together. A transparent clip prints blank.
- **The input is premultiplied**: the sample pass's tone is dot(rgb, luma) + (1 − a), the
  clip over white paper as it stands (v0.1.0 took straight alpha and printed soft edges
  as grey dither). Opaque clips are unaffected, byte for byte.
- **The display takes `mix` only below Mix 1**, so a full-wet frame never depends on
  `mix( a, b, 1.0 ) == b`, which GLSL does not promise.
- **A source-aligned dot edge needs c W / N to be an integer**: at 1280 and 320 wide and
  576 dots that is every ninth dot, so the harness's lines and bands are 9 dots wide.
- `SetParamInfo` clamps a STANDARD default into 0..1; `SetParamInfof` reads its default
  out of `params[]`, so fill `params[]` first. Options are mapped by index in
  `Controls.cpp`; Strobe Blocks is a real `FF_TYPE_INTEGER` with `SetParamRange(1, 8)`.
- Override `SetTextParameter` to return FF_SUCCESS for the About block, or no host can
  instantiate the plugin at all.
- `receipt_core` is an OBJECT library, not STATIC — the plugin registers itself from a
  file-scope constructor nothing references by name.
- `FFGLScopedFBOBinding.h` is not in the umbrella header; include it by hand.
- Parameter names are unique and 16 characters or under (`History Control` is 15).
- macOS build must be universal. Verify with `lipo`, never the build log.
- FFGL id is `RC01`, display name `SW Receipt`.
- Public at https://github.com/stoatworks-labs/receipt, released v0.1.0 (2026-09-25);
  v0.1.1 next (the Arena presets and the host fixes).
- Git from a session: `git -C` with the literal absolute path of the checkout or
  worktree (`~/Projects/resolume/receipt/…`) — the worktree guard reads the session's
  primary directory otherwise.

## Browser demo
- `demo/` is served at https://receipt-demo.stoatworks-labs.com/ by this repo's Worker,
  through a proxied AAAA `100::` DNS record + a route (the zone is out of custom domains;
  deleting the record takes the page dark with green deploys). A push to main deploys it
  (`deploy.yml`); by hand: `cf-run npx wrangler deploy`. Verify by content:
  `curl -s 'https://receipt-demo.stoatworks-labs.com/?cb=1' | grep -o '<title>[^<]*'`
- The shaders in `demo/plugin.js` are spliced from `source/Shaders.cpp` by
  `python3 demo/tools/splice_shaders.py` and checked by `demo/tools/check_shaders.py`.
- `demo/printer.js` is a hand PORT of `Model.h`, `Controls.cpp`, `Printer.cpp` and the CPU
  half of `Receipt.cpp`. `demo/tools/check_port.sh` compares it with the plugin's own C++
  exactly (it cuts `Receipt.h`'s members and `Receipt.cpp`'s feed and `ProcessOpenGL` out
  of the source at run time, so renaming or moving those breaks the check loudly).
  Change the engine, the feed or a control law: change printer.js too. The GL calls in
  `plugin.js` only a reader checks.
- `check_port.mjs` finds the `nowSeconds()` declaration in `Receipt.h` by a regex that
  needs its one-line `/// The host's clock in seconds…` comment directly above it.
  `refprint.cpp` compiles all of `ProcessOpenGL`, so anything new it calls needs a stub
  there (it stubs `HostGLState`, reading only the viewport, and defines `repeatDraw()`
  as false, so the redraw path is `rctest --instant`'s to check).
- `demo/vendor/` is the shared kit: never edit it; re-run
  `stoatworks-backend/resolume-demo/sync.sh receipt`.

## Not done yet
- **In Resolume on macOS, only driven through REST**: v0.1.1 loaded in Arena 7.29, all six
  presets listed and recalled exactly (`arena_presets.py check`) and drawn as stills
  (`shots`), never checked moving. Everything numeric is measured offline on macOS, plus an
  `oxbow` load. Footage seen only through `--pipe` (eight of Resolume's demo clips), by eye.
- Windows: CI builds it; v0.1.0's release DLL passed the Arena gate 9/9 on win-lab
  (software rendering). v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. No OpenFX port, no Preset
  control (the six presets are Arena-only).
- `StoatworksAbout.h` and `ATTRIBUTIONS.md` are GENERATED by the backend's
  `sync-about.py` and `sync-attributions.py`; never hand-edit them.
- The user guide is `docs/USER-GUIDE.md`; `docs/USER-GUIDE.pdf` is generated by the
  website's `build_guides.py receipt`.

## Diagnostics

`source/Diag.{h,cpp}` — log file only, no crash handler (this runs inside Resolume).
The folder (mkdir(2)) and file are made from InitGL, never by the constructor.

    ~/Library/Logs/receipt/receipt.YYYY-MM-DD.log        (macOS)
    %LOCALAPPDATA%\receipt\logs\receipt.YYYY-MM-DD.log   (Windows)
