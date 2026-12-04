# Gate user guide

Gate is an FFGL effect for [Resolume](https://resolume.com) Arena and Avenue, and an OpenFX
effect for DaVinci Resolve, Vegas, Nuke and Natron (see [OpenFX](#openfx-resolve-vegas-nuke-natron)),
that runs your clip through a model of a film projector's gate, shutter and print.

Nothing is painted on. It models the machine: a claw that pulls the film down one frame at a time,
a shutter whose blades only let the lamp through while the film is still, a gate that holds each
frame a little off true, and a print with grit, dust, splices and dyes that fade. The judder, the
flicker, the weave, the scratches that stay put and the magenta of an old print are all what that
machine does.

![Resolume's demo clip Beat 001 through the projector: a grey machine landscape gone faintly pink, a green gate scratch down the left, the corners falling off, a hair caught at the top right of the gate](hero.png)

*Resolume's bundled demo clip Beat 001 through the plugin, rendered by the offline harness rather
than captured from Resolume, with Hair up: a 24 fps xenon projector, a lightly worn print whose
dyes have just started to go.*

> **Before you rely on this:** this is **v0.2.2** (v0.2.0 added the OpenFX build), and still early days. The projector is
> measured rather than asserted, by a harness that drives the real plugin class and reads every
> property back out of the picture, at two rasters and on a software renderer: a flat grey's
> brightness at 60 Hz has, bin for bin to 2e-8, the spectrum the shutter's own Fourier series
> predicts; the picture changes only at pull-downs, 24 times a second at 24 fps, and every
> pull-down happens in exactly the dark; a scratch holds its position to 2e-5 of a pixel while
> the picture weaves under it; a thousand frames' weave has the stated deviation and frame-to-frame
> correlation; each dye keeps its stated density to 1e-7 and a grey goes magenta; and a resize
> leaves the print and the previous frame untouched. Eight models, broken on purpose, are each
> shown to fail their check, and all 15 controls are shown to change the picture. **The checks
> verify the stated model, not a projector**: the weave, the dirt rates and the fading rates are
> chosen numbers (see Known limits). On macOS, Resolume has only driven v0.2.2 through Arena's
> REST API: it loads in Arena 7.29, and its six presets are listed, each recalls exactly, and
> each was drawn there as a still on a test picture, never watched moving. The fleet's own test
> host, `oxbow`, has run it for 120 frames.
> On Windows, a build of v0.1.0 loads, registers and renders in Resolume Arena 7.27.1 on software rendering (win-lab, Mesa llvmpipe, no GPU), with all 21 host controls matching what the plugin declares, in the fleet's Arena gate (9 of 9 checks). The gate's picture is a still, but the projection never stands still (the weave, the dust and the flicker change every frame, a noise floor of 7.3 levels), so 9 of the 15 valued controls read as moving the picture and six read inconclusive (FPS, Shutter Angle, Scratches, Dust, Hair, Splices); none read dead. Software rendering says nothing about a GPU or about speed. v0.2.2 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
> The OpenFX build renders in DaVinci Resolve Studio 21.1 on macOS as a Fusion tool, within
> one level in 255 of the fleet's test host (its first build failed there; this one's
> fixed). It hasn't been tried on Resolve's Edit or Color page, in Vegas, Nuke or Natron, and
> the Windows and Linux builds have never rendered in a host. In the fleet's test hosts it
> matches the FFGL build to one level in 255.
> Try it on a spare layer before you put it in a show.
>
> This codebase was created with AI assistance, directed and reviewed by a human author.

> **Photosensitivity.** The shutter flickers the whole frame at the beat of the projector's
> rate against your display's, and at a 60 Hz output that beat is 12 Hz (10 Hz at 25 fps),
> inside the 3 to 30 Hz band that broadcast flash guidelines restrict. The default shutter
> (3 blades at 270°) keeps it to about ±7–9% of the picture's light. The classic 35 mm shutter,
> **2 blades at 180°, beats by about ±25–29%**, and 1 blade far more. On a bright LED wall in
> front of an audience, keep the default or a wider Shutter Angle, and see Flicker below.

---

## Installing

Each download has one effect in it, **SW Gate**. Drop it into Resolume's effects folder and
restart Resolume:

```
macOS    ~/Documents/Resolume Arena/Extra Effects/
Windows  %USERPROFILE%\Documents\Resolume Arena\Extra Effects\
```

Avenue uses the same layout under its own folder name. The effect then shows up in the effects
browser as **SW Gate**.

The OpenFX build has been a separate download since v0.2.0: `gate-ofx-macos-universal.zip`,
`gate-ofx-windows-x86_64.zip` or `gate-ofx-linux-x86_64.zip`; see [OpenFX](#openfx-resolve-vegas-nuke-natron).

The macOS download is a universal build (Apple silicon and Intel), as a `.dmg` or a `.zip`.
It's Developer ID-signed and notarised by the release pipeline after publication, so the bundle just loads; if macOS refuses a download, it predates the signing, so download it again. The Windows download is an x64 installer or a `.zip`. It isn't code-signed,
so the installer trips SmartScreen once: **More info** → **Run anyway**.

---

## The machine, not the look

| the machine | what comes out |
| --- | --- |
| the claw pulls down at the projector's rate, with the shutter closed | **the hold**: the clip changes only at pull-downs, FPS times a second. A 30 fps clip at 24 judders the way film on television does |
| blades each open for part of their cycle, the light integrated over each frame your display shows | **flicker at the beat** of the two rates: 72 Hz (24 fps, 3 blades) against 60 Hz is a 12 Hz pulse. Nothing is dimmed on purpose |
| a display frame that spans a pull-down gets light from both frames | **double images**: two frames blended in the proportions of light each got, each at its own weave |
| clearance at the claw and the sprocket teeth, the same perforations carrying each frame | **weave**: each frame lands a little off, and like the last. A shrunk print weaves more, and less like the last |
| grit in the gate cuts the strip as it runs | **scratches that stay put**: a straight line at a fixed place on screen while the picture weaves and moves under it |
| dust sits on the print and rides it | **specks that move with the picture**, for one to four frames |
| a hair caught at the aperture's edge | a silhouette **fixed in the gate**, trembling at each pull-down, until it shakes loose |
| a cement splice | **a jump and a flash** on one frame |
| the reel-change marks | **cue dots** top right, four frames, then four more seven seconds later |
| the aperture is smaller than the printed frame | Framing past 2.3% of the height shows **the frame line**, and past it the neighbouring frame |
| each dye fades at its own rate | **the magenta print**: cyan first, magenta last; the blacks and the frame line go red |
| a lamp and a lens | a carbon arc, xenon or tungsten colour, and **cos⁴** falloff to the corners |

---

## Start here

Put SW Gate on a layer with **some brightness and some movement**: the bundled Beat 001,
NoHopeJustFear_44 or IntoTheGlow_21. Out of the box you get a 24 fps projector with a
three-blade shutter at 270° and a xenon lamp, running a lightly worn print: some weave, a few
scratches and specks, a hair now and then, three splices a minute, and dyes just starting to go.

Then:

1. **Mix → 0 and back.** The clip against the projection. The projection is a touch pink (Age
   0.1) and a touch darker in the corners (Vignette).
2. **FPS → 16.** Watch a pan or any steady motion: the picture now moves in bigger steps, sixteen
   a second, and every few frames a frame shows two pictures at once (see Double images).
3. **Weave → 0.9**, then **Shrinkage → 1.** The frame starts to wander; on a shrunk print it
   wanders more and jumps more from frame to frame.
4. **Scratches → 0.9.** Straight lines down the frame that stay where they are while the picture
   weaves under them: dark ones on the base side, green, yellow or clear ones on the emulsion side.
5. **Dust → 0.9, Hair → 1, Splices up.** Specks that ride the picture for a frame or a few, a hair
   caught in the gate, and a jump and a flash at each splice. Press **Cue Dots** for the
   reel-change marks.
6. **Framing** off the middle: past 2.3% of the height the black frame line slides into view,
   with the next frame beyond it.
7. **Age → 1.** An old print: the greys go pink and the blacks go red.

**Dark clips show little of the print.** Scratches, dust and fading are all changes to what the
lamp puts through the film, so on a clip that's mostly black there's not much to take away. The
bundled clips of thin lines on black (Enter5_12, the AV loops) show the flicker and the weave
but hardly any dirt.

Every slider is declared to the host as 0 to 1. The value each position stands for is given with
each control below.

---

## The Projector group

**FPS** (16, 18, 24, 25; default 24). The projector's running speed: how often the claw pulls
down, and so how often the picture changes. 24 is sound speed; 25 is European television's; 16
and 18 are silent-era speeds. The clip is sampled at each pull-down, so a 30 fps clip at 24 drops
one frame in five and judders.

**Blades** (1, 2, 3; default 3). How many times the shutter interrupts the light per frame. The
pull-down always happens behind a blade. Together with FPS it sets the flicker frequency the lamp
makes (FPS × Blades), and so the beat against your display (see Flicker).

**Shutter Angle** (45° to 315°, default 270°, slider 0.833). How long each blade cycle is open.
Wider is steadier and closer to the clip; narrower flickers harder and holds each picture more
crisply. The light is normalised to the opening, so a steady picture stays at its own brightness
at any angle; at 180° the lit moments peak at twice the picture and white clips, at 270° at 1.33
times.

**Lamp** (Carbon Arc, Xenon, Tungsten; default Xenon). The lamp's colour against a 6504 K
display white: a carbon arc as a 5000 K black body (warm), xenon as 6200 K (nearly neutral),
tungsten as 3200 K (orange, as a 16 mm projector with a halogen lamp). A carbon arc and a xenon
lamp aren't really black bodies.

**Framing** (±half a frame, default centred, slider 0.5). The framing knob. The aperture is
smaller than the printed frame, so the first 2.3% of the height each way is picture; past that
the black frame line comes into view, and past it the neighbouring frame: the previous frame
above, the current picture below (the next frame hasn't arrived).

---

## The Gate group

**Weave** (0 to 1, default 0.25). How far each frame lands off true: a standard deviation of
0.08 mm of film at 1 (about 5.7 px on a 1080-line picture), 0.6 of that vertically, correlated
frame to frame at 0.75, because the same perforator punched every hole.

**Shrinkage** (0 to 2%, default 0.5%, slider 0.25). How much the print has shrunk. A shrunk print's
perforations no longer sit on the teeth, so the weave grows (twice as large at 1%, three times
at 2%) and each frame is less like the last (the correlation, 0.75 on a new print, falls to 0.375
at 2%). At the defaults the weave is about 2 px across and 1.3 px up and down on a 1080-line
picture.

**Hair** (0 to 1, default 0.3). The chance that a hair is caught in the gate in each four-second
stretch (96 projector frames). It pokes in from an edge of the aperture, trembles at every
pull-down and shakes loose. It's in the gate, so it doesn't weave with the picture.

---

## The Print group

**Scratches** (0 to 1, default 0.35). How much grit gets into the gate. Each piece sits at a fixed
place for its life (one to twenty seconds at 24 fps) and cuts a scratch there on every frame, so
the scratch stays put on screen while the picture moves under it. At 1 about six are on screen at
once, at the default about two. Base-side scratches scatter light and print dark; emulsion-side
scratches take dye off from the top layer down, so a shallow one prints green, a deeper one
yellow, the deepest clear.

**Dust** (0 to 1, default 0.3). Specks on the print: about 8 × Dust new ones a projector frame,
each riding the print (and so weaving with the picture) for one to four frames. Most are dark;
some are white, dirt printed in from the negative.

**Splices** (0 to 60 a minute, default 3). How often a cement splice goes through the gate. The
splice frame jumps by 4 to 12% of the height and flashes.

**Cue Dots** (a button). Fires the reel-change marks: dots top right for four projector frames,
then four more 168 frames (seven seconds at 24 fps) later, the motor and changeover cues. In the
OpenFX build it's a toggle you keyframe (see OpenFX).

**Age** (0 to 1, default 0.1). How far the dyes have faded. Each dye keeps `exp(−k × Age)` of its
density, with k = 2.0 for cyan, 0.15 for magenta and 0.8 for yellow, so an old print loses its
cyan first and its magenta last: greys go pink, the blacks and the frame line go red. I picked
the rates to show the documented order rather than fitting them to any stock. At 0.2 every black is already
maroon, which is why the default is 0.1.

**There's no Stock control.** The spec imagined one (Eastmancolor, which fades, against
Technicolor dye transfer, which doesn't). So far there's only Age, and every print fades the same way.

---

## The Output group

**Vignette** (0 to 1, default 0.4). The lens's cos⁴ falloff: at 1 the corners are 35° off axis,
at the default 14° (the corners at 89% of the centre).

**Mix** (0 to 1, default 1). The projection over the clip. At 1 the output is opaque: the
projection paints the whole frame, so a transparent pixel of the clip prints as black film. At 0
it's the clip, with its own alpha.

---

## Flicker

A projector's lamp is interrupted Blades × FPS times a second: 72 Hz at the defaults, 48 Hz for
the classic two-blade 35 mm shutter. Your display shows the light integrated over each of its
frames, so what you see is the beat between the two rates. At a 60 Hz output:

| shutter | lamp | beat | depth (flat grey; Resolume's demo clips) |
| --- | --- | --- | --- |
| 3 blades, 270° (the default) | 72 Hz | 12 Hz | ±7%; 7–9% |
| 3 blades, 180° | 72 Hz | 12 Hz | ±17%; 14–20% |
| 2 blades, 315° | 48 Hz | 12 Hz | ±5%; 3–6% |
| 2 blades, 270° | 48 Hz | 12 Hz | ±10%; 7–13% |
| 2 blades, 180° (classic 35 mm) | 48 Hz | 12 Hz | ±25%; 18–29% |

(measured through the plugin at 60 Hz, 2026-09-25; the "clips" figure is the 12 Hz line of the
picture's light over four seconds of six clips.) At a **50 Hz** output, 24 fps with two blades
beats at 2 Hz, a slow pulse, and 25 fps with two blades doesn't beat at all. The flicker depends
on the output's frame rate, not on anything in the plugin, so a composition at another rate beats
differently.

The default was the classic 2 blades at 180° until the release survey measured it: a ±25–29%
pulse of the whole frame at 12 Hz is too much for a show default.

---

## Double images

A display frame whose exposure spans a pull-down gets light from both projector frames, in the
proportions the shutter let through on each side, and each at its own weave. On a still picture
that's invisible; on fast motion it reads as a double image on one display frame in two or three
at 24 fps. It's what the machine does (it's what a camera with a 360° shutter films when it
films a projector), and it's **not a control yet**. A wider Shutter Angle lights more of
each side of a pull-down, so the default shows it more often than the classic 180° shutter did; a
narrower one leaves more of those frames dark on one side and so clean.

---

## Presets in Resolume's preset menu

From v0.2.2, Resolume's own preset menu, the dropdown at the top of the effect's panel, has six
presets for SW Gate. Gate has no Preset control of its own, so all six are Arena-only. Each sets
**FPS**, **Blades**, **Shutter Angle** and **Lamp**, and the eight wear controls: **Weave**,
**Shrinkage**, **Hair**, **Scratches**, **Dust**, **Splices**, **Age** and **Vignette**. All six use
three blades.

- **Fresh Print**: a new print. 24 fps at 270°, Xenon. Weave 0.1, no shrinkage, no hair,
  Scratches 0.05, Dust 0.1, no splices, Age 0, Vignette 0.3. The cleanest of the six: the
  flicker, the hold, a little weave and the odd mark.
- **Rep-House Print**: a well-run repertory print. 24 fps at 270°, Xenon. Weave 0.4 on a print
  shrunk 1%, Hair 0.5, Scratches 0.7, Dust 0.6, nine splices a minute, Age 0.35 (the blacks
  already maroon), Vignette 0.5.
- **Faded Seventies Print**: a faded 1970s print. 24 fps at 270°, Xenon. Weave 0.3 on a print
  shrunk 0.8%, Hair 0.3, Scratches 0.45, Dust 0.4, about five splices a minute, Vignette 0.45, and
  **Age 0.85**: the greys gone pink, the blacks and the frame line red.
- **Carbon-Arc Picture Palace**: a carbon-arc house. 24 fps with the shutter open to 300°, Carbon
  Arc (warm). Weave 0.5 on a print shrunk 0.6%, Hair 0.4, Scratches 0.5, Dust 0.5, six splices a
  minute, Age 0.5, Vignette 0.6.
- **Silent Era 18 fps**: an 18 fps silent print, heavily worn. 18 fps at 300°, Carbon Arc. Weave
  0.9 on a print shrunk the full 2%, Hair 0.7, Scratches 0.9, Dust 0.85, 24 splices a minute, Age
  0.15, Vignette 0.8. At 18 fps the picture moves in bigger steps than at 24.
- **Tungsten Home Projector**: a 16 fps tungsten home projector. 16 fps at 315°, Tungsten
  (orange). Weave 0.7 on a print shrunk 1.4%, Hair 0.5, Scratches 0.4, Dust 0.7, 18 splices a
  minute, Age 0.3, and the darkest corners of the six, Vignette 0.9.

**The flicker stays gentle.** All six use 3 blades at 270° or wider, so at a 60 Hz output their
flicker is about ±8% of the picture's light or less, like the default's: 24 fps at 270° beats at
12 Hz by about ±8%, and 18 fps at 300° at 6 Hz by about ±4%. None uses the classic 2 blades at
180° (see Flicker).

`presets/arena.json`, in the source, has the exact names and values, with every slider as 0 to 1;
the Projector, Gate, Print and Output sections above say what each position stands for.

There's nothing to install. The first time Arena or Avenue loads Gate, it writes them into
`Documents/Resolume Arena/Presets/Video Effects/SW Gate/` (Avenue's own folders in Avenue) before
Resolume reads that folder, so they're there on the first launch. Loaded anywhere but Resolume, it
writes nothing. They leave **Framing** (where the frame line sits belongs to your clip, not to the
look), **Mix** and Arena's own Opacity alone, and **Cue Dots** is a button you press, so no preset
can store it. Gate only replaces a preset it wrote and you haven't changed: edit one and yours
stays, delete one and it stays gone. Delete the whole `SW Gate` folder to get them all back, or set
the environment variable `STOATWORKS_ARENA_PRESETS=off` to stop it writing anything.

---

## How it works

1. **Clock and film** (CPU, double precision). The film position advances by the host's real
   seconds since the last frame × FPS. The exposure is the whole display period.
2. **Shutter** (CPU, closed form). For each projector frame the exposure overlaps, the light the
   blades let through in the overlap, normalised to the opening.
3. **Hold** (GPU). When the exposure reaches a new projector frame, the host's picture is stored
   (half float) in whichever of two held pictures doesn't hold the previous frame.
4. **Gate and print** (CPU). Each frame's weave offset (a stationary AR(1) process), splice jump
   and Framing; the scratches, dust, hair and cue dots alive on it. Every one is a pure function of
   the film frame and a fixed seed, so two instances show the same print and a resize changes
   nothing.
5. **Output** (GPU). Per projector frame: the held picture at its offset, the frame line or the
   neighbouring frame; the dyes' densities, faded; the scratches, dust, cue dots and hair; the
   frames summed by their shutter weights; the lamp, cos⁴, sRGB and Mix.

Resolume's clock overflows a float, so the film position lives on the CPU in double and the
shaders see only weights and offsets. A frame longer than a quarter of a second is clamped.

Resolume doesn't say whether its clock counts seconds or milliseconds, so for the first few frames
after it loads the plugin runs on its own steady clock while it measures which, then switches to
Resolume's. From v0.2.2 the frame it switches on moves the film by Resolume's own step, one
ordinary frame. Before, that one frame leapt about a quarter of a second: six projector frames at
24 fps in a single display frame, a visible jump just after you applied the effect.

Resolume draws each moment more than once, for its preview, its output and its thumbnails, and
hands the plugin the same time for each. From v0.2.2 a draw less than half a millisecond after the last is that moment again: the
film isn't pulled on, nothing is captured, and the picture is the first draw's. (More than eight in
a row is a stopped clock, and the film stays put.) Before, in the first frames each extra draw
moved the film on a little and exposed only that long, so the preview and the output could
disagree or flash dark or bright; and after a stall the extra draws could show a different held
frame from the first draw's.

---

## Performance

Measured by the offline harness on an M4 Max at the defaults, best of three, `glFinish` both
sides, on a GPU shared with other work: 0.085 ms a frame at 1280 × 720, 0.094 at 1920 × 1080 and
0.265 at 3840 × 2160 (1.6% of a 60 fps frame), holding 14, 32 and 127 MB (two half-float pictures
at the input's size). Those are v0.2.1's figures; v0.2.2 times the same within the noise of a
shared GPU. I haven't timed it inside Resolume, or on Windows.

The OpenFX build renders on the CPU: about 19 ms a frame at 1920 × 1080 on eight threads of
the same M4 Max (18.6–25.7 ms over 24 frames, in a test host, not in Resolve), about two
hundred times the GPU's cost.

---

## If it looks wrong

**The whole frame pulses.** That's the flicker (see Flicker). Widen Shutter Angle; at 315° it's
nearly gone.

**Motion looks doubled every few frames.** Double images at a pull-down (see above). That's the
machine; there's no control for it yet.

**Motion judders.** The hold: the picture changes FPS times a second, and a 30 fps clip at 24 fps
drops a frame in five. Choose 25 fps if the clip is 25 or 50 fps.

**The blacks are red.** Age: the dyes are fading, cyan first. Lower Age to 0 for a new print.

**There's a black band at the top or bottom.** Framing is past the aperture's margin.

**A scratch doesn't move with the picture.** It shouldn't: it's in the gate, not on the film.

**The clip's transparency is gone.** The projection is opaque above Mix 0. Lower Mix to see the
clip's own alpha again.

**The clip stutters or jumps just after you apply Gate.** From v0.2.2 it shouldn't: the frame
where the plugin switched from its own clock to Resolume's used to leap about a quarter of a
second (see How it works). If you still see it, it's a bug worth reporting, with the host and
version.

**The preview and the output show different frames, or one flashes.** From v0.2.2 they
shouldn't. Resolume draws the same moment again for the preview, the output and a thumbnail, and
in the first frames, or after a stall, those extra draws used to move the film. If you still see
it, report it.

**Scratches or dust are missing, or the effect draws nothing, depending on what else is in the
composition.** Fixed in v0.2.2. A host can leave its own drawing settings switched on (blending,
a scissor, a pixel buffer), and before v0.2.2 those reached Gate's passes: a blend changed every
pixel, and a pixel buffer left bound stopped the held pictures being made, so nothing was drawn,
or left the print's texture empty, so every mark vanished. Gate now sets its own state for its
passes and gives Resolume's back exactly as it found it.

**Resolume stalls for a moment when you add the effect.** From v0.2.2 it shouldn't: creating the
effect used to start a shell command, a few milliseconds' work, and now takes microseconds.
Inside Resolume the first instance in a session still puts its presets in place on disk when
they need it (see Presets in Resolume's preset menu).

**SW Gate isn't in the effects browser.** Check the folder under Installing, and that Resolume
was restarted.

**The effect does nothing at all.** A shader that won't compile looks just like that, and
the actual message is in the log:

```
macOS    ~/Library/Logs/gate/gate.YYYY-MM-DD.log
Windows  %LOCALAPPDATA%\gate\logs\gate.YYYY-MM-DD.log
```

It records the GL vendor, renderer and version at load, which pass failed if one did, and at
frame 60 the host's clock and the unit the plugin decided it's in. To put the log somewhere else,
set the environment variable `GATE_LOG_DIR` to a folder. Before v0.2.2 the override was wrongly
named `FILAMENT_LOG_DIR`, copied from a sibling plugin, so setting it for Filament moved Gate's log
too. From v0.2.2 the folder and the file are made when the plugin first sets up its graphics, not
when Resolume creates it, and on macOS an apostrophe in your home folder's path no longer stops
the log being written.

---

## OpenFX (Resolve, Vegas, Nuke, Natron)

The same projector also builds as an OpenFX plugin, released since v0.2.0. Copy `Gate.ofx.bundle`
from the zip for your platform (`gate-ofx-macos-universal.zip`, `gate-ofx-windows-x86_64.zip`
or `gate-ofx-linux-x86_64.zip`) into the OpenFX folder and restart the host:

```
macOS    /Library/OFX/Plugins/
Windows  C:\Program Files\Common Files\OFX\Plugins\
Linux    /usr/OFX/Plugins/
```

It shows up as **Gate**, under **Stoatworks**, with the same controls, ranges, defaults and
groups as the Resolume build. The projector and the print are the same code and the same strip;
the output pass runs on the CPU and matches the GPU's to one level in 255. What differs:

- **The projector runs on the timeline.** The film position is FPS × time, and each output
  frame's exposure is one frame of the timeline, so any frame renders the same whether you
  scrub to it or play up to it. The flicker, the hold and the double images are beats against
  the **timeline's** rate. On a 24 fps timeline at FPS 24 each output frame is exactly one
  projector frame: no flicker, no judder and no double images, though the weave, the print and the marks
  stay. A 25, 30, 50 or 60 fps timeline, or FPS 16 or 18, brings the beat back (the Flicker
  table above is for a 60 fps output, so a 60 fps timeline).
- **FPS can't be keyframed.** The strip would jump rather than slow down.
- **In Fusion the projector reads the effect's frame rate.** Resolve's Fusion page reports
  no frame rate on the clips, so Gate uses the rate it reports for the effect, which is the
  timeline's, and assumes a 24 fps timeline only if a host reports none
  at all. On the Edit page it uses the timeline's rate.
- **Cue Dots is a toggle you keyframe.** Set a keyframe with it off, then one with it on at the
  frame the marks should start: they appear on the projector frame in the gate there, for four
  frames, and again 168 projector frames later. The latest switch on wins; switching off does
  nothing; a toggle with no keyframes never fires.
- **The held pictures are earlier frames of the clip**, fetched where each projector frame was
  pulled down: never more than 2 / FPS seconds back (7 frames of a 60 fps timeline at FPS 16).
  At the very start of a clip there's no earlier frame, and the newer one stands in.
- **Colour is taken as display-referred**, like Resolume's: the clip is decoded as sRGB for the
  print and encoded back. In a scene-linear setup (Nuke, Natron, a linear Resolve node graph)
  convert to an sRGB-like encoding before it and back after.
- The About group is folded at the bottom of the controls; its buttons open the same pages.

The CPU render costs far more than the GPU's: see Performance.

---

## Known limits

- **The machine's behaviour is my choice, not a measurement.** The geometry is published (the 35 mm frame
  pitch, the apertures, the cue timing, the dye layer order), but the weave's size, correlation
  and shrinkage law, the scratch, dust and hair rates and sizes, the splice jump and the three dyes'
  fading rates are numbers picked to show the right thing, not measured from a projector or a
  print.
- **The lamps are black bodies**, which a carbon arc and a xenon lamp aren't.
- **No Stock**: every print fades by the same three rates.
- **Double images are always on** at a pull-down (see above).
- **Scratches are straight.** Scratches from an earlier projection, printed into the base, that
  meander and weave with the picture aren't modelled; neither is a base scratch's bright core.
- **Two instances show the same print**: there's no seed control.
- **The frame below the frame line is the current picture**, not the next frame.
- **The look is judged by eye**: the dust shapes, the hair, the cue dots, the splice flash and the
  lamps' colours. The harness proves each control moves the picture; nothing measures how it looks.
- **In Resolume, only driven through Arena's REST API.** On macOS, v0.2.2 loads in Arena 7.29
  and its six presets are listed, recalled exactly and drawn as stills on a test picture; nobody
  has watched it moving in Arena's window. Everything numeric, the v0.2.2 fixes included, was
  compiled, rendered and measured offline against the real plugin class in a headless CGL
  context, plus an `oxbow` load. v0.2.2 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- **Never seen on camera footage or film scans**, only on Resolume's bundled CG loops.
- **Checked at 320 × 180 and 1280 × 720** in the harness, and only timed at 4K.
- **Only ever run on an Apple M4 Max**, although the macOS build contains an Intel slice. On
  Windows, see the note at the top of this guide.
- **No Preset control**: the six presets are only in Resolume's own menu, so the OpenFX build has
  none.
- **The OpenFX build has met one real host.** It renders in DaVinci Resolve Studio 21.1 on
  macOS as a Fusion tool, within one level in 255 of the fleet's test host (its first build
  failed there); Resolve's Edit and Color pages, Vegas, Nuke and Natron are untried.
  Otherwise it has run in the fleet's test hosts on macOS; the Linux build is only shown to
  load on Rocky 8, and the Windows build only to compile.
- **There's a browser demo** at [gate-demo.stoatworks-labs.com](https://gate-demo.stoatworks-labs.com/). It's a port to a web page, not the plugin: the shaders run in WebGL2, and the projector and the print (the shutter's weights, the weave, the dirt, the dyes, the clock) are rewritten in JavaScript. Its flicker beats against your browser's display rate. The page lists what it doesn't reproduce.

---

## About

The last group, **About**, has the plugin's name, version, licence and maker, and buttons
that open this user guide ([stoatworks-labs.com/software/gate/guide/](https://stoatworks-labs.com/software/gate/guide/)),
the project page, the source on GitHub and the support page in your browser.

## Reporting something

Open an issue at [github.com/stoatworks-labs/gate/issues](https://github.com/stoatworks-labs/gate/issues).
A screenshot, the Projector and Print settings, and the composition's resolution and frame rate
are usually enough to go on. If the effect did nothing, attach the log.
