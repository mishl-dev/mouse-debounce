# mouse-debounce

Mouse double-clicks on a single click? That's a worn switch bouncing. This
tool sits between your mouse and your computer and filters out the fake extra
clicks — no new mouse (or soldering iron) needed.

Linux, Wayland and X11.

## Install

```bash
cargo build --release
sudo cp target/release/mouse-debounce /usr/local/bin/
```

## Setup

Copy the example config, and set `device` to your mouse's `event-mouse` node
in `/dev/input/by-id/` (or leave it unset to auto-detect):

```bash
# System-wide — use this with sudo / the service (recommended)
sudo mkdir -p /etc/mouse-debounce
sudo cp config/config.example.toml /etc/mouse-debounce/config.toml

# Per-user — only when running without sudo (needs input group access)
mkdir -p ~/.config/mouse-debounce
cp config/config.example.toml ~/.config/mouse-debounce/config.toml
```

Run it:

```bash
sudo mouse-debounce --config /etc/mouse-debounce/config.toml  # system
mouse-debounce                                                 # per-user
sudo mouse-debounce --device /dev/input/by-id/usb-...-event-mouse --ms 50  # no config
```

As root it only reads the system config, never `~/.config`. With no system
config it falls back to defaults (auto-detected mouse, 40 ms). Add `--verbose`
to see what is being filtered.

## Tuning

`ms` is how long bounces are ignored after a click (default 40). Higher means
fewer double-clicks, but a later release. Per-button overrides are optional:

```toml
ms = 35
[buttons]
"272" = 55  # left — worn
"273" = 20  # right
"274" = 10  # middle (275/276 = side buttons)
```

Notes:

- Presses are instant; only releases are delayed by `ms`. Double-clicks
  faster than `ms` can merge into one — lower it if that happens.
- Holding/dragging is safe. Only mouse buttons are debounced; keyboard keys
  on combo dongles pass through, but prefer the mouse-only `event-mouse` node.
