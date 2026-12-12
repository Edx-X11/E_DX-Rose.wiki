# Apps

All files are in [`ports/`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports). Each port below links to its folder.

## Discord (Vencord, BetterDiscord, Equicord)

**Files:** [`ports/apps/discord`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/apps/discord)

Copy `EDX-Rose.theme.css` into your client mod's themes folder and turn it on. Covers the old, 2024 and 2025 (visual refresh) colour names, on the Dark, Darker and Midnight themes, with a rose-glow background. The Spotify player (Vencord/Equicord **SpotifyControls**, or BetterDiscord SpotifyControls) becomes an E_DX card with a rose progress bar. To use your own picture, set `--edx-bg` at the top of the file to `url("...") center / cover fixed`.

## Firefox

**Files:** [`ports/apps/firefox`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/apps/firefox)

Releases include `EDX-Rose-<version>-firefox.xpi`, signed by Mozilla when the repository has its add-ons key: open it in Firefox and click Add, and it stays installed. To try it without that: `about:debugging` → This Firefox → Load Temporary Add-on → `manifest.json`.

## Chrome, Edge, Brave, Vivaldi

**Files:** [`ports/apps/chromium`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/apps/chromium)

`chrome://extensions` → Developer mode → Load unpacked → pick the `chromium` folder.

## Spotify (Spicetify)

**Files:** [`ports/apps/spicetify`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/apps/spicetify)

Copy the `EDXRose` folder to `spicetify config-dir`/Themes, then `spicetify config current_theme EDXRose color_scheme EDXRose && spicetify apply`.

## Obsidian

**Files:** [`ports/apps/obsidian`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/apps/obsidian)

Copy the `EDX Rose` folder to `<vault>/.obsidian/themes/`, then Settings → Appearance → Themes → E_DX Rose. It follows Obsidian's mode: dark is E_DX Rose, light is Rose Dawn.

Something not working, or a missing app? [Open an issue](https://github.com/Edx-X11/E_DX-Rose/issues).
