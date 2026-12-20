# Pegasus Hoof 2015 — fixed Mac layout

The Filco Majestouch TKL sends Mac modifiers directly, with no software or
settings required. Both physical Alt keys next to Space send **Command (⌘)**,
and both Windows keys send **Option (⌥)**. Caps Lock, Right Ctrl and F1–F12
work normally. There are no layers, tap/hold keys or mode switches.

Leave Option and Command at their macOS defaults to avoid swapping twice.
For **Caps Lock → Escape on one Mac only**, select the Filco under System
Settings → Keyboard → Keyboard Shortcuts → Modifier Keys and set Caps Lock
to Escape. This does not change the keyboard firmware. The old firmware used
`FEED:6050`; this build uses `4245:6050`. macOS treats these as separate devices.

## Use the 2015 controller target

Build **`bpiphany/pegasushoof/2015:mac`** for this Filco (2015-01-08).
The old USB name said “2013”, but that name came from firmware, not the PCB.
The current 2013 scanner uses a different input pin and column wiring. On this
board it lost Space, Z, X, C, V, M and other keys. Both revisions use the same
ATmega32U2 DFU ID, so that ID cannot distinguish them either.

## Build

Tested with [QMK Firmware `8c04f471f6dd`](https://github.com/qmk/qmk_firmware/tree/8c04f471f6ddb0aefb06230c090d297ef00cfdda).
The generated `.hex` is not tracked. With a configured QMK checkout, run
from this directory. This replaces the `mac` keymap in that checkout:

```sh
qmk="$HOME/qmk_firmware"
keymap="$qmk/keyboards/bpiphany/pegasushoof/2015/keymaps/mac"
mkdir -p "$keymap"
cp keymap.c config.h rules.mk "$keymap/"
make -C "$qmk" "bpiphany/pegasushoof/2015:mac" &&
  cp "$qmk/bpiphany_pegasushoof_2015_mac.hex" .
```

## Flash on macOS

1. Install [QMK Toolbox](https://github.com/qmk/qmk_toolbox/releases/latest)
   (`brew install --cask qmk-toolbox`). Leave Auto-Flash off. Open
   `bpiphany_pegasushoof_2015_mac.hex`.
2. Enter the bootloader using the firmware **currently on the keyboard**:
   - **This Mac keymap:** hold Esc while plugging in. This also clears stored
     QMK settings. No reset shortcut is active while typing.
   - **Old QMK with Command enabled:** while plugged in, hold both Shifts,
     tap B, release all keys and wait a second. Esc is an alternative to B.
   - **Hardware fallback (if fitted):** with the keyboard plugged in, briefly
     pass a small fridge magnet over the plastic just above the Up arrow, near
     the lower-left side of the controller, then remove it. Some units shipped
     without a magnetic switch. See the [Filco TKL reset report](https://geekhack.org/index.php?topic=46700.msg2537042#msg2537042).
3. Release the keys. Wait for **Atmel DFU** (`03EB:2FF0`) and verify
   **ATmega32U2** (not 32U4). Click **Flash** and leave it plugged in until
   verification finishes. If the keyboard still types, it is not in DFU mode.
4. In a text editor, type `z x c v m`, press Enter, then try the arrow keys.
   Select text and use the physical Alt+C and Alt+V to copy and paste.
