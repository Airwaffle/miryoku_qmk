# Custom QMK Keymaps

Custom Colemak DH layouts with Miryoku-style layers for three keyboards.

## Keyboards

| Keyboard | Keymap | Description |
|----------|--------|-------------|
| crkbd (Corne) | `simoncolemak` | Split 3x6+3, standard layout |
| crkbd (Corne) | `simoncolemak_bastardkb` | Split 3x6+3, for BastardKB Charybdis without trackball |
| bastardkb/charybdis/3x6/v2/splinky_3 | `simoncolemak` | Split 3x6, with trackball (2 right thumbs) |

## Setup

### macOS

#### 1. Install QMK CLI

```sh
brew install qmk/qmk/qmk
brew tap osx-cross/avr
brew tap osx-cross/arm
brew install osx-cross/avr/avr-gcc@8
brew install osx-cross/arm/arm-gcc-bin@8
```

Add to `~/.zshrc`:

```sh
export PATH="/opt/homebrew/opt/avr-gcc@8/bin:$PATH"
export PATH="/opt/homebrew/opt/arm-gcc-bin@8/bin:$PATH"
```

#### 2. Clone and configure

```sh
git clone git@github.com:SimonAnderssonSiloB/miryoku_qmk.git
cd miryoku_qmk
qmk setup -H .
```

---

### Windows

The easiest approach is [QMK MSYS](https://github.com/qmk/qmk_distro_msys/releases/latest) — a single installer that bundles MSYS2, the ARM/AVR compilers, and the QMK CLI. No separate toolchain installation needed.

#### 1. Install QMK MSYS

Download and run the latest `QMK_MSYS.exe` installer from the link above, then open the **QMK MSYS** terminal it creates.

#### 2. Clone and configure

```sh
git clone git@github.com:SimonAnderssonSiloB/miryoku_qmk.git
cd miryoku_qmk
qmk setup -H .
```

#### Swedish characters (å, ä, ö) on Windows

The firmware defaults to `UNICODE_MODE_WINCOMPOSE`. Install [WinCompose](https://github.com/samhocevar/wincompose/releases/latest) (free, one-time) and the Swedish keys will work out of the box. No configuration needed beyond running it.

All three keymaps detect the OS each time the keyboard is connected and pick the unicode mode themselves. This is a best guess: if it is wrong, hold MISC (top-left key) and tap the top-right key (Å) to step through WinCompose → macOS → Linux → WinCompose. That choice lasts until the next connection. If the OS can't be recognised, the last used mode is kept. Holding å, ä or ö repeats it.

Each OS also needs its own setup: WinCompose running on Windows, IBus running on Linux, and the "Unicode Hex Input" keyboard layout on macOS.

#### Flashing on Windows

`qmk flash` works inside QMK MSYS, but if you hit driver issues use [QMK Toolbox](https://github.com/qmk/qmk_toolbox/releases/latest) instead: build the firmware with `qmk compile`, then open the resulting `.hex` / `.uf2` file in QMK Toolbox and flash from there.

## Build

```sh
# Corne (crkbd)
qmk compile -kb crkbd -km simoncolemak

# BastardKB Charybdis without trackball (uses crkbd layout)
qmk compile -kb crkbd -km simoncolemak_bastardkb

# BastardKB Charybdis with trackball
qmk compile -kb bastardkb/charybdis/3x6/v2/splinky_3 -km simoncolemak
```

## Flash

Put the keyboard into bootloader mode (double-tap reset), then:

```sh
qmk flash -kb crkbd -km simoncolemak
qmk flash -kb crkbd -km simoncolemak_bastardkb
qmk flash -kb bastardkb/charybdis/3x6/v2/splinky_3 -km simoncolemak
```
