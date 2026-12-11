# Terminals

All files are in [`ports/`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports). Each port below links to its folder.

## Windows Terminal

**Files:** [`ports/terminals/windows-terminal`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/terminals/windows-terminal)

Settings → Open JSON file. Paste the contents of `edx-rose.json` into the `"schemes"` list, then set `"colorScheme": "E_DX Rose"` on a profile (or under `profiles.defaults`).

## Alacritty

**Files:** [`ports/terminals/alacritty`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/terminals/alacritty)

Save `edx-rose.toml` next to `alacritty.toml` and add `import = ["~/.config/alacritty/edx-rose.toml"]` (or `[general] import = [...]` on 0.14+).

## Kitty

**Files:** [`ports/terminals/kitty`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/terminals/kitty)

Copy `edx-rose.conf` to `~/.config/kitty/themes/` and run `kitten themes --reload-in=all "E_DX Rose"`, or add `include themes/edx-rose.conf` to `kitty.conf`.

## WezTerm

**Files:** [`ports/terminals/wezterm`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/terminals/wezterm)

Copy `edx-rose.toml` to `~/.config/wezterm/colors/` and set `config.color_scheme = "E_DX Rose"`.

## Konsole (KDE)

**Files:** [`ports/terminals/konsole`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/terminals/konsole)

Copy `EDX-Rose.colorscheme` to `~/.local/share/konsole/`, then Settings → Edit Current Profile → Appearance → E_DX Rose.

## GNOME Terminal / Ptyxis

**Files:** [`ports/terminals/gnome-terminal`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/terminals/gnome-terminal)

Run `bash install.sh`. It makes a new profile called E_DX Rose and changes nothing else.

## foot

**Files:** [`ports/terminals/foot`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/terminals/foot)

Add `include=~/.config/foot/edx-rose.ini` to `foot.ini`.

## iTerm2

**Files:** [`ports/terminals/iterm2`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/terminals/iterm2)

Settings → Profiles → Colors → Color Presets → Import, pick `EDX-Rose.itermcolors`, then choose it.

## Xresources (xterm, urxvt, st)

**Files:** [`ports/terminals/xresources`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/terminals/xresources)

Add `#include "edx-rose.Xresources"` to `~/.Xresources` and run `xrdb -merge ~/.Xresources`.

## Termux

**Files:** [`ports/terminals/termux`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/terminals/termux)

Copy `colors.properties` to `~/.termux/` and run `termux-reload-settings`.

## tmux

**Files:** [`ports/terminals/tmux`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/terminals/tmux)

Add `source-file ~/.config/tmux/edx-rose.tmux.conf` to `tmux.conf` (status bar, panes, messages).

Something not working, or a missing app? [Open an issue](https://github.com/Edx-X11/E_DX-Rose/issues).
