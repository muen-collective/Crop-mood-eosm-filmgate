# Running EOS M in Magic Lantern QEMU

Notes for bringing up an EOS M emulator **without touching the camera again**.
The emulator is a development aid, not a substitute for a final camera stability test.

**Build status (19 Dec):** qemu-eos v4.2.1 (commit `4b667a1`) configured and compiled in
our Linux Docker container; the target `qemu-system-arm` and the `libmagiclantern.so`
plugin are built. ROM0.BIN / ROM1.BIN / SFDATA.BIN from the camera are still needed
before the first EOS M boot.

## 1. Get the ROM dumps from the camera (already likely done)

Magic Lantern includes an automatic ROM backup (`CONFIG_AUTOBACKUP_ROM`, on by default
in Danne's build and this fork). On the first ML boot it writes:

```
ML/LOGS/ROM0.BIN   16 MiB   from 0xF0000000
ML/LOGS/ROM1.BIN   16 MiB   from 0xF8000000
```

Our first test boot already produced both files on the card. Check/reuse those before
doing anything else.

If they are missing:

1. Boot Magic Lantern normally from the SD card.
2. Open the ML menu and find **Debug → Dump ROM and RAM**. This runs `dump_rom_task`,
   which writes `ML/LOGS/ROM0.BIN`, `ML/LOGS/ROM1.BIN` (and a `RAM4.BIN`).
3. Wait until it finishes, power off and copy the two ROM files to the computer.

The dump takes a little time; the task writes 16 MiB twice. The files are raw Canon
firmware data — **keep them local and never commit or upload them**.

### EOS M also needs `SFDATA.BIN`

The EOS M model has an 8 MiB serial flash. QEMU exits if it cannot open
`SFDATA.BIN`. The release card did not include the `sf_dump` module, so we built
it from Magic Lantern's `modules/sf_dump` and packaged a small overlay:

`firmware/eosm-video-os/build/eosm-rom-dump-tools.zip`

After disabling the old test module, copy that overlay onto the card, boot ML,
then **Debug → Dump serial flash**. It writes `ML/LOGS/SFDATA.BIN`
(8,388,608 bytes). The built module and source are in
`firmware/eosm-video-os/artifacts/sf_dump.mo` and
`references/danne-magiclantern_hg_02/modules/sf_dump/` (nkls, GPL-2.0).

## 2. Emulator source

- [reticulatedpines/qemu-eos](https://github.com/reticulatedpines/qemu-eos) — patched
  upstream QEMU with Magic Lantern camera models and test helpers.
- Work on the `qemu-eos-v4.2.1` branch. This contains an `EOSM` model and a `magiclantern/`
  runner. The Danne tree also carries an older in-tree QEMU 2.5 recipe in `contrib/qemu`.
- The newer [magiclantern_simplified](https://github.com/reticulatedpines/magiclantern_simplified)
  repo is the reference ML source expected by the runner. For our redesign, the actual
  source used for stubs can be this FilmGate fork.

The runner needs a build directory next to the source. Per the qemu-eos
`magiclantern/README.md`:

```bash
mkdir qemu-eos-build
cd qemu-eos-build
../qemu-eos/configure --target-list=arm-softmmu --enable-plugins \
  --disable-docs --enable-vnc --enable-gtk --disable-vte
make -j$(nproc)
make plugins
cp tests/plugin/libmagiclantern.so arm-softmmu/plugins/
```

A Linux environment is the supported path. We configured/built it with the submodules
`dtc`, `capstone`, `slirp` and `ui/keycodemapdb` populated (Ubuntu 24.04, GCC 13,
`--target-list=arm-softmmu --enable-plugins --disable-docs --enable-vnc --disable-gtk
--disable-sdl --disable-vte --disable-werror`).

## 3. ROM directory

`run_qemu.py` reads ROMs from the `--rom-dir` argument (default `../roms` from the runner).
The model directory is `$QEMU_EOS_WORKDIR/EOSM/`; qemu-eos v4.2.1 uses:

```
roms/EOSM/ROM0.BIN
roms/EOSM/ROM1.BIN
roms/EOSM/SFDATA.BIN
```

Do not rename or edit the files. They are copyrighted Canon firmware/data and must not
be committed to this public fork.

## 4. Boot

From `qemu-eos/magiclantern`:

```bash
./run_qemu.py EOSM --help
# stock firmware, no ML:
./run_qemu.py EOSM
# attempt to boot autoexec.bin from the card image:
./run_qemu.py EOSM --boot
```

Use `--source-dir` to point at this fork when the runner reads camera stubs. The bundled
`disk_images/sd.qcow2.xz` is a virtual card; install our built zip into that image before
booting (or use the runner's card-image workflow).

For headless review the runner's `QemuRunner` has `capture_screen()` using the QEMU
monitor `screendump`; `run_qemu.py` itself defaults to a GTK window.

## What the emulator can and cannot prove

- **Good for:** boot, module loading, menu/settings rendering, key routing, touch
  coordinates, screen transitions, GDB inspection and repeatable UI captures.
- **Not a substitute for:** real sensor/crop behaviour, SD write speed, RAW recording
  integrity, overclock safety, real-time performance, battery/thermal behaviour.

---

Sources: [Magic Lantern QEMU guide](https://hg.sr.ht/~ml/magic-lantern/raw/contrib/qemu/README.rst?rev=tip),
[qemu-eos](https://github.com/reticulatedpines/qemu-eos), and ML's
`src/boot-hack.c` / `src/debug.c` (automatic and manual ROM dump paths).
