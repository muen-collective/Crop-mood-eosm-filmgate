# Video OS settings-only EOS M build — 21 Dec 2026

This build keeps FilmGate V10's settings-only UI and its Crop Mood/Danne EOS M
recording backend. It does **not** include the earlier `avideoos.mo` HUD trial
or the custom LVGL renderer.

## This pass

- Fixed palette roles in `src/bmp.h` to the Video OS blue:
  `UI_SEL = COLOR_LIGHT_BLUE`, `UI_SEL_TEXT = COLOR_WHITE`,
  `UI_SEL_MUTED = COLOR_GRAY(75)`, `UI_ACCENT = COLOR_CYAN`.
  Warnings and recording colours are unchanged.
- Added `-fcommon` in `src/Makefile.src` for the legacy duplicate tentative
  definition under GCC 13.2.1.
- Ported the module README/dependency scripts (`readme2modulestrings.py`,
  `checkdep.py`, `rbf_read.py`, `align_string_proportional.py`) to Python3 so
  the matching modules can be rebuilt reproducibly.

## Result

EOSM.202 firmware 2.0.202:

| Artifact | SHA-256 |
|---|---|
| `autoexec.bin` | `9f2c3e0263cd4e2174c28a6a4dcae6c625743bc97fb3e71ee182f3ab057b19db` |
| `EOSM_202.sym` | `30488dfb8a58e327e464f7224571bd9c4d5a7c6b0f75d79b823407ac9707de64` |

Rebuilt modules: bench, crop_rec, file_man, hdmi_out, mlv_lite, mlv_play,
mlv_snd, sd_uhs. Enabled on card: the same set except hdmi_out.

Host tests: `sh tests/run.sh` — ALL TESTS PASSED. The ARM compiler is
arm-none-eabi-gcc 13.2.1. No QEMU boot or physical-camera test has been done
for this build yet.

The complete card payload and older-state rollback points are under
`deliverables/eosm-video-os-settings-filmgate-blue-20261221` in the project
workspace (outside this GPL source repository).

## Scope note

This is a first restyle of FilmGate's existing four-page settings surface
(Exposure, Monitoring, Movie, Settings). It is not the React Prototype 02
five-tab information architecture and it does not add the old LiveView HUD.
