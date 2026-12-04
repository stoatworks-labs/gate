# gate

A film projector's gate, shutter and print — the clip held at the projector's rate, its
light integrated through the blades, each frame weaving in the gate, and a print with
grit, dust, a hair, splices, cue dots and fading dyes — as an FFGL **effect** for
Resolume Arena/Avenue, and an **OpenFX** effect (`Gate.ofx.bundle`, CPU render) for Resolve,
Vegas, Nuke and Natron. C++/GLSL, CMake MODULE → universal `.bundle` (macOS) + Windows
`.dll`; the OpenFX bundle for macOS (universal), Win64 and Linux. MIT.

Read `AGENTS.md` before changing the shutter, the hold, the print or a check's tolerance.

## Commands (CMake)
- Configure: `cmake -B build -DCMAKE_BUILD_TYPE=Release`
- Fast dev build: add `-DCMAKE_OSX_ARCHITECTURES=arm64`
- Universal (what ships): `cmake -B build-universal -DCMAKE_BUILD_TYPE=Release`
- Build: `cmake --build build --parallel`
- Install into Arena: `cmake --install build` — **not run from a session**, it writes
  into `~/Documents/Resolume Arena/Extra Effects`
- The OpenFX plugin is built by the same configure: `build/Gate.ofx.bundle` (`-DBUILD_OFX=OFF`
  to skip). `-DGATE_BUILD_FFGL=OFF` builds it alone with no FFGL SDK, GL or GLEW (the Linux
  job). Never install it into `/Library/OFX/Plugins` from a session (root-owned). Every
  ofxprobe render in verify.sh and the tools passes `--no-system-dirs`, so an installed copy
  can't shadow the build there, but Resolve loads the installed one: this Mac has a stale Gate
  there from 2026-10-08, and verify.sh prints a note while one is installed
- Render the OpenFX plugin once: `../resolume-ofx-bridge/build/ofxprobe --dir build --render
  com.stoatworks.gate --size 640x360 --out /tmp/o.bmp [--set weave=1]` (time 0, a 60 fps
  clip, its own ramp as input; parameters by script name: `fps`, `blades`, `shutterAngle`,
  `lamp`, `framing`, `weave`, `shrinkage`, `hair`, `scratches`, `dust`, `splices`, `cueDots`,
  `age`, `vignette`, `mix`)
- Render a frame offline: `./build/gatest --out /tmp/f.png --size 1920x1080`
  (90 frames of the moving card at a synthetic 60 fps, then the last one;
  `--average` writes the mean of every frame instead)
- Set anything by name: `--set "FPS=3" --set "Blades=2" --set "Shutter Angle=0.5"`
  (0..1 for sliders, the element index for options, 1 to press Cue Dots)
- List parameters, kinds, defaults and ranges: `./build/gatest --list`
- Other sources: `--source flat --level 0.5`, `--source white`, `--source black`
- The exact GLSL the plugin compiles: `./build/gatest --dump-shaders DIR`
- Footage through the real shaders — **`--pipe`**, raw RGBA frames in, raw RGBA frames
  out, with `--size WxH`, `--fps N` (frame n is clocked at n / fps; keep it under 2000: a
  step under 0.5 ms is a repeat to the plugin) and an optional
  `--script` of `frame Parameter Name value` cues. A slider ramps linearly between
  cues; an option, a boolean and an integer STEP (they hold the last cue at or before
  the frame); an event fires on its cue frame only. A cue naming no parameter is refused
  with exit 2, a partial frame at the end of stdin ends the stream cleanly, a failed
  render or a closed stdout exits 1 (SIGPIPE is ignored, so never 141):
  `ffmpeg -i clip.mov -vf fps=60 -f rawvideo -pix_fmt rgba - | ./build/gatest --pipe --size 1280x720 [--script cues.txt] | ffmpeg -f rawvideo -pix_fmt rgba -s 1280x720 -r 60 -i - out.mov`
  (Resolume's demo clips are 30 fps: `fps=60` shows each twice, as a 60 Hz host does)

## Verify
- Everything: `tools/verify.sh` (fresh universal build + glslc + the reserved-word grep
  + every physics check at 320x180 AND 1280x720 AND on the software renderer + --pipe + the
  repeats (`--pipe` once against `--repeat 3`, every physics check with `--repeat 3`,
  `--hostclock`) + `--glstate` at both rasters + `--construct` + the sweep + the bundle and
  oxbow + the openfx step + the Arena presets; ~6 min on this Mac, most of it the software
  renderer)
- The flicker's spectrum is the shutter's Fourier series: `./build/gatest --flicker`
- The hold, the pictures per second, the pull-down in the dark: `./build/gatest --hold`
- Scratches stay put while the picture moves; side sets polarity: `./build/gatest --scratch`
- Weave sigma and lag-1 correlation, with and without shrinkage: `./build/gatest --weave`
- Fading toward magenta, each dye on its law: `./build/gatest --fade`
- The print and the held pictures survive a resize: `./build/gatest --resize`
- The checks can fail: `./build/gatest --negative`; one perturbation verbosely:
  `./build/gatest --perturb BITS --scratch` (bits in `Model.h`)
- The host's habits (v0.2.2), GPU only: `--hostclock` (8 checks: Resolume's ms clock from 1e8
  and a seconds clock from 100, undeclared, three draws an instant, paced in real time —
  every repeat is its instant's first draw byte for byte, no step over 0.1 s, the host's own
  1/60 s from frame 8; then a declared clock with a 0.1 s stall), `--glstate` (11 checks: a
  dirtied host through ProcessOpenGL, InitGL and DeInitGL — every item handed back, the
  picture a clean state's; verify.sh runs it at 320x180 and 1280x720)
- `--construct` (3 checks): the process's FIRST constructor under 1 ms, no log folder; after
  InitGL the log is in `GATE_LOG_DIR`. `main()` runs it before anything else and makes a fresh
  `GATE_LOG_DIR` (with an apostrophe) unless one is set; one naming an existing folder fails,
  so verify.sh runs it under `env -u GATE_LOG_DIR`
- `--repeat N` (any rendering check or `--pipe`): every frame drawn N times at one SetTime,
  the last draw read back. verify.sh runs the six physics checks with `--repeat 3` at 320x180
- Every check takes `--size WxH`. CI (`.github/workflows/ci.yml`) runs `--names`, the six
  physics checks and `--negative` at 320x180, and the sweep; it does NOT run the repeats,
  `--hostclock`, `--glstate`, `--construct` or the Arena presets step — verify.sh does
- CI's renderer, on this Mac: `GATEST_RENDERER=software ./build/gatest --weave --size 320x180`
  (Apple's software renderer, not repeatable at the last bit; verify.sh runs every physics
  check on it, but not `--hostclock`, which it is too slow to pace, nor `--glstate`, whose
  byte-for-byte results it doesn't repeat; `--construct` runs once, on the GPU)
- No name over 16 characters, none duplicated: `./build/gatest --names`
- No dead controls: `python3 tools/sweep.py` (`--size WxH`, `--jobs N`)
- Render cost and the state held: `./build/gatest --bench`
- What a host sees: `~/Projects/resolume/oxbow/build/oxbow probe build-universal/Gate.bundle`
- The OpenFX build against the FFGL build, frame 0 on ofxprobe's input, per pixel:
  `python3 tools/ofx_agree.py --ofxprobe ../resolume-ofx-bridge/build/ofxprobe --dir build
  --gatest build/gatest ["fps=0|FPS=0" ...]` (`--control` for a pair that must differ);
  verify.sh runs it at four settings and one control
- The same over time: `python3 tools/ofx_sequence.py --ofxprobe <test host> --dir build
  --gatest build/gatest --fps 16 [--frames 120] [--cue 10,300] [pairs]` — needs the test
  host with `--seq`/`--key`/`--batch` (built from resolume-ofx-bridge, October 2026); frames
  where gatest's accumulated clock ties at a pull-down (FPS 24 from frame 14, 25 from 11)
  are reported apart
- The Arena presets are current: verify.sh's "Arena presets" step runs the kit's
  `arena_presets.py build . --check` (kit path overridable with `ARENA_PRESETS_KIT`;
  skipped loudly without the backend checkout)

## Arena presets
- SW Gate (`presets/arena/Video Effects/SW Gate/`) has six, all Arena-only (there is no
  Preset control): Fresh Print, Rep-House Print, Faded Seventies Print, Carbon-Arc Picture
  Palace, Silent Era 18 fps, Tungsten Home Projector. Each sets FPS, Blades, Shutter Angle,
  Lamp and the eight wear controls; all six are 3 blades at 270° or wider (photosensitivity).
  Ledger `GA01` (`arena_presets_embed(gate_core … GA01)`).
- **`presets/arena.json` is hand-written**, in slider units: Shutter Angle = (degrees − 45) /
  270, Splices = per minute / 60, Shrinkage = percent / 2, Vignette = degrees / 35; choices by
  option NAME, looked up in `presets/arena-schema.json`. Edit it, then
  `python3 ~/Projects/infrastructure/stoatworks-backend/resolume-presets/arena_presets.py build <worktree>`
  for `presets/arena/**.xml`, compiled in by `cmake/ArenaPresets.cmake`. Commit both: the
  build only embeds the XML.
- `keep`: Framing (a property of the clip), Mix, Opacity. Cue Dots is a momentary event and
  can't be stored. The About block is never carried.
- `presets/arena-schema.json` is `arena_presets.py harvest <worktree>` against a running Arena;
  redo it when a control changes. `check` and `shots` need Arena restarted on the new build.
- `source/ArenaPresets.{h,cpp}` and `cmake/ArenaPresets.cmake` are vendored by the kit's
  `sync.sh`; edit the master. The constructor calls `installBundled`, which writes only inside
  Arena/Avenue, once per process, and never deletes: keep preset names stable once shipped.

## Notes
- **The machine, not the look.** `Model.{h,cpp}` is the projector and the print in
  double on the CPU: the shutter's light per projector frame (closed form), the weave
  (a stationary AR(1) as a moving-average sum), the scratches, dust, hair, splices, cue
  dots, the dyes' retention and the lamps. `Shaders.cpp`'s output pass samples, prints
  and sums. A wrong projector is a fix in `Model.cpp`; a wrong print on screen, in GLSL.
- **Time is the film position, in double.** Projector frames, advanced by each display
  frame's real seconds × FPS. The exposure is the whole display period; a frame on
  which the host clock did not move reuses the last exposure's length. The shader sees
  weights and offsets, never a time.
- **One clock, repeats held** (v0.2.2, `advanceClock( step )`). Resolume's clock is
  undeclared: the wall clock drives until the unit vote settles, then the host's own step,
  from the very draw it settles on (wheel's `Clock.cpp`; the old two-clock difference leapt
  ~250 ms there). A draw under 0.5 ms after the last counted one (`kRepeatSeconds`) is the
  same instant drawn again (Resolume draws each 2–3 times): nothing moves, nothing is
  captured, for up to 8 in a row (`kMaxRepeats`). Votes and steps are measured between
  counted draws only. `--hostclock`
- **`previousHeld`** is the frame in the older held picture, recorded at the swap. Never
  `heldFrame − 1`: after a long step that names the wrong frame.
- **`HostGLState` (`GLState.h`) wraps InitGL, ProcessOpenGL and DeInitGL**: the host's GL
  state saved and put back on every return; blend, depth, scissor, cull, pixel buffers off
  for the passes. A new pass that binds a fifth texture unit needs `kUnits` raised.
  `--glstate`
- **The constructor must take microseconds** (Arena 7.29 constructs the next instance while
  it deinitialises the last). No `diag::init` there: InitGL opens the log (mkdir(2), never a
  shell). The one disk write a constructor may make is `installBundled`, inside Arena or
  Avenue. `--construct`
- **The print is a pure function of the film position and a seed.** Nothing about it
  lives in a GPU buffer, so a resize cannot touch it. The cue schedule is the one piece
  of state (the frame Cue Dots was pressed on).
- **The held pictures are RGBA16F.** A value predicted from the input is off by up to
  2^-11 of it once stored; checks measure the stored picture (a white reference half,
  ratios of two renders) instead. White stores exactly.
- **Held pictures are resampled on a resize, never reallocated** — the previous frame is
  still lit through the shutter on a straddling exposure. `--resize` part 2.
- **Scratches are in the gate** (fixed on screen, the picture weaves under them); dust
  and cue dots are on the print (they weave with it); the hair is in the gate.
- **Output alpha is 1 at Mix 1** (`mix( src.a, 1, Mix )`): the projection paints the
  whole frame. Resolume's demo clips carry alpha; a transparent pixel prints as black.
- **`Perturb` bits, `Probe` and the scratch override are test hooks**, inert in the plugin.
- **Parameter names must be unique** — `--set` and the sweep find them by name.
- `SetParamInfo` clamps a STANDARD default into 0..1 before `SetParamRange` can widen
  it, so every slider is 0..1 and `Controls.cpp` holds the units, with inverses. Options
  map by index; their range reads back 0..1.
- Override `SetTextParameter` to return FF_SUCCESS for the About block, or no host can
  instantiate the plugin at all.
- `gate_core` is an OBJECT library, not STATIC — the plugin registers itself from a
  file-scope constructor nothing references by name. `gate_model` (Model, Controls,
  Exposure) is a second, GL-free OBJECT library both plugins link; name it on every final
  target, because an OBJECT library's objects do not travel through another OBJECT library.
- **Two builds, one projector.** `Exposure.cpp` turns the segments and the controls into
  everything the output pass reads except the pictures (weights, offsets, flags, the
  print-data row, the constants); `Gate.cpp` uploads it, `source/ofx/GateOFX.cpp` hands it to
  `Projection.cpp`, the output pass in C++. **`kOutputBody` and `Projection.cpp` are one
  pass written twice** — both marked `//= mirrored`; edit both, then run verify.sh (the
  openfx step compares them pixel for pixel). A change to Exposure, Model or Controls needs
  no mirror.
- **OpenFX time is the timeline**: p1 = FPS × (t + 1) / rate, the exposure one output frame,
  the held pictures fetched at the output frames the FFGL bookkeeping would have captured
  them on (`holdAt`). Pure in t; FPS does not animate; Cue Dots is a toggle whose last
  off→on switch fires (searched back at most 172 projector frames, skipped with no keys).
- **Fusion reports no frame rate on the clips** (Resolve 21.1's Fusion page: none on any
  clip, but the effect reports the timeline's rate — checked at 24 and 25 fps). `frameRate()` reads the output clip, the source, then the
  effect, each in its own try/catch, and falls back to 24; `getFramesNeeded`,
  `getClipPreferences` and the premultiplication reads never throw; nothing reads the frame
  range. Before this the missing property escaped render and failed the composition.
  The test host's `--quirks fusion` reproduces it; `OFXHOST=<that ofxprobe> tools/verify.sh`
  runs the fusion step (render under the quirk, byte-identical to a 24 fps host, not to a
  60 fps one), and skips it without one.
- **The GPU's half-float store rounds toward zero** (measured on this Mac, not documented):
  the FFGL build's held pictures are up to 2^-11 darker than the float the OpenFX build
  keeps, so the two agree to 1/255 with the OpenFX one a level brighter on the 2–5% of
  pixels that sit on a rounding edge, never darker. With the truncation emulated in the CPU
  copy they agreed on all but 0–2 pixels of 57 600 (AGENTS.md, "The OpenFX build").
- `FFGLScopedFBOBinding.h` is not in the umbrella header; include it by hand.
- macOS build must be universal. Verify with `lipo`, never the build log.
- GLSL 4.10 reserved words are not identifiers: `patch sample input output filter
  common active half layout flat packed` and the rest of s3.6; `verify.sh` greps the
  dumped shaders for them. MSVC has no `M_PI` (use `model::kPi`), `far`/`near` are
  macros there, and `<cmath>` is included wherever `std::lround` is used.
- FFGL id is `GA01`, display name `SW Gate`.

## Not done yet
- **In Resolume, only driven through REST.** v0.2.2 loads in Arena 7.29 on macOS and its six
  presets list, recall exactly and draw as stills; never watched moving. Everything numeric
  is measured offline against the real plugin class in a headless CGL context, plus an
  `oxbow` load. On Windows v0.1.0 passed the fleet's Arena gate (Arena 7.27.1, llvmpipe), 9/9
  (see AGENTS.md); v0.2.2 on Windows: Arena 7.27.1 on win-lab (Mesa llvmpipe) loaded it with every control as declared and listed and recalled all 6 presets exactly; the gate passed 9 checks and failed none.
- Not verified: if Arena drew thumbnails through the same instance at another size, the held
  pictures would be resampled on every draw.
- **The OpenFX build has met one real host**: Resolve 21.1's Fusion page, where the
  first build failed (no frame rate) and the fixed one renders within 1/255 of the test
  host at 24 fps (the lead, 2026-10-04, six 1080p frames). Resolve's Edit and Color pages,
  Vegas, Nuke and Natron are untried. Otherwise ofxprobe and the test host on macOS, a
  Rocky 8 `dlopen` in CI, the Windows compiler.
- No Preset control (the six presets are Arena-only, above), no Stock or seed control.
- The default shutter is 3 blades at 270° (photosensitivity; AGENTS.md "The three questions").
- `StoatworksAbout.h`, `ATTRIBUTIONS.md`, `.github/ISSUE_TEMPLATE/` and `.github/FUNDING.yml`
  are GENERATED by the backend's sync scripts; the user guide is `docs/USER-GUIDE.md` (PDF
  generated).

## Browser demo

`demo/` is the page at **gate-demo.stoatworks-labs.com**, deployed from
`wrangler.toml` (a Worker route over a proxied `AAAA 100::` DNS record, not a
custom domain) with `cf-run npx wrangler deploy` or by any push to main — no build
step; what is committed is what is served. `demo/vendor/` is copied in by
`~/Projects/infrastructure/stoatworks-backend/resolume-demo/sync.sh gate` and is not
a place to edit.
- **A shader or constant change in the plugin: `python3 demo/tools/sync_shaders.py`**
  (splices Shaders.cpp's strings, Shaders.h's layout, Model.h's constants and the
  Controls lists into `demo/plugin.js`), then `python3 demo/tools/check_shaders.py`
  (in verify.sh). Never hand-edit the generated block.
- The page's CPU half (Model.cpp's shutter, weave, print and lamps, Controls.cpp's
  laws, the clock, hold and print upload of `ProcessOpenGL`) is a **hand port**;
  change it by hand with the C++. Only a reader checks it. The defaults are
  hand-copied from `Gate::Gate()` too. v0.2.2's `previousHeld` is ported; the repeat guard
  and the one-clock step are not (the page's kit clock has no vote and draws each frame
  once). The port is live only once the page is redeployed.
- Verify a deploy **by content**:
  `curl -s 'https://gate-demo.stoatworks-labs.com/?cb=1' | grep -o '<title>[^<]*'`.

## Diagnostics

`source/Diag.{h,cpp}` — log file only, no crash handler (this runs inside Resolume).

    ~/Library/Logs/gate/gate.YYYY-MM-DD.log        (macOS)
    %LOCALAPPDATA%\gate\logs\gate.YYYY-MM-DD.log   (Windows)

Frame 60 logs the host clock's raw value, the unit the voting settled on, the step and the
film position. `GATE_LOG_DIR` overrides the folder (before v0.2.2 it was wrongly
`FILAMENT_LOG_DIR`, copied from filament). The log is opened by InitGL, not the
constructor; the preset installer's logger opens it itself if it runs first.
