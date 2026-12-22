# 36-key wireless Corne

ZMK v0.3 configuration for this repaired five-column Corne. The left nice!nano runs the keymap and sends keystrokes to the computer. The right half sends key positions to the left half and runs the nice!view display.

## Hardware repairs

Two left columns and the entire left thumb row stopped registering. USB scan logging showed events from the three middle columns. The switches and diodes passed individual checks, and direct matrix tests reproduced the failures at the original controller connections. Moving the affected matrix signals to spare GPIOs and wiring them to the original PCB nets restored the keys. The first spare tried for Q/A/Z, `104`, also failed the direct test, so the final build uses `006`.

| Left keys | Original controller pad | New controller pad | Physical jumper |
| --- | --- | --- | --- |
| Q, A, Z | `029` / P0.29 / D20 | `006` / P0.06 / D1 | `006` to the `029` PCB joint |
| T, G, B | `111` / P1.11 / D14 | `106` / P1.06 / D9 | `106` to the `111` PCB joint |
| All three thumb keys | `011` / P0.11 / D7 | `017` / P0.17 / D2 | `017` to the `011` PCB joint |

The left build expects these three jumpers. The GPIO overrides are in [`config/corne_left.keymap`](config/corne_left.keymap). The physical matrix positions remain compatible with the right half, which uses the stock Corne scan pins.

The right half worked over USB but cut out on battery. A jumper around the intermittent positive battery feed restored battery operation. The right firmware enables nice!view with `nice_view_adapter` and `nice_view`. [nice!nano power pin reference](https://nicekeyboards.com/docs/nice-nano/getting-started/#before-you-start)

## Keymap

The shared [`corne-layout.dtsi`](config/corne-layout.dtsi) uses QWERTY and leaves binding slots empty for the two absent outer columns. Thumb keys are listed from left to right on each half.

| Left thumbs | Right thumbs |
| --- | --- |
| Shift · Numbers · Space | Enter/Ctrl · Symbols · Backspace |

Tap **Enter/Ctrl** for Enter or hold it with another key for Ctrl shortcuts. Hold **Numbers** or **Symbols** to use its layer. Hold both middle thumbs for Setup.

| Layer | Physical keys | Action |
| --- | --- | --- |
| Numbers | `Q W E R T Y U I O P` | `1 2 3 4 5 6 7 8 9 0` |
| Numbers | `H J K L` | Left, Down, Up, Right |
| Numbers | `N M , . /` | Home, Page Down, Page Up, End, Delete |
| Numbers | `;` | Apostrophe |
| Symbols | `A S D` | Tab, Windows, Alt |
| Symbols | `Z X C` | Esc, backtick, tilde |
| Symbols | `Q W E R T Y U I O P` | `! @ # $ % ^ & * ( )` |
| Symbols | `H J K L ;` | `- = [ ]` and backslash |
| Symbols | `N M , . /` | `_ + { }` and pipe |
| Setup | `Q W E R T Y U I O P` | F1–F10 |
| Setup | `H J` | F11, F12 |
| Setup | `A S D F G` | Bluetooth profiles 1–5 |
| Setup | `Z` | Clear the active Bluetooth profile's pairing |

## Build and flash

Open [GitHub Actions](https://github.com/rankchef/zmk-config/actions) and download the `firmware` artifact from a successful run on `main`.

| UF2 | Use |
| --- | --- |
| `corne_left-36key-layout-nice_nano_v2-zmk.uf2` | Left half with the three hardware jumpers. Flash this for keymap updates. |
| `corne_right-nice_view-nice_nano_v2-zmk.uf2` | Right half with nice!view support. |
| `settings_reset-nice_nano_v2-zmk.uf2` | Clear saved settings and Bluetooth bonds when troubleshooting split pairing. |

Connect the half you want to flash by USB, double-press Reset, then copy its UF2 to the `NICENANO` drive. The controller reboots after the copy. For a split pairing reset, flash the reset image to both halves and then restore each half's regular firmware. [ZMK split pairing reset procedure](https://zmk.dev/docs/troubleshooting/connection-issues#reset-split-keyboard-procedure)
