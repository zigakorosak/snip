# snip

A small screenshot tool for **i3 on X11** that freezes *all* monitors at once and lets you pick what to capture — a dragged rectangle, a window, a monitor or everything — then copies it to the clipboard or saves it.

Written because Flameshot (14) asks which monitor to use instead of spanning them, and ksnip didn't fit the i3 workflow. It's a single Python file with no build step and **no dependencies beyond Python itself**: it talks to the X server through `libX11` (part of every Xorg install) via `ctypes`, writes PNGs with `zlib`, and serves the clipboard itself, the way `xclip` does.

## Controls

| Input | Action |
|---|---|
| drag | select a rectangle (drag again to redo) |
| click | select the window under the cursor |
| Ctrl+click | add or remove a window; several windows are captured on their own, with the rest of their bounding box transparent |
| Shift+click, or `m` | select the monitor under the cursor |
| Print, Super+Shift+S, or `a` | select all monitors |
| Ctrl+C / Enter | copy the selection to the clipboard (everything if nothing is selected) |
| Ctrl+S | save to `~/Pictures/Screenshots/YYYY-MM-DD_HH-MM-SS.png` |
| Esc / right click | cancel |

Hovering highlights the window under the cursor; the selected area shows its size.

## Requirements

- X11 with **i3** (window and monitor rectangles come from `i3-msg`; without i3 only drag-select and "all" work)
- Python 3 (standard library only)
- Optional: `notify-send` for the "saved" popup

On a fresh Arch + i3 install that's usually just:

```sh
sudo pacman -S --needed python
```

(`libnotify` adds `notify-send`, but you also need a notification daemon such as `dunst` to see anything.)
Debian/Ubuntu already ship `python3`.

Limits: 24/32-bit colour displays only (the normal case). Copies bigger than the X server's maximum request size (usually 16 MB of PNG) are refused rather than sent in chunks.

## Running with i3wm

1. **Install the dependencies** (see above) and the script:

   ```sh
   git clone https://github.com/zigakorosak/snip.git
   install -Dm755 snip/snip ~/.local/bin/snip
   ```

2. **Try it from a terminal** first: run `~/.local/bin/snip`, drag a rectangle, press Ctrl+C and paste somewhere. Esc closes it.

3. **Bind it to a key** in `~/.config/i3/config`:

   ```
   # snip: drag = area, click = window, Shift+click = monitor, Print again = all,
   #       Ctrl+C copy, Ctrl+S save, Esc cancel
   bindsym Print exec --no-startup-id ~/.local/bin/snip
   bindsym $mod+Shift+s exec --no-startup-id ~/.local/bin/snip
   ```

   The second binding is handy on keyboards without a Print key (e.g. Logitech's K380s, whose screenshot key sends Super+Shift+S). Use the full path: i3 doesn't always have `~/.local/bin` on its `PATH`.

4. **Remove any other bindings for the same keys.** Many distro i3 configs (EndeavourOS, Manjaro) already bind `Print` to scrot, Flameshot or similar — search the config for `Print` and comment those lines out. i3 doesn't warn about duplicates at runtime; only the last one applies.

5. **Reload i3**: `$mod+Shift+c` (or `i3-msg reload`). Press Print.

No `for_window` rules are needed: snip opens as an override-redirect popup that covers every monitor, so i3 doesn't tile or float it.

**Troubleshooting**

- *"Couldn't grab the keyboard" notification*: something else holds the keyboard, usually a lock screen, or i3 itself while the key is still held. Add `--release` to the binding (`bindsym --release Print exec ...`) so snip starts after the key comes up.
- *Nothing happens*: run `~/.local/bin/snip` in a terminal to see the error. `python3: not found` means Python isn't installed.
- *Pasting gives nothing*: after Ctrl+C, a small background `snip` process owns the clipboard until something else is copied (X11 has no clipboard storage of its own). If you kill it, the copied image is gone. Apps must accept `image/png` (browsers, chat apps, GIMP and LibreOffice do).

## Notes

- The screen is captured before the overlay is drawn, so menus and tooltips that close on focus loss are still in the shot.
- If another program holds the keyboard grab (e.g. a lock screen), snip shows a notification and exits instead of leaving a frozen overlay.
- Tabbed/stacked containers: only the visible tab counts as a window. Floating windows take priority over tiled ones.
- Multi-window captures (Ctrl+click) are RGBA PNGs. Pixels outside the chosen windows are erased (transparent black), not just hidden, so nothing from the gaps ends up in the file. Apps that don't support transparency show the gaps as black or white.
- Wayland is not supported.

## License

MIT
