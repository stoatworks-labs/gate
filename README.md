# gate

> **AI-assisted project.** This codebase was created with [Claude](https://claude.com/claude-code)
> (Anthropic), directed and reviewed by a human author. In Resolume on macOS it's only been
> driven through Arena's REST API: v0.2.2 loads in Arena 7.29, and its six presets are listed,
> recalled exactly and drawn there as stills on a test picture, never watched moving. It's also
> loaded by [oxbow](https://github.com/stoatworks-labs/oxbow), which is a real FFGL host but
> isn't Resolume. On Windows v0.1.0 passed the fleet's Arena gate in Resolume Arena 7.27.1 on
> software rendering; v0.2.2 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none. The OpenFX build renders in DaVinci Resolve
> Studio 21.1 on macOS as a Fusion tool, within one level in 255 of the test host (its first
> build failed there; this one's fixed), and I haven't tried it in Vegas, Nuke or Natron.
> Everything else is measured by an offline harness that drives the real plugin class in a
> headless GL context on a synthetic clock and reads every property back out of the picture it
> renders, with eight negative controls to show each check can fail. The full rundown is under
> [Status](#status).

A film projector's gate, shutter and print, as an FFGL effect for
[Resolume](https://resolume.com) Arena and Avenue, and as an
[OpenFX](#openfx--resolve-vegas-nuke-natron) effect for DaVinci Resolve, Vegas, Nuke and
Natron. The flicker, the judder, the weave and the scratches all come from a model of the
machine and the strip of film running through it.

![Resolume's demo clip Beat 001 through the projector: a grey machine landscape gone faintly pink, a green gate scratch down the left, the corners falling off, a hair caught at the top right of the gate](docs/hero.png)

<sub>One frame, rendered by `gatest --pipe`, the offline harness, rather than captured from
Resolume. Resolume's bundled demo clip Beat 001 at the defaults, with Hair up.</sub>

<!-- downloads:start -->

## Download

**[v0.2.2](https://github.com/stoatworks-labs/gate/releases/tag/v0.2.2)** — prebuilt for macOS, Windows and Linux. Pick your platform:

<details>
<summary><b>macOS</b> — Universal (Apple Silicon + Intel)</summary>

| Build | Download | Size |
| --- | --- | --- |
| Universal (Apple Silicon + Intel) · .dmg disk image | [`gate-0.2.2-macos-universal.dmg`](https://github.com/stoatworks-labs/gate/releases/download/v0.2.2/gate-0.2.2-macos-universal.dmg) | 280 KB |
| Universal (Apple Silicon + Intel) · .zip archive | [`gate-macos-universal.zip`](https://github.com/stoatworks-labs/gate/releases/latest/download/gate-macos-universal.zip) | 229 KB |
| Universal (Apple Silicon + Intel) · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`gate-ofx-macos-universal.zip`](https://github.com/stoatworks-labs/gate/releases/latest/download/gate-ofx-macos-universal.zip) | 254 KB |

</details>

<details>
<summary><b>Windows</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .exe installer | [`gate-0.2.2-windows-x86_64-setup.exe`](https://github.com/stoatworks-labs/gate/releases/download/v0.2.2/gate-0.2.2-windows-x86_64-setup.exe) | 275 KB |
| x64 · .zip archive | [`gate-windows-x86_64.zip`](https://github.com/stoatworks-labs/gate/releases/latest/download/gate-windows-x86_64.zip) | 146 KB |
| x64 · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`gate-ofx-windows-x86_64.zip`](https://github.com/stoatworks-labs/gate/releases/latest/download/gate-ofx-windows-x86_64.zip) | 79 KB |

</details>

<details>
<summary><b>Linux</b> — x64</summary>

| Build | Download | Size |
| --- | --- | --- |
| x64 · .zip archive (OpenFX — Resolve, Vegas, Nuke) | [`gate-ofx-linux-x86_64.zip`](https://github.com/stoatworks-labs/gate/releases/latest/download/gate-ofx-linux-x86_64.zip) | 719 KB |

</details>

All builds, checksums and release notes: [github.com/stoatworks-labs/gate/releases](https://github.com/stoatworks-labs/gate/releases).

macOS builds are signed and notarised and open normally. The Windows builds are unsigned, so SmartScreen warns once.

<!-- downloads:end -->

## Video

[![Gate: a film projector's gate, shutter and print, for Resolume](docs/video-thumb.png)](https://www.youtube.com/watch?v=y9B5l5ynnUY)

60 fps, because the hold and the flicker are beats against the display rate. It never shows the classic 2-blade, 180° shutter (see the photosensitivity note below).

## The one idea

Gate models the machine and lets the look take care of itself. A projector pulls the film
down a frame at a time with a claw, holds it in the gate against the claw's clearance, and
only lets the lamp through while a shutter blade is out of the way, two or three times a
frame, so the flicker is above what the eye can see. The print going through it is a physical strip with grit,
dust and splices on it, and dyes that fade.

So the clip is held at the projector's rate, the light the blades pass is integrated over
each frame your display shows, each frame lands in the gate with its own offset, and every
mark on the picture belongs to the print or the gate.

## What falls out

None of this is drawn on as an effect. It's all the machine doing what it does:

- **Flicker at the beat.** A two-blade shutter at 24 fps interrupts the light 48 times a
  second. A 60 Hz display integrating that sees it beat at 12 Hz; three blades (72 Hz) beat
  at 12 Hz too, but softer; 25 fps with two blades at 10 Hz. How deep it goes is set by the
  shutter's opening and nothing else.
- **The hold.** The picture changes only when the claw pulls down, which it does in the
  dark. A 30 fps clip at 24 fps judders the way film on television does, and a display
  frame that spans a pull-down shows both frames, in proportion to the light each got.
- **Weave.** Each frame lands a little off, and a frame is like the last one because the
  same perforator punched them. A shrunk print, whose perforations no longer sit on the
  teeth, weaves more and less smoothly.
- **Scratches stay put.** Grit in the gate cuts the strip as it runs, so a scratch is a
  straight line at a fixed place on screen while the picture weaves and moves under it.
  On the base side it scatters light away and prints dark; on the emulsion side it takes
  dye off, the magenta layer first, so it prints green, then yellow, then clear.
- **Dust, a hair, a splice, the cue dots.** Specks ride the print for a frame or a few; a
  hair caught at the aperture's edge trembles at every pull-down until it shakes loose; a
  splice jumps and flashes; the reel-change marks appear top right when you fire them.
- **The frame line.** Mis-frame by more than the aperture's margin and the black line
  between frames comes into view, with the next picture beyond it.
- **An old print goes magenta.** The cyan dye fades first and the magenta last, so a grey
  goes pink and the blacks and the frame line go red.

### The honest limit

The machine's geometry is published (the 35 mm frame pitch, the apertures, the cue
timing), but its behaviour is my choice: the weave's size and correlation and how shrinkage
changes them, the scratch and dust rates, the hair, and the three dyes' fading rates are
numbers picked to show the right thing, not measured from a projector or a print. The
lamps are black bodies, which a carbon arc and a xenon lamp aren't. A display frame that
spans a pull-down really does show two frames, and on fast motion that reads as a double
image every few frames. And a transparent clip prints as black film.

## Controls

| Group | |
| --- | --- |
| **Projector** | FPS (16, 18, 24, 25), Blades (1, 2, 3), Shutter Angle (each blade's opening, 45–315°), Lamp (Carbon Arc, Xenon, Tungsten), Framing (±half a frame). |
| **Gate** | Weave, Shrinkage (0–2%), Hair. |
| **Print** | Scratches, Dust, Splices (0–60 a minute), Cue Dots (press to mark the reel), Age. |
| **Output** | Vignette (the lens's cos⁴ falloff to the corners), Mix. |

The defaults are a three-blade projector at 24 fps with a 270° opening and a xenon lamp,
running a lightly worn print: some weave, a few scratches and specks, a hair now and then,
three splices a minute, and dyes just starting to go. I picked them on Resolume's demo clips.

> **Photosensitivity.** The flicker is a whole-frame pulse at the beat of the projector
> against your output: 12 Hz at 60 Hz, inside the 3–30 Hz band broadcast flash guidelines
> restrict. The default shutter keeps it to about ±7–9% of the light; the classic 35 mm
> shutter, 2 blades at 180°, beats by about ±25–29%, which is why it isn't the default. The
> [user guide](https://stoatworks-labs.com/software/gate/guide/) has the table.

The output is opaque at Mix 1: the projection paints the whole frame, whatever the clip's
alpha.

## Presets in Resolume's preset menu

From v0.2.2, Resolume's own preset menu (the dropdown at the top of the effect's panel) has
six presets for SW Gate. Gate has no Preset control, so all six are Arena-only. Each sets FPS,
Blades, Shutter Angle, Lamp and the eight wear controls (Weave, Shrinkage, Hair, Scratches,
Dust, Splices, Age and Vignette):

- **Fresh Print**: a new print. 24 fps, Xenon, a touch of weave, the odd scratch and speck, no
  hair, no splices, no fading.
- **Rep-House Print**: a well-run repertory print. 24 fps, Xenon, a print shrunk 1% and weaving
  more, plenty of scratches and dust, a hair, nine splices a minute, the dyes going (Age 0.35).
- **Faded Seventies Print**: a faded 1970s print. 24 fps, Xenon, moderate wear and Age 0.85: the
  greys go pink and the blacks red.
- **Carbon-Arc Picture Palace**: a carbon-arc house. 24 fps with the shutter open to 300°, the
  Carbon Arc lamp, middling wear all round, Age 0.5, darker corners.
- **Silent Era 18 fps**: an 18 fps silent print, heavily worn. Carbon Arc at 300°, the weave
  near full on a print shrunk 2%, heavy scratches and dust, 24 splices a minute.
- **Tungsten Home Projector**: a 16 fps tungsten home projector. The shutter open to 315°, the
  orange lamp, lots of weave and dust, 18 splices a minute, the darkest corners.

All six use 3 blades at 270° or wider, so at a 60 Hz output their flicker is about ±8% of the
light or less, like the defaults' (24 fps at 270°: about ±8% at 12 Hz; 18 fps at 300°: about
±4% at 6 Hz). `presets/arena.json` has the exact names and values; the
[user guide](docs/USER-GUIDE.md) says what each control does.

There's nothing to install: the first time Arena or Avenue loads Gate, it writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Gate/` (Avenue's own folders in Avenue)
before Resolume reads that folder. Loaded anywhere but Resolume, it writes nothing. No preset
touches Framing (where the frame line sits belongs to the clip, not the look), Mix or Arena's
Opacity, and none can store Cue Dots, which is a button. Gate only replaces a preset it wrote
and you haven't changed: edit one and yours stays, delete one and it stays gone. Delete the
`SW Gate` folder to get them all back, or set `STOATWORKS_ARENA_PRESETS=off` to stop it writing
anything.

## OpenFX — Resolve, Vegas, Nuke, Natron

The same projector also builds as an OpenFX plugin, so it runs in DaVinci Resolve (Edit and
Color pages, and Fusion), Vegas Pro, Nuke and Natron. It shows up as **Gate** under
**Stoatworks**. It's shipped since v0.2.0, as its own zip beside the Resolume downloads:
`gate-ofx-macos-universal.zip`, `gate-ofx-windows-x86_64.zip` or `gate-ofx-linux-x86_64.zip`.
Copy `Gate.ofx.bundle` from the one for your platform into the standard OpenFX folder, then
restart the host:

```
macOS    /Library/OFX/Plugins/
Windows  C:\Program Files\Common Files\OFX\Plugins\
Linux    /usr/OFX/Plugins/
```

**What's the same.** The projector and the print aren't ported, they're linked: the
shutter's light, the weave, the scratches, dust, hair, splices and cue timing, the dyes, the
lamps and every control's law are the FFGL build's own C++ (`Model.cpp`, `Controls.cpp`,
`Exposure.cpp`), with the same seed, so it's the same strip. The output pass is mirrored on
the CPU (`Projection.cpp`, line for line against the GLSL, each copy marked
`//= mirrored`). Same controls, same ranges, same defaults, same groups.

**What differs, and why:**

- **The projector runs on the timeline, not a clock.** OpenFX renders frames in any order,
  alone and in parallel, so nothing accumulates: the film position is FPS × time and each
  output frame's exposure is one frame of the timeline. Any frame renders the same alone or
  in sequence. On the FFGL side this is the film position a host has when it renders every
  frame in order from the start.
- **The flicker and the hold beat against the timeline's rate**, not a display's. On a
  24 fps timeline at FPS 24 every output frame shows exactly one projector frame: no beat, no
  double images and no judder, though the weave, the print and the marks stay. A 25, 30, 50 or 60 fps
  timeline, or FPS 16 or 18, brings the machine's beat back.
- **FPS doesn't animate.** The film position is FPS × time; a keyframed FPS would jump the
  strip rather than slow it.
- **Fusion gives no frame rate on the clips.** Resolve's Fusion page reports none on any
  clip, so the projector takes the effect's own rate instead (the timeline's rate, checked at
  24 and 25 fps) and assumes a 24 fps timeline only if a host reports no rate at all. The
  Edit page reports the rate on the clips as well.
- **The held pictures are fetched, not remembered.** The FFGL build keeps the two pictures it
  captured at the last two pull-downs; this build fetches the same two frames of the clip
  through temporal clip access: never more than 2 / FPS seconds back (one output frame more
  when FPS is faster than the timeline), which is at most 7 frames of a 60 fps timeline at FPS
  16, and 2 of a 24 fps one. Before the clip's first frame there's nothing to fetch, and the older
  picture is the newer one, as on the FFGL build's first frame. They are held in float, where
  the GPU holds half floats.
- **Cue Dots is a keyframed toggle, not a button.** A press has no meaning on a timeline.
  Keyframe it from off to on: the marks start on the projector frame in the gate at that frame,
  for four frames, and come back 168 projector frames later, exactly where an FFGL press on
  that frame puts them. The latest switch on wins; switching off does nothing. With no
  keyframes it never fires.
- **Colour is taken as display-referred**, as Resolume's is: the clip is decoded as sRGB into
  linear light for the print and encoded back. In a scene-linear host (Nuke, Natron, a Resolve
  node graph in linear) put it between colour-space conversions to an sRGB-like encoding.
- There's no audio in either build, so nothing is dropped. The About group is a folded group
  of link buttons, as in every Stoatworks OpenFX plugin.

## Status

**v0.2.2, and still early days.** v0.2.1 came out on 6 October 2026 (v0.2.0 added the OpenFX
build; v0.2.1 corrected what its description says about Resolve's Fusion page). v0.2.2 adds the
presets above, and:

- **A clip no longer stutters or jumps a few frames after you apply Gate.** Resolume doesn't say
  whether its clock counts seconds or milliseconds, so for its first few frames Gate runs on its
  own clock while it measures which, then switches to Resolume's. The frame it switched on leapt
  about 250 ms, six projector frames at 24 fps crammed into one display frame. That frame now
  takes Resolume's own step.
- **The preview, the output and the thumbnails no longer disagree or flash** in the first
  frames or after a stall. Resolume draws each instant two or three times, and each extra draw
  used to move the film on. A draw less than half a millisecond after the last is now that
  instant again and moves nothing (up to 8 in a row; more than that is a stopped clock). After a
  long step Gate also used to guess which frame its older held picture was, and could guess
  wrong, so repeats of that instant differed; it now records the frame it actually holds.
- **Scratches and dust no longer go missing, and the effect no longer draws nothing**, when
  Resolume leaves blending, a scissor or a pixel buffer switched on. Gate sets its own drawing
  state for its passes and gives Resolume's back exactly as it found it.
- **Loading is faster.** Creating the effect ran a shell command (3–4.5 ms); it now takes about
  10 µs. The log works with an apostrophe in your home folder's path, and its folder override is
  now `GATE_LOG_DIR` (it was wrongly `FILAMENT_LOG_DIR`, copied from a sibling plugin). Inside
  Resolume the first instance still writes the presets above to disk.
- **The picture is otherwise unchanged.** Opaque output on a moving clip is byte-identical to
  v0.2.1's, and the render cost is the same.

**macOS, v0.2.2 in Resolume Arena 7.29**: Resolume has only driven it through its REST API. It
loads, and every one of the six presets is listed under SW Gate and recalls exactly the values
`presets/arena.json` asks for, read back through the API. Each was drawn there as a still on a
test picture; none was watched moving, so the fixes above are proven by the harness, not in
Resolume.

There is a [user guide](https://stoatworks-labs.com/software/gate/guide/)
([PDF](docs/USER-GUIDE.pdf)) and a [project page](https://stoatworks-labs.com/software/gate/).

### Measured offline, on macOS

`tools/verify.sh` passes on this Mac (M4 Max, macOS 26.4) against a fresh universal
Release build, running every physics check at 320×180 and 1280×720 and again on Apple's
software renderer, which is what a GPU-less CI runner has; from v0.2.2 it also runs them with
every frame drawn three times, and the host-clock, GL-state and constructor checks on the GPU.
What it establishes:

- **Flicker.** Two blades at 24 fps: the strongest line at 12.00 Hz, amplitude 0.29271,
  against 0.29271 from the Fourier series; three blades 0.19514 at 12 Hz; 25 fps 0.23094
  at 10 Hz; 18 fps × 3 blades at 240° 0.08953 at 6 Hz. Every DFT bin within 2.3e-8.
- **Hold.** Every display frame inside one projector frame shows the input captured at
  its pull-down; every one spanning a pull-down blends the two frames in the shutter's
  proportions; 24 (and 25) pictures captured each second. At 1800 Hz every exposure that
  contains a pull-down is exactly black.
- **Scratch.** A scratch on whole pixels takes exactly its columns, on every frame of a
  moving, weaving picture; one at a fractional x reads back to 1.8e-5 px and doesn't
  move; the print's own keep their profiles; base dark, emulsion light, every time.
- **Weave.** A thousand frames: standard deviation 1.906 px against 1.884 stated, lag-1
  correlation 0.742 against 0.750; at 2% shrinkage 5.779 against 5.651 and 0.372 against
  0.375 (at 1280×720).
- **Fade.** Each dye keeps the density its law says to 1e-7 at three ages; red and blue
  rise past green.
- **Resize.** A resize to 1.5× and back leaves the print exactly as it would have been, and
  the frame held before it still lit.
- **Negative controls.** A shutter sampled at one instant fails the flicker; no hold fails
  the hold; scratches riding the picture fail the scratch; uncorrelated weave and weave
  that ignores shrinkage fail the weave; dyes fading alike fail the fade; a resize that
  makes a new print, or clears the held pictures, fails the resize.
- **No dead controls**: all 15 change the picture.
- **Repeats** (from v0.2.2). 40 frames of a moving clip with every mark up, drawn once and
  drawn three times an instant, are byte for byte the same, and every physics check passes with
  every frame drawn three times.
- **Resolume's clock** (from v0.2.2, `gatest --hostclock`). Milliseconds from 1e8 and seconds
  from 100, the unit left for the plugin to measure, three draws an instant, paced in real
  time: no repeat moves the film or changes a byte (v0.2.1: 8 of 36 moved it), no step is
  longer than 0.1 s (the longest about 20 ms; v0.2.1: 250.9 ms at the switch), and from frame
  8 every step is the host's 1/60 s within 1e-11 s. With a declared clock and a 0.1 s stall,
  every repeat of the stalled frame matches its first draw (v0.2.1: 2 differed).
- **The host's GL state** (from v0.2.2, `gatest --glstate`, at both rasters). With a host's
  blend, depth test, scissor, culling, textures, program, buffers and pixel-store settings left
  dirty, InitGL, every draw and DeInitGL give all of it back unchanged, and the picture is a
  clean context's to the byte. v0.2.1 failed 8 of the 11 checks: nine items changed after every
  draw, a host's blend changed every byte, and a bound unpack buffer failed every frame.
- **The constructor** (from v0.2.2, `gatest --construct`). The first takes 9–11 µs and makes no
  folder (v0.2.1: 3,015–4,460 µs, a shell's `mkdir`); the log folder is made at InitGL, through a
  path with an apostrophe in it.
- **Arena presets** (from v0.2.2). The preset XML compiled in is what `presets/arena.json` says
  (the preset kit's `build . --check`).
- **The bundle** is universal, and oxbow sees `SW Gate`, `GA01`, an effect, and renders 120
  frames through it.

Render cost, `gatest --bench` (the defaults, best of three, `glFinish` both sides, a
shared GPU), measured for v0.2.1; v0.2.2 measures the same within a shared GPU's noise
(0.077–0.093, 0.093–0.094 and 0.265–0.274 ms over two runs):

| | ms/frame | % of a 60 fps frame | state held |
| --- | --- | --- | --- |
| 1280×720 | 0.085 | 0.5% | 14 MB |
| 1920×1080 | 0.094 | 0.6% | 32 MB |
| 3840×2160 | 0.265 | 1.6% | 127 MB |

The state is the two held pictures, RGBA16F at the input's raster (plus a third for the
one frame of a resize); the print is on the CPU and costs a 4 KB texture row.

### In Resolume Arena, on Windows

On Windows, a build of v0.1.0 loads, registers and renders in Resolume Arena 7.27.1 on software rendering (win-lab, Mesa llvmpipe, no GPU), with all 21 host controls matching what the plugin declares, in the fleet's Arena gate (9 of 9 checks). The gate's picture is a still, but the projection never stands still (the weave, the dust and the flicker change every frame, a noise floor of 7.3 levels), so 9 of the 15 valued controls read as moving the picture and six read inconclusive (FPS, Shutter Angle, Scratches, Dust, Hair, Splices); none read dead. Software rendering says nothing about a GPU or about speed. v0.2.2 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.

### What filming the release video found

The video is rendered through `gatest --pipe` at 60 Hz over Resolume's demo clips and a
panorama panned at exactly 8 px a display frame, and cut at 60 fps (the hold and the flicker
are beats against the display rate). It confirmed the hold on screen (at 24 fps a picture is
held for two or three display frames, and the frame spanning a pull-down shows both pictures;
at 16 fps the steps are larger) and found no defect. It never shows the classic shutter (see
the default below); the deepest flicker filmed is 2 blades at 270°, for three seconds. The
print's marks only read on bright clips: on the thin-lines-on-black loops there's not much
light for a scratch or a speck to take away.

### The OpenFX build, offline (3 October 2026)

Measured against the FFGL build on this Mac, in test hosts rather than an OpenFX application
(for DaVinci Resolve, see the next section):

- **Frame 0**, in `tools/verify.sh` (`tools/ofx_agree.py`: the stock `ofxprobe`, against
  `gatest --pipe` on the same input): within one level in 255 at the defaults and three
  other settings, 1.3–4.9% of pixels a level apart; Weave 0.25 against 0.26 is told apart
  (4/255), so the comparison can fail.
- **Over time** (`tools/ofx_sequence.py`, a test host with image sequences and keyframes, 60
  fps): 120 frames at FPS 16 and at 18, at the defaults and with the marks turned up, and 700
  frames of Cue Dots switched on against FFGL presses: one level in 255, on every frame where
  the two clocks agree. At FPS 24 and 25 gatest's accumulated clock lands a few ulps past a
  pull-down from frame 14 (11) and captures the next picture one display frame early; those
  frames are reported apart (AGENTS.md has the trap).
- **The one-level differences are the GPU's**: its half-float held pictures round toward
  zero. With that emulated in the CPU copy the two builds agree on all but 0–2 pixels of
  57 600.
- **Deterministic in time**: any frame rendered alone is byte-identical to the same frame
  rendered after all the ones before it, or in reverse order; with every fetch outside what it
  declares refused, nothing changes.
- **1920×1080 costs about 19 ms a frame** on the test host's 8 threads (M4 Max, arm64).
- **Fusion** (4 October): under the test host's Fusion mode (stricter than Fusion itself:
  no frame rate anywhere, clip frame range [0, 0]) the previous build fails exactly as it did
  in Resolve, and this one renders, frame for frame what a 24 fps host gets, at every FPS.
- The Linux build loads on Rocky 8 in CI (`dlopen` and the two OFX entry points); the
  Windows build is only known to compile.

### The OpenFX build in DaVinci Resolve, on macOS (4 October 2026)

In DaVinci Resolve Studio 21.1 the fixed build renders as a Fusion tool (MediaIn → Gate →
MediaOut, a render job to PNG): six frames of a moving 1920×1080 colour-bar sequence with
Weave, Scratches and Dust at 0.8 are within one level in 255 of the test host rendering the
same frames at 24 fps (Fusion's fallback rate), on 2 to 7 pixels a frame. I only tried the
Fusion page.

### Not done

- **In Resolume on macOS, only driven through Arena's REST API** (above): it loads, and its
  presets list, recall and draw as stills. Nobody has watched it moving in Arena's own window,
  so the hold, the flicker and the v0.2.2 fixes are proven by the harness, not in Resolume.
- Seen only on Resolume's bundled demo clips, never on camera footage or film scans.
- **No Stock control** (the spec imagined one; this release only has Age), no seed, no
  display-shutter control for the double images, and no Preset control: the six presets are
  only in Resolume's own menu.
- **The OpenFX build has met one real host: DaVinci Resolve Studio 21.1 on macOS, as a
  Fusion tool.** There the first build stopped the render, because Fusion reports no frame
  rate on the clips; the fix (guarded reads that fall back to the effect's rate, then 24 fps)
  renders there and matches the test host (above). It's never been tried on Resolve's Edit or Color page, in Vegas, Nuke or
  Natron. On Linux only a `dlopen` on Rocky 8 in CI, and on Windows only the compiler: neither
  has rendered in a host.

## Browser demo

[gate-demo.stoatworks-labs.com](https://gate-demo.stoatworks-labs.com/) runs the
plugin's own capture, resample and output shaders in WebGL2, spliced in from
`source/Shaders.cpp` by `demo/tools/sync_shaders.py` and checked character for
character, with Model.h's constants, by `demo/tools/check_shaders.py` from
`tools/verify.sh`. So the hold, the gate, the print and the shutter's sum run on the GPU
over the same two RGBA16F held pictures. Its CPU half (the shutter's light per
projector frame, the weave, every scratch, speck, hair, splice and cue dot, the dyes and
the lamps, and every control's law) is a hand port to JavaScript that nothing checks
except somebody reading it, and the page says so. Driven frame by frame against `gatest --pipe --fps 60` on
the same input it agrees to 1/255 on every pixel. The flicker beats against the
browser's own frame rate, so what it shows depends on your display; the page has a
photosensitivity note. Generated clips only, or your own image or video, which never
leaves the page.

## Build

You'll need CMake 3.15+, a C++17 compiler and the FFGL SDK submodule.

```sh
git clone --recurse-submodules https://github.com/stoatworks-labs/gate
cd gate
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

The macOS bundle is universal (Apple Silicon and Intel). `cmake --install build` copies
it into `~/Documents/Resolume Arena/Extra Effects`; for Avenue, pass
`--prefix "$HOME/Documents/Resolume Avenue/Extra Effects"`.

The same build makes `build/Gate.ofx.bundle`, the OpenFX plugin (`-DBUILD_OFX=OFF` to skip
it). `-DGATE_BUILD_FFGL=OFF` builds the OpenFX plugin alone, with nothing but a compiler
(no FFGL SDK, no GL, no GLEW), which is how the Linux build is made.

## Building and testing

```sh
tools/verify.sh                                   # everything, ~6 minutes
./build/gatest --list                             # the parameters
./build/gatest --flicker --size 320x180           # one check
./build/gatest --negative                         # every check can fail
./build/gatest --hostclock --glstate              # Resolume's clock and repeats; the host's GL state
./build/gatest --hold --repeat 3                  # any check, every frame drawn three times
./build/gatest --construct                        # the constructor takes microseconds
python3 tools/sweep.py                            # no dead controls
python3 tools/ofx_agree.py --ofxprobe ../resolume-ofx-bridge/build/ofxprobe \
    --dir build --gatest build/gatest             # the OpenFX build against the FFGL build
ffmpeg -i clip.mov -vf fps=60 -f rawvideo -pix_fmt rgba - | ./build/gatest --pipe --size 1280x720 | ffplay -f rawvideo -pixel_format rgba -video_size 1280x720 -framerate 60 -
```

The presets in Resolume's menu are written by hand in `presets/arena.json`.
`arena_presets.py build .`, from the fleet's preset kit
(stoatworks-backend/resolume-presets), turns that into the XML under `presets/arena/`, which
is committed and compiled into the plugin, and `tools/verify.sh` checks it is current.

`CLAUDE.md` is the command reference and `AGENTS.md` the reasoning: the machine, the
traps, and where every tolerance comes from.

## License

MIT — see [LICENSE](LICENSE). What it builds on is in [ATTRIBUTIONS.md](ATTRIBUTIONS.md).

<!-- attributions:start -->
This project is built on other people's work — see [ATTRIBUTIONS.md](ATTRIBUTIONS.md).
<!-- attributions:end -->
