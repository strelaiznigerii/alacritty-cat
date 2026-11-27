# alacritty-cat 🐈

> A pixel-art cat that lives **on top of your Alacritty window** under sway —
> transparent, click-through, and only around when your terminal is focused.

![License](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20sway%20%7C%20Wayland-lightgrey)
![Language](https://img.shields.io/badge/language-Python%203-yellow)
![Dependencies](https://img.shields.io/badge/deps-GTK4%20%2B%20gtk4--layer--shell-green)

<p align="center">
  <img src="docs/onscreen.png" alt="The cat sitting on top of a terminal window" width="300">
  &nbsp;&nbsp;
  <img src="docs/sprites.png" alt="All poses of the cat" width="420">
</p>

She walks in nowhere — she simply **appears**, loafes, naps, eats, drinks,
grooms her paw, hops once or twice, and **fades away**. Then she is gone for a
few minutes, like a real cat.

## Features

- **True overlay, not a pane.** A `zwlr-layer-shell` overlay surface sized exactly
  to the focused Alacritty window. No tmux splits, no terminal tricks.
- **Click-through.** Empty input region + `keyboard-mode: none`: clicks and
  keystrokes pass straight through the cat to whatever is underneath.
- **Focus-bound.** Visible only while Alacritty is focused; hides instantly when
  you switch away, and follows the window across monitors and resizes.
- **A small life of her own.** Random chains of 3–5 actions per visit:
  loaf, blink, nap with `z z z`, eat from a bowl, drink water, groom left/right
  paw, hop in place. Visits last ~15–30 s, pauses 1.5–4 min.
- **Gentle rendering.** Soft contact shadow that shrinks mid-hop, fade in/out,
  sub-pixel-smooth motion, rounded pixel corners, breathing idle bob.
- **Cheap.** ~25 fps of a few hundred cairo rects while visible; asleep between
  visits. No polling loops beyond a 0.5 s focus check.
- **Debuggable.** Freeze any pose at the left edge and screenshot it:
  `--always --left --pose GROOM_B`.

## How it works

```
sway (wayland)
 └─ layer-shell surface, layer OVERLAY, anchors TOP|LEFT
     ├─ geometry = focused Alacritty window rect (sway IPC, 0.5 s poll)
     ├─ input region = empty  →  clicks pass through
     ├─ keyboard mode NONE    →  never steals focus
     └─ Gtk.DrawingArea + cairo: pixel sprites, shadow, alpha envelope
```

The script re-execs itself with `LD_PRELOAD=libgtk4-layer-shell.so` when needed,
so the usual "layer shell linked after libwayland" warning never bites you.

## Requirements

| Package | Why |
|---|---|
| `sway` | compositor + IPC for window geometry/focus |
| `gtk4`, `python3-gobject` | window + drawing |
| `gtk4-layer-shell` | overlay surface |
| `python3-cairo` | pixel rendering |
| `python3-pillow` | only for `--preview` |

Fedora: `sudo dnf install gtk4 gtk4-layer-shell python3-gobject python3-cairo python3-pillow`

## Install

```sh
install -Dm755 alacritty-cat ~/.local/bin/alacritty-cat
```

Add to `~/.config/sway/config`:

```
exec ~/.local/bin/alacritty-cat
```

Reload sway (`$mod+Shift+c` by default) — the cat moves in.

## Usage

```sh
alacritty-cat                          # normal life: focus-bound, random visits
alacritty-cat --always                 # ignore focus (useful over any window)
alacritty-cat --always --left          # pin to the left edge
alacritty-cat --always --left --pose SIT   # freeze one pose for inspection
alacritty-cat --preview /tmp/cat.png   # render every pose to a PNG sheet
```

### Poses

| Pose | What she does |
|---|---|
| `SIT` / `SIT_BLINK` | loaf, blink |
| `SLEEP` / `SLEEP2` | nap, closed eyes, floating `z z z` |
| `EAT_A` / `EAT_B` | head down to the bowl, tongue in the kibble |
| `DRINK_A` / `DRINK_B` | lapping water, ripple glint on the surface |
| `GROOM_A` / `GROOM_B` / `GROOM_C` | tongue out, raised paw, mirrored paw |
| `JUMP` | hop in place, legs tucked |

## Tuning

Constants at the top of the script:

| Constant | Meaning | Default |
|---|---|---|
| `SCALE` | pixel size on screen | `8` |
| `GROUND_Y` | floor line, px below window top | `220` |
| `TICK_MS` | animation tick | `40` |
| pause `randint(2200, 6000)` | ticks between visits (1.5–4 min) | — |

Palette is a plain dict (`PALETTE`): swap six values to recolor the cat
(grey tabby, orange, black — whatever your own cat looks like).

## Troubleshooting

- **"Failed to initialize layer surface"** — the script normally fixes this by
  re-execing with `LD_PRELOAD`. If you embed it elsewhere, preload
  `libgtk4-layer-shell.so` before `libwayland-client`.
- **Cat never appears** — she only shows while Alacritty is focused.
  Test with `--always`.
- **Two instances** — `Gtk.Application` single-instance guard forwards activation
  to the running process; kill it with
  `pkill -f '^/usr/bin/python3 .*alacritty-cat'` before restarting with new flags.

## Attribution

The cat's pixel geometry is a fan tribute to the pet cat from
[Stardew Valley](https://www.stardewvalley.net/), recolored to match the author's
own grey tabby. Not affiliated with or endorsed by ConcernedApe.
If you redistribute, consider swapping in your own sprite art.

## License

MIT — see [LICENSE](LICENSE). Code only; sprite art is a fan tribute (see above).
