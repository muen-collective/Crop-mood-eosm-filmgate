# Video OS — settings redesign on FilmGate

**Branch:** `video-os-settings`  
**Fork:** [muen-collective/Crop-mood-eosm-filmgate](https://github.com/muen-collective/Crop-mood-eosm-filmgate)  
**Upstream:** [shaneintherain/Crop-mood-eosm-filmgate](https://github.com/shaneintherain/Crop-mood-eosm-filmgate)  
**Base:** `05eb468` (V10 work in `main`, 17 Dec 2026)  
**Status:** first settings-only build installed for camera testing (21 Dec 2026).
The first pass applies the Video OS blue selection palette to FilmGate's
existing settings surface. The full five-tab Prototype 02 redesign is not yet
implemented.

## Why this fork

FilmGate already solved the hard EOS M parts that our first module attempt did not:
a maintained, tested crop/recording fork, custom menus that work on the real camera,
HDMI handling, and a recent IR-remote REC toggle. We should build our friendlier
interface on that foundation instead of re-implementing camera glue.

The first pass is deliberately **menu/settings only**:

- keep FilmGate's recorder, crop presets, sensor work, monitoring overlays, playback,
  HDMI handling and stock record display;
- redesign how the user finds and changes settings;
- do not add a separate recording HUD or replace the record display in this pass.

This keeps the risk contained while we get the fork working in QEMU and learn its
layout code.

## What FilmGate starts with

Its menu currently has four top-level pages shown as a tab strip:

| Page | Main job |
|---|---|
| **EXPOSURE** | ISO, shutter, aperture, white balance |
| **MONITORING** | focus assist, exposure aids, overlays, cropmarks |
| **MOVIE** | standard / film format / frames, frame rate, bit depth, sound recording |
| **SETTINGS** | the rest of the capture and camera setup |

Current visual language: dark pages, compact Canon-font rows, orange selection fill,
chevron-on-each-row, a persistent top status strip and a Quick Panel accessed by INFO.
The V10 source also includes IR remote start/stop and a recording-screen repair.

## What to carry over from our React Prototype 02

The direction is a calm cinema-camera settings surface, not a generic form:

- **One clear selection colour, chosen for legibility on the LCD and HDMI.** Prototype 02
  uses our blue accent; FilmGate currently hard-codes orange through `UI_SEL` / `UI_ACCENT`.
  Try a light-blue fixed palette role first and verify contrast in QEMU before committing.
- **Group by the decision the user is making.** Each page should read as one task; do not
  add a settings tree, ML tabs or debug pages to the primary surface.
- **Short captions where they prevent mistakes.** Keep a one-line hint on the selected row
  rather than long always-on paragraphs. Safety and restart consequences must stay explicit.
- **Large touch targets and calm rhythm.** 720 × 480 at 1× is the truth. Keep the existing
  top status strip and FilmGate's working touch target code unless a preview proves a better
  arrangement.
- **No new photo paths.** Movie-mode features only.
- **Screen ownership stays with the tested fork.** No Video OS task or persistent HUD holds
  the framebuffer in this pass.

## First pass (next)

1. Boot this fork in QEMU with the camera's ROM0.BIN / ROM1.BIN and capture its current UI at
   720 × 480. No palette changes before seeing the real display.
2. Prototype the visual restyle behind the fixed palette tokens in `src/bmp.h`
   (`UI_SEL`, `UI_ACCENT`, `UI_SEL_TEXT`, etc.) and compare LCD vs HDMI.
3. Restyle the menu chrome: tab strip, selected row, spacing and hierarchy. Keep the engine
   and all menu behaviour intact.
4. Review copy and grouping on the four pages; only split/add a page if the real captures show
   a clear benefit over FilmGate's existing Exposure / Monitoring / Movie / Settings split.
5. Build, run host tests and ask for a camera test only after QEMU preview is approved.

## Guardrails

- GPL-2.0. Keep upstream attribution: Magic Lantern, Danne/Crop mood, Amit's Slim GUI and
  FilmGate. Preserve the font licences under `data/fonts/source/`.
- Do not add ROM dumps or other Canon firmware data to this public repository.
- Don't rewrite FilmGate's recording/crop/HDMI code while designing the settings layer.
- Don't call a visual pass finished until it has been rendered at the actual 720 × 480 size.

## Relationship to `firmware/eosm-video-os`

The `eosm-video-os` add-on module and Prototype 02 remain design history. This fork is the
new base for the camera-side redesign going forward. Nothing from the old module
(`avideoos.mo`) is included here.
