# Receipt user guide

Receipt is the picture printed by a thermal receipt printer, for
[Resolume](https://resolume.com) Arena and Avenue, as an FFGL effect. It prints each frame the
way a thermal printer does, with a line of tiny heaters (eight to the millimetre) pressed against
heat-sensitive paper and fired one dot row at a time.

So it doesn't draw a "receipt look" over the clip. There's no ink: the paper darkens where it gets
hot enough, so the dither, the thickened lines, the tails below every mark, the pale banded dark
areas and the stretched rows are all the heat's doing rather than anything somebody drew. The
result looks like every till receipt you've ever tried to claim on expenses.

![The test card printed on an 80 mm receipt: dithered greys, vertical lines that run on below their ends, a full-width rule printed pale grey where the thin vertical lines stay black, a large solid printed as a mottled, sagging dark grey, and text-like marks each trailing a smear of heat below it](hero.png)

*The repo's test card through the plugin at its defaults, rendered by the offline harness rather
than captured from Resolume, over a dark background so the paper's edges show.*

> **Before you rely on this:** this is **v0.1.1**, and still early days. The printer is
> measured rather than asserted, by a harness that drives the real plugin class and reads each
> claim back out of the picture, at two rasters and on Apple's software renderer: on ten flat
> greys the Bayer dither fires exactly its count of 64 dots, Floyd–Steinberg is within 0.0013 of
> the tone (against a derived bound of 0.0053) and Atkinson within 0.068 (bound 0.13), and
> Atkinson prints nothing at all below an eighth; at a heavy heat carry a 9-dot line widens to 11
> dots from the row the heat model predicts and runs on 11 rows below its end, and under full
> History Control stays 9 dots and runs on 3; a strobe block over the supply's budget prints at the
> stated sag to 10⁻⁷, and every step in density sits on a block boundary; forced slips move exactly
> the stated rows; every dot lands on its whole-pixel cell; Printing prints the same rows at 60, 50
> and 30 frames a second; a resize mid-print keeps every dot; and, clocked as Resolume clocks a
> plugin (milliseconds, every moment drawn three times), the extra draws feed no paper, Printing
> keeps to its schedule across the switch onto Resolume's clock, and the host's drawing state
> comes back as it was. Eight faults put in on purpose are shown to make nine of those checks
> fail, and all 14 controls are shown to change the picture.
>
> **The printer's constants are chosen, not measured from a real printer**: the paper's threshold
> and saturation, how far a heater's heat reaches the paper beside it, the supply's dot budget and
> the dye's optical density. The shape of the paper's response (nothing, then a steep rise, then
> saturation) is the real one; the numbers are this plugin's. The print runs on the CPU after a
> read-back from the GPU, about 1.2 ms a frame; **what that read-back's stall costs inside a real
> Resolume composition hasn't been measured.**
>
> On macOS, Resolume has only driven v0.1.1 through Arena's REST API: it loads in Arena 7.29, and
> its six presets are listed, each recalls exactly, and each was drawn there as a still on a test
> picture, never watched moving. The fleet's own test host, `oxbow`, has run it too.
> On Windows, a build of v0.1.0 loads, registers and renders in Resolume Arena 7.27.1, with
> every control matching what the plugin declares (the fleet's Arena gate, 9 of 9 checks), on
> software rendering (win-lab, Mesa llvmpipe, no GPU), so that says nothing about a GPU or about
> speed. All 14 controls, and Arena's own Opacity, were shown moving the picture there (Print Speed
> and Tear Length with Mode set to Printing). v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
> Try it on a spare layer before you put it in a show.
>
> This codebase was created with AI assistance, directed and reviewed by a human author.

---

## Installing

Every download has one effect in it, **SW Receipt**. Drop it into Resolume's effects folder and
restart Resolume:

```
macOS    ~/Documents/Resolume Arena/Extra Effects/
Windows  %USERPROFILE%\Documents\Resolume Arena\Extra Effects\
```

Avenue uses the same layout under its own folder name. The effect then turns up in the effects
browser as **SW Receipt**.

The macOS download is a universal build (Apple silicon and Intel), as a `.dmg` or a `.zip`.
It's **Developer ID-signed and notarised**, so the bundle just loads. The Windows download is an x64 installer or a `.zip`. It isn't code-signed,
so the installer trips SmartScreen once: **More info** → **Run anyway**.

---

## A thermal printer has no ink

The head of a receipt printer is a fixed row of resistive heaters: 576 of them across an 80 mm
roll, 384 across 58 mm, eight to the millimetre. The stepper motor pulls the paper past it one
dot row at a time, and for each row the firmware decides which heaters to fire. Where a heater
fires, the paper under it gets hot and its dye develops. So the physics of heat is the whole look,
and the plugin runs that physics row by row:

- **Tone is a dither.** A dot is on or off, so a grey has to be a pattern of dots: an 8 × 8 Bayer
  matrix, Floyd–Steinberg's error diffusion or Atkinson's, in raster order, as a printer's firmware
  does it.
- **A heater that fired is still warm on the next row.** Each heater keeps some of its heat, so
  the next dot there gets hotter than the first, and some of the heat reaches the paper beside it.
  Vertical lines thicken by a dot each side, every mark runs on in a tail below itself as its
  heaters cool, and dark areas block up. The firmware's **History Control** shortens a warm
  heater's strobe by the heat it predicts is left, which stops the thickening, but it can't
  cool a heater that isn't firing, so the tails below a mark's end stay.
- **The supply can only fire so many dots at once.** The head is strobed in blocks, and a block
  with lots of black dots draws more current than the supply can give, so its strobe sags. Dense
  rows print paler, and a row whose blocks differ in coverage bands at the block boundaries. Dark
  footage prints as a banded grey rather than a black slab.
- **The roller slips.** Now and then a row is repeated on the paper, stretching the picture, or
  the paper stalls while the data moves on and a dark band is overprinted.
- **Paper ages.** An old receipt is pale and yellowed, the print gone brown.

In **Static** mode each frame is printed as a whole receipt. In **Printing** mode the receipt
comes out of the slot in real time: each new row is printed from the frame on screen when the
head reached it, so the paper is a slit-scan of time, and it tears off at the tear length.

---

## Start here

Put SW Receipt on a layer with a clip that has **a subject on transparency**, such as the bundled
demo clips with the tank, the dancers, the astronaut, the rings or the metal sphere. Transparent
areas print as blank paper, so a subject on transparency prints as marks on a receipt. Busy
full-frame clips (the skulls) print well too. Out of the box you get an 80 mm roll,
Floyd–Steinberg, a little heat carried from row to row with half History Control, two strobe
blocks, Static mode, a little age and white paper.

Then:

1. **Mode → Printing, Fit → Tile.** The receipt now comes up out of the slot at about 42 mm/s,
   printed from whatever's on screen as the head reaches each row, so anything that moves smears
   down the paper. It tears off at about 121 mm and a new one starts. **Print Speed → 0.25** for a
   slow cheap printer (17.5 mm/s), or higher for a fast one. (In Letterbox, each receipt carries
   one copy of the frame just below its torn edge and blank paper after it; Tile prints the frame
   on every row, which is what you usually want in Printing.)
2. **Mode → Static, Dither → Bayer, then Atkinson.** Three kinds of dot pattern. Atkinson's
   throws a quarter of the error away, so it's punchier: pale greys go to white and dark greys to
   black.
3. **History Control → 0, Heat Carry → 0.95**, on a clip with thin lines (the rings). Every line
   thickens and trails a long tail below it. Then bring **History Control** back up to 1: the
   lines thin again, and the tails below their ends stay.
4. **Strobe Blocks** on a dark full-frame clip (the AV Beat loops). At 2, the dark prints as a
   banded grey. At 1 the whole head is one block and it sags nearly to white. At 4 it prints near
   black, and at 8 each block is under the budget and the dark prints solid.
5. **Age → 1**, then **Paper Tint → Canary** or **Pink**, for an old receipt out of a drawer.

**Every slider is declared to the host as 0 to 1.** The value each position stands for is given
with each control below.

---

## The Printer group

**Width:** **58 mm** or **80 mm**; 80 mm by default. The roll, and so the head: 384 or 576 dots.
The head spans the output's width at a whole number of pixels per dot, centred: at 1080p an 80 mm
head is 3 px dots (1,728 px wide) and a 58 mm head is 5 px dots (1,920 px). An output narrower than
the head (under 576 px) cuts off the head's ends. Changing Width starts new paper.

**Dither:** **Bayer**, **Floyd-Steinberg** or **Atkinson**; Floyd-Steinberg by default. How a
grey becomes dots. **Bayer**: an 8 × 8 ordered matrix, a regular crosshatch. **Floyd-Steinberg**:
each dot's error is spread to the next dot and the three below (7, 3, 5 and 1 sixteenths), the
firmware's usual. **Atkinson**: an eighth each to six neighbours, a quarter of the error thrown
away, so light and dark ends go clean. The tone is the clip's Rec. 601 luma laid over white
paper, so a transparent area prints nothing and a keyed clip's soft edges fade into the paper.
From v0.1.1 the clip is read as premultiplied, which is how Resolume hands an effect its input;
v0.1.0 read it as straight alpha and printed those soft edges as grey dots.

**Density:** 0 to 1, default 0.5. The strobe's energy: half the paper's saturation at 0, one and
a half times it at 1. At the default a lone dot just saturates; lower and single dots print grey,
higher and the heat spreads further.

**Heat Carry:** 0 to 1, default 0.4. How much of a heater's heat is left at the next row: the
carry is 0.9 × the value (0.36 at the default). 0 is a head that cools completely between rows.
Toward 1, lines thicken, marks trail long tails, and dark areas block up.

**History Control:** 0 to 1, default 0.5. How much of the predicted leftover heat the firmware
takes off a firing heater's strobe. At 1 a firing heater always delivers exactly its nominal
energy, so lines stop thickening; nothing can cool a heater that isn't firing, so the tail below
the end of a mark stays.

**Strobe Blocks:** 1 to 8, default 2. The head is strobed in this many blocks across its width;
a block that fires more than 96 dots sags in proportion (half its energy at 192 dots). Fewer
blocks, more sag: at 1 dark footage prints pale, at 2 it prints a banded grey, and there's a cliff
between 2 and 3 where the carried heat takes over and the dark blocks up to near black. Blocks are
a whole number of dots wide, so 5 and 7 blocks differ by a dot.

## The Feed group

**Print Speed:** 0 to 1, default 0.4. Printing only. The paper speed: 2 + 248 × value² mm/s,
about 42 mm/s at the default and 250 at the top, at 8 rows a millimetre. At 1080p the window is
360 rows, 45 mm of paper, so at the default a row crosses the screen in about a second.

**Slip:** 0 to 1, default 0.15. How often the roller slips: up to one row in fifty at 1
(0.02 × value²). Half the slips repeat a row on 1 to 4 more paper rows, stretching the picture;
half stall the paper while 1 to 4 more rows of data strike the same paper row, overprinting a dark
band and skipping those rows. The slips are fixed to the paper's rows, so in Static a still clip
has the same slips every frame. They show on edges and thin lines; in a solid black area a
repeated black row changes nothing.

**Mode:** **Static** or **Printing**; Static by default. **Static**: every frame is printed as a
receipt centred on the window, afresh from its first visible row with a cold head. **Printing**:
the receipt scrolls up out of the slot at the bottom at Print Speed; each new row is printed from
the frame on screen when the head reached it, the head's heat and the dither's error carried from
row to row; at Tear Length it tears (a new receipt, the dither reset, the head still warm). The
first frame after the effect starts prints nothing: it sets the clock.

**Tear Length:** 0 to 1, default 0.4. Printing only. The receipt's length before it tears:
30 + 570 × value² mm, about 121 mm at the default and 600 mm at the top. In Letterbox the frame
sits 3 mm below the torn edge, so a long receipt is mostly blank paper; use Tile.

### Printing and Resolume's clock

For the first few frames the plugin runs on its own steady clock while it works out whether the
host counts time in seconds or milliseconds, then it switches to the host's. From v0.1.1 the frame
it switches on prints one frame's rows like any other. Before, it took the difference between the
two clocks as elapsed time and printed a quarter of a second of paper at once: a jump of the
receipt a few frames after the effect started (on the eighth frame: by then 122 rows had printed
instead of 44).

Resolume draws each moment more than once, for its preview, its output and its thumbnails. From
v0.1.1 only the first draw of a moment feeds paper; the others show the same receipt. Before, in
the first frames, while the plugin was still on its own clock, each extra draw fed paper of its
own, so the preview and the output showed different rows.

## The Paper group

**Age:** 0 to 1, default 0.15. The print fades and turns brown, the stock yellows, and near the
end where it was held the background develops a little grey. 0 is a fresh receipt.

**Paper Tint:** **White**, **Ivory**, **Canary**, **Pink**, **Blue** or **Green**; White by
default. The stock's colour, as the coloured rolls sold for tills and tickets. I chose the
colours by eye.

**Fit:** **Letterbox**, **Rotate** or **Tile**; Letterbox by default. How the clip lands on the
paper. **Letterbox**: the clip's width fits the head, so a 16:9 clip is 324 rows of an 80 mm
receipt. **Rotate**: the clip is turned so its width runs down the paper (its top to the paper's
right edge; there's no option for the other way), 1,024 rows long. **Tile**: Letterbox, with the
copies end to end along the receipt.

**Mix:** 0 to 1, default 1. Blends the whole output with the source. The paper is opaque and off
the paper is transparent, so the layer below shows round the receipt; Mix fades colour and alpha
together.

---

## Presets in Resolume's preset menu

From v0.1.1, Resolume's own preset menu, the dropdown at the top of the effect's panel, has six
presets for SW Receipt. Receipt has no Preset control of its own, so all six are Arena-only:

- **Fresh Till Roll**: a new printer on fresh white paper. Heat Carry 0.2 with History Control
  0.8, so lines stay thin and the tails are short; four strobe blocks, so dark areas print near
  black; no slips and no age.
- **Flat Battery**: a sagging supply. One strobe block, so the whole head sags and dark footage
  prints pale; a weak strobe (Density 0.3); heavy heat carry (0.7) with little History Control
  (0.1), so lines thicken and trail long tails; and the roller slipping (Slip 0.4).
- **Wallet Receipt**: an old receipt out of a wallet. Atkinson's dither, so pale greys go to
  white and dark ones to black, faded and browned at Age 0.85, on ivory.
- **Live Slit-Scan**: Mode Printing at Print Speed 0.6 (about 91 mm/s), tearing at Tear Length
  0.6 (about 235 mm), Floyd–Steinberg on fresh white paper. Anything that moves smears down the
  paper.
- **Slow Ticket**: Mode Printing at Print Speed 0.15 (about 7.6 mm/s), tearing at Tear Length 0.2
  (about 53 mm): short tickets out of a slow printer, Bayer dots on canary, with a warm head (Heat
  Carry 0.6, History Control 0.3), three strobe blocks and some slip.
- **Pink Ordered Dots**: Bayer at full History Control and eight strobe blocks, so nothing sags
  and lines don't thicken, with little heat carry, on pink.

Print Speed and Tear Length only act in Printing, so the four Static presets put them back to their
defaults. `presets/arena.json`, in the source, has the exact names and values; the Printer, Feed
and Paper sections above say what each value does.

There's nothing to install. The first time Arena or Avenue loads Receipt, it writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Receipt/` (Avenue's own folders in Avenue)
before Resolume reads that folder, so they're there on the first launch. Loaded anywhere but
Resolume, it writes nothing. They leave **Width** (the head, so the dot size and the framing),
**Fit**, **Mix** and Arena's own Opacity alone. That includes the two Printing presets, so in
Letterbox they print one copy of the frame on each receipt; set Fit to **Tile** for a slit-scan of
the whole frame. Receipt only replaces a preset it wrote and you haven't changed: edit one and
yours stays, delete one and it stays gone. Delete the whole `SW Receipt` folder to get them all
back, or set the environment variable `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

---

## How it works

1. **Sample** (GPU). The clip to the head's dots: each dot is the exact area average of the
   source pixels under it, as Rec. 601 luma over white paper, the clip read as premultiplied.
2. **Read-back.** The head's image, 576 × 324 values for a 16:9 clip on 80 mm, to the CPU.
3. **Print** (CPU, in double precision, one dot row at a time). Dither the row to fire bits;
   shorten each warm firing heater's strobe by the History Control; sag each strobe block over
   the budget; heat each heater (a one-pole: the heat left from the last row times Heat Carry,
   plus the strobe); the paper under each heater sees its own heat plus 0.22 of each neighbour's
   and develops by a smooth step from 0.35 to 1; the slips repeat or stall rows.
4. **Upload** the rows to a texture.
5. **Display** (GPU). Each dot is a whole number of output pixels, drawn as the paper colour
   darkened by the dye's density (optical density up to 1.3), with Age, the tint and the torn
   edge's sawtooth.

From v0.1.1, when Resolume draws the same moment again (for its preview, its output or a
thumbnail) and nothing that shapes the print has changed since the last draw, steps 1 to 4 are
skipped and only the display runs. Age, Paper Tint and Mix only touch the display, so a change to
them alone doesn't count. The plugin also sets its own drawing state for these passes and gives
Resolume's back as it found it.

The dither and the print are on the CPU because Floyd–Steinberg and Atkinson are serial in both
directions (a dot depends on the dot before it and on the row above), and GLSL 4.10, which FFGL
plugins are written in, can't write anywhere but its own pixel. A GPU version would be over a
thousand dependent draws a frame.

---

## Performance

Measured by the offline harness on an M4 Max, best of three runs of 60 frames, `glFinish` both
sides, on a machine shared with other work:

| | 1280 × 720 | 1920 × 1080 | 3840 × 2160 |
| --- | --- | --- | --- |
| Static, Floyd–Steinberg (default) | 1.7 ms | 1.9 ms | 2.6 ms |
| Static, Bayer | 0.9 ms | 1.1 ms | 1.4 ms |
| Printing | 0.4 ms | 0.4 ms | 1.1 ms |

That's one draw a frame. Resolume draws each moment two or three times, and from v0.1.1 the extra
draws only run the display. At three draws a moment (measured on a heavily loaded machine, so
take these as rough):

| | 1280 × 720 | 1920 × 1080 | 3840 × 2160 |
| --- | --- | --- | --- |
| Static, Floyd–Steinberg, v0.1.0 | 5.2 ms | 5.8 ms | 7.7 ms |
| Static, Floyd–Steinberg, v0.1.1 | 2.6 ms | 3.1 ms | 3.7 ms |
| Printing, v0.1.0 | 1.1 ms | 1.3 ms | 2.5 ms |
| Printing, v0.1.1 | 0.4 ms | 0.7 ms | 1.0 ms |

The print engine itself is about 1.2 ms a frame for error diffusion and 0.4 ms for Bayer whatever
the output's size, because it runs at the head's resolution; in Printing it only prints the new
rows. It runs **on the render thread**, after a read-back that waits for the GPU to finish
everything queued before it, the host's own layers included. From v0.1.1 that happens once a
moment, not once a draw. **That stall inside a real Resolume composition hasn't been measured**;
on a busy composition it may cost more than these figures. Nothing was timed on Windows.

---

## If it looks wrong

**Dark footage prints pale grey with bands.** That's the supply sagging at two strobe blocks.
Raise Strobe Blocks to 4 or 8 for black, or lighten the clip with a brightness effect ahead of this
one.

**Dark footage prints almost white.** Strobe Blocks is 1. Raise it.

**Everything is a black slab.** Heat Carry is high and History Control low, or Strobe Blocks is high
on a dark clip. Lower Heat Carry or raise History Control.

**Every mark has a smear below it.** That's the heat left in the heaters. Lower Heat Carry; History
Control doesn't remove it.

**Printing shows mostly blank paper.** Fit is Letterbox, which puts one copy of the frame at the top
of each receipt. Use Tile.

**Printing shows black, or the picture isn't moving.** The receipt has just torn and a new one is
coming up from the slot, or Mode is Static.

**The picture is stretched in places, or has dark bands.** That's Slip. Lower it to 0.

**The receipt is narrower than the frame, with black either side.** An 80 mm head is 576 dots at a
whole number of pixels per dot; at 1920 px that's 1,728 px. 58 mm fills 1,920.

**A keyed clip has a grey fringe round it.** From v0.1.1 it shouldn't: soft and half-transparent
edges fade into the paper. If you still see one, it's a bug worth reporting, with the host and
version.

**In Printing the receipt jumps a few frames after the effect starts.** From v0.1.1 it shouldn't
(see *Printing and Resolume's clock*). If you still see it, it's a bug worth reporting.

**The preview and the output show different receipts.** From v0.1.1 they shouldn't. Resolume draws
the same moment again for the preview, the output and a thumbnail, and in the first frames each of
those used to feed paper of its own. If you still see it, it's a bug worth reporting, with the host
and version.

**Resolume stalls for a moment when you add the effect.** From v0.1.1 it shouldn't: creating the
effect used to start a shell command, about 4 ms of work, and now takes microseconds. Inside
Resolume the first one still writes the presets, once.

**SW Receipt isn't in the effects browser.** Check the folder under Installing, and that Resolume
was restarted.

**The effect does nothing at all.** A shader that won't compile looks just like that, and the
actual message is in the log:

```
macOS    ~/Library/Logs/receipt/receipt.YYYY-MM-DD.log
Windows  %LOCALAPPDATA%\receipt\logs\receipt.YYYY-MM-DD.log
```

From v0.1.1 the folder and the file are made when the plugin first sets up its graphics, not when
Resolume creates it, and on macOS an apostrophe in your home folder's name no longer stops the log
being written.

Before v0.1.1, a host that left a pixel-upload buffer bound would have stopped the effect drawing
at all, the host's blend or scissor settings changed its picture, and it handed some of Resolume's
drawing state back changed. From v0.1.1 it sets its own state for its passes and gives Resolume's
back as it found it.

---

## Known limits

- **In Resolume, only driven through Arena's REST API.** On macOS, v0.1.1 loads in Arena 7.29 and
  its six presets are listed, recalled exactly and drawn as stills on a test picture; nobody has
  watched it moving in Arena's window. The harness now clocks it the way Resolume does
  (milliseconds, the unit worked out by the plugin, every moment drawn three times) and leaves a
  pixel buffer bound as a host might, so the v0.1.1 fixes are proven by the harness, not in
  Resolume. What the read-back costs inside a busy composition is untested.
  v0.1.1 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- **The printer's constants are chosen, not measured**: the paper's threshold 0.35 and saturation
  1, the heat's lateral spread 0.22, the budget of 96 dots a block, the optical density 1.3, and the
  paper and dye colours.
- **Feed jitter isn't modelled**: slips are whole rows, repeats and stalls.
- **A dense row sags; it's never re-strobed.** Real firmware can split a dense row into more
  strobes (full density, slower); this doesn't.
- **Heat Carry is per row, not per second.** A real head cools in time, so a slow print carries
  less heat than a fast one; here Static and every Print Speed heat alike.
- **The heat reaches one heater each side**, enough to thicken a line by a dot a side; a wider bleed
  isn't modelled.
- **Static starts every frame with a cold head** at the window's top: rows above the window aren't
  printed, so their heat and error aren't carried in.
- **Rotate turns the clip one way only.**
- **On a Mac I've only run it on Apple silicon** (an M4 Max, and CI's macOS runner), although
  the macOS build contains an Intel slice.
- **No Preset control**: the six presets are only in Resolume's own menu. **No OpenFX version.**
- **There's a browser demo** at [receipt-demo.stoatworks-labs.com](https://receipt-demo.stoatworks-labs.com).
  It's a port to a web page, not the plugin: the shaders run in WebGL2, and the print engine is
  rewritten in JavaScript. The page lists what it doesn't reproduce.

---

## About

The last group, **About**, has the plugin's name, version, licence and maker, and buttons that
open this user guide ([stoatworks-labs.com/software/receipt/guide/](https://stoatworks-labs.com/software/receipt/guide/)),
the project page, the source on GitHub and the support page in your browser.

## Reporting something

[github.com/stoatworks-labs/receipt/issues](https://github.com/stoatworks-labs/receipt/issues). A
screenshot, the Printer and Feed settings, and the composition's resolution and frame rate are
usually enough. If the effect did nothing, attach the log.
