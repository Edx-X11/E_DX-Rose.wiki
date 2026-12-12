# Editors and dev tools

All files are in [`ports/`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports). Each port below links to its folder.

## VS Code (and VSCodium, Cursor)

**Files:** [`ports/editors/vscode`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/editors/vscode)

Copy the folder to `~/.vscode/extensions/edx-rose`, restart, then Preferences: Color Theme → E_DX Rose. `npx @vscode/vsce package` makes a .vsix.

## JetBrains IDEs

**Files:** [`ports/editors/jetbrains`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/editors/jetbrains)

Settings → Editor → Color Scheme → ⚙ → Import Scheme → `EDX_Rose.icls`. Pair it with the Darcula UI (Rose Dawn: `EDX_Rose_Dawn.icls` with the Light UI).

## Vim / Neovim

**Files:** [`ports/editors/vim`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/editors/vim)

Copy `colors/edx-rose.vim` to `~/.vim/colors/` (Neovim: `~/.config/nvim/colors/`), then `set termguicolors` and `colorscheme edx-rose`.

## Sublime Text

**Files:** [`ports/editors/sublime-text`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/editors/sublime-text)

Copy `EDX Rose.sublime-color-scheme` to your Packages/User folder and pick it in UI: Select Color Scheme.

## Helix

**Files:** [`ports/editors/helix`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/editors/helix)

Copy `edx_rose.toml` to `~/.config/helix/themes/` and set `theme = "edx_rose"`.

## Zed

**Files:** [`ports/editors/zed`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/editors/zed)

Copy `edx-rose.json` to `~/.config/zed/themes/` and choose E_DX Rose in the theme picker.

## Emacs

**Files:** [`ports/editors/emacs`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/editors/emacs)

Put `edx-rose-theme.el` on `custom-theme-load-path` and run `(load-theme 'edx-rose t)`.

## Notepad++

**Files:** [`ports/editors/notepad++`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/editors/notepad%2B%2B)

Copy `EDX Rose.xml` to `%AppData%\Notepad++\themes\`, restart, then Settings → Style Configurator → E_DX Rose.

## bat

**Files:** [`ports/tools/bat`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/tools/bat)

Copy `EDX Rose.tmTheme` to `$(bat --config-dir)/themes/`, run `bat cache --build`, then `--theme="EDX Rose"`.

## delta (git diffs)

**Files:** [`ports/tools/delta`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/tools/delta)

Include `edx-rose.gitconfig` from `~/.gitconfig` and set `[delta] features = edx-rose`. Needs the bat theme above.

## btop

**Files:** [`ports/tools/btop`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/tools/btop)

Copy `edx-rose.theme` to `~/.config/btop/themes/` and pick it in the options menu.

## fzf

**Files:** [`ports/tools/fzf`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/tools/fzf)

Add `source /path/to/edx-rose.sh` to your shell start-up file.

## Starship prompt

**Files:** [`ports/tools/starship`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/tools/starship)

Merge `edx-rose.toml` into `~/.config/starship.toml`.

## fastfetch

**Files:** [`ports/tools/fastfetch`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/tools/fastfetch)

Run `fastfetch -c /path/to/edx-rose.jsonc`, or copy it to `~/.config/fastfetch/config.jsonc`.

Something not working, or a missing app? [Open an issue](https://github.com/Edx-X11/E_DX-Rose/issues).
