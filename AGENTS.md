# Pegasus Hoof keymap

This repo is a QMK keymap, not a QMK checkout. Keep `keymap.c`, `config.h`
and `rules.mk` together. See [README.md](README.md) for build and flash steps.

## Hardware and layout

- Use **`bpiphany/pegasushoof/2015:mac`** for this Filco Majestouch TKL
  (ATmega32U2). The old firmware identified itself as 2013. That string and
  the shared DFU ID are not reliable ways to select the PCB revision. The
  2013 scanner loses Space and Z/X/C/V/M on this board.
- Keep one fixed layer. Physical Alt sends Command and Windows sends Option
  on both sides. Preserve ordinary Caps Lock, Right Ctrl and F1–F12. A
  Caps Lock → Escape preference belongs on the individual Mac, not in QMK.
- Keep the startup scans and Bootmagic on physical Esc (row 6, column 9).
  There is no layer or in-use reset chord to fall back on.

## Checks

- Build in a separate QMK checkout. Keep generated `.hex` files out of Git.
- Do not erase or flash a device without explicit approval. Check the target
  and USB port before writing. If a requested backup fails, stop and ask.
- After flashing, verify the image and USB re-enumeration. A successful byte
  comparison cannot verify matrix wiring. Test `z x c v m`, Space, Enter,
  arrows and copy/paste with the physical Alt keys on the actual keyboard.
