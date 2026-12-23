# My Planck rev6 keymap (`xtalx-planck` branch)

This is a personal fork of [QMK](https://github.com/qmk/qmk_firmware), kept so I can rebuild my Planck rev6 firmware. The original QMK readme is further down.

- **My files:** [`keyboards/planck/keymaps/xtalx/`](keyboards/planck/keymaps/xtalx/). The layout is in `keymap.c`.
- **This branch:** QMK as of April 2019 (commit `d7ba190cd9`) plus my keymap. It's deliberately frozen there, because newer QMK would probably need changes to the keymap.
- **Don't** click "Sync fork" or merge newer QMK into this branch. `master` is just an old copy of QMK and doesn't have my keymap.

## Put the current layout back on the keyboard (no build needed)

Flash `keyboards/planck/keymaps/xtalx/planck_rev6_xtalx.bin` using the [flashing steps](#flash-it) below.

## Set up a new Mac (once)

Intel or Apple Silicon doesn't matter. The firmware runs on the keyboard's own chip, so the Mac only needs a compiler that targets it.

```bash
xcode-select --install
brew install --cask gcc-arm-embedded qmk-toolbox
git clone --recurse-submodules https://github.com/xtalx/qmk_firmware.git
cd qmk_firmware
```

To push changes, add an SSH key for the Mac to GitHub, then run:

```bash
git remote set-url origin git@github.com:xtalx/qmk_firmware.git
```

## Change the keymap

1. Edit `keyboards/planck/keymaps/xtalx/keymap.c`.
2. Build from the repo root. This writes `planck_rev6_xtalx.bin` there:

   ```bash
   make planck/rev6:xtalx ALLOW_WARNINGS=yes
   ```

   `ALLOW_WARNINGS=yes` is needed because newer compilers warn about some of the 2019 code, and the build otherwise treats warnings as errors.
3. Flash it and try it out.
4. Save the working version:

   ```bash
   cp planck_rev6_xtalx.bin keyboards/planck/keymaps/xtalx/
   git add keyboards/planck/keymaps/xtalx
   git commit -m "Update keymap"
   git push
   ```

## Flash it

1. Open QMK Toolbox, click **Open** and choose the `.bin` file. In the file picker, press Cmd+Shift+G to paste a path:
   - **After a build:** `planck_rev6_xtalx.bin` in the repo root, e.g. `~/Repos/qmk_firmware/planck_rev6_xtalx.bin`
   - **Saved copy (no build needed):** `keyboards/planck/keymaps/xtalx/planck_rev6_xtalx.bin`

   Make sure the name says `xtalx`. A file called `planck_rev6_default.bin` is the stock layout. Ignore the MCU dropdown, which is for a different type of chip.
2. Put the keyboard in bootloader mode: hold Lower + Raise and press the top-left key (Tab), or press the reset button on the bottom of the board.
3. When Toolbox shows an STM32 DFU device, click **Flash**.

## If the build fails with a newer compiler

Tested in December 2026 on Linux with `arm-none-eabi-gcc` 13.2, 14.2 and 15.2. Homebrew was installing 16.2 on Apple Silicon at that point, which is untested. To use 15.2 on an Apple Silicon Mac without changing anything else:

```bash
cd ~
curl -L https://github.com/xpack-dev-tools/arm-none-eabi-gcc-xpack/releases/download/v15.2.1-1.1/xpack-arm-none-eabi-gcc-15.2.1-1.1-darwin-arm64.tar.gz | tar xz
export PATH="$HOME/xpack-arm-none-eabi-gcc-15.2.1-1.1/bin:$PATH"
```

Then, in the same Terminal window, go back to the repo, run `make clean`, and build again.

---

# Quantum Mechanical Keyboard Firmware

[![Current Version](https://img.shields.io/github/tag/qmk/qmk_firmware.svg)](https://github.com/qmk/qmk_firmware/tags)
[![Build Status](https://travis-ci.org/qmk/qmk_firmware.svg?branch=master)](https://travis-ci.org/qmk/qmk_firmware)
[![Discord](https://img.shields.io/discord/440868230475677696.svg)](https://discord.gg/Uq7gcHh)
[![Docs Status](https://img.shields.io/badge/docs-ready-orange.svg)](https://docs.qmk.fm)
[![GitHub contributors](https://img.shields.io/github/contributors/qmk/qmk_firmware.svg)](https://github.com/qmk/qmk_firmware/pulse/monthly)
[![GitHub forks](https://img.shields.io/github/forks/qmk/qmk_firmware.svg?style=social&label=Fork)](https://github.com/qmk/qmk_firmware/)

This is a keyboard firmware based on the [tmk\_keyboard firmware](http://github.com/tmk/tmk_keyboard) with some useful features for Atmel AVR and ARM controllers, and more specifically, the [OLKB product line](https://olkb.com), the [ErgoDox EZ](http://www.ergodox-ez.com) keyboard, and the [Clueboard product line](http://clueboard.co/).

## Documentation

* [See the official documentation on docs.qmk.fm](https://docs.qmk.fm)

The docs are hosted on [Gitbook](https://www.gitbook.com/book/qmk/firmware/details) and [GitHub](/docs/) (they are synced). You can request changes by making a fork and [pull request](https://github.com/qmk/qmk_firmware/pulls), or by clicking the "suggest an edit" link on any page of the docs.

## Supported Keyboards

* [Planck](/keyboards/planck/)
* [Preonic](/keyboards/preonic/)
* [ErgoDox EZ](/keyboards/ergodox_ez/)
* [Clueboard](/keyboards/clueboard/)
* [Cluepad](/keyboards/clueboard/17/)
* [Atreus](/keyboards/atreus/)

The project also includes community support for [lots of other keyboards](/keyboards/).

## Maintainers

QMK is developed and maintained by Jack Humbert of OLKB with contributions from the community, and of course, [Hasu](https://github.com/tmk). The OLKB product firmwares are maintained by [Jack Humbert](https://github.com/jackhumbert), the Ergodox EZ by [Erez Zukerman](https://github.com/ezuk), the Clueboard by [Zach White](https://github.com/skullydazed), and the Atreus by [Phil Hagelberg](https://github.com/technomancy).

## Official website

[http://qmk.fm](http://qmk.fm) is the official website of QMK, where you can find links to this page, the documentation, and the keyboards supported by QMK.
