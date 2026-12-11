# Design and web

All files are in [`ports/`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports). Each port below links to its folder.

## CSS variables

**Files:** [`ports/web/css`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/web/css)

`<link rel="stylesheet" href="edx-rose.css">`, then `color: var(--edx-text); background: var(--edx-background);`.

## Sass / SCSS

**Files:** [`ports/web/scss`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/web/scss)

`@use "edx-rose" as edx;` then `edx.$edx-accent`. A `$edx-rose` map is there for loops.

## Less

**Files:** [`ports/web/less`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/web/less)

`@import "edx-rose.less";` then `@edx-accent`.

## Tailwind CSS v4

**Files:** [`ports/web/tailwind`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/web/tailwind)

`@import "tailwindcss"; @import "./edx-rose.theme.css";` then classes like `bg-edx-night1 text-edx-text border-edx-border`.

## Tailwind CSS v3

**Files:** [`ports/web/tailwind`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/web/tailwind)

`presets: [require("./edx-rose.preset.js")]` in `tailwind.config.js`; same class names.

## JSON (any app or script)

**Files:** [`ports/web/json`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/web/json)

`edx-rose.json` has every colour as hex and RGB, with names, groups, roles and the ANSI 16.

## Design tokens (Figma, Penpot)

**Files:** [`ports/design/tokens`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/design/tokens)

`edx-rose.tokens.json` uses the W3C design-token format: import it with Tokens Studio for Figma, Penpot or Style Dictionary.

## Adobe (Photoshop, Illustrator, InDesign) and Affinity

**Files:** [`ports/design/adobe`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/design/adobe)

Swatches panel → Import Swatches → `EDX-Rose.ase`. Affinity: Swatches → Import Palette.

## GIMP, Inkscape, Krita, Aseprite, Blender

**Files:** [`ports/design/gimp`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/design/gimp)

Import `EDX-Rose.gpl` as a palette (Inkscape: copy to `~/.config/inkscape/palettes/`).

## Paint.NET

**Files:** [`ports/design/paint.net`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/design/paint.net)

Copy `EDX-Rose.txt` to `Documents\paint.net App Files\Palettes`.

## Sketch

**Files:** [`ports/design/sketch`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/design/sketch)

Load `EDX-Rose.sketchpalette` with the Sketch Palettes plugin.

## Procreate / anything that takes hex

**Files:** [`ports/design/hex`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/design/hex)

`EDX-Rose.hex` is one hex per line. `swatches.svg` is the picture of the palette.

## Unity (and UdonSharp)

**Files:** [`ports/engines/unity`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/engines/unity)

Drop `EDXRose.cs` into Assets for `EDXRose.Night1`, `EDXRose.Accent`… For UdonSharp, paste the fields from `EDXRose-UdonSharp.txt`.

## Godot 4

**Files:** [`ports/engines/godot`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/engines/godot)

Add `edx_rose.gd` as an autoload called EDXRose, then `EDXRose.accent`.

## Android (XML)

**Files:** [`ports/mobile/android`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/mobile/android)

Copy `colors.xml` to `res/values/`, then `@color/edx_accent`.

## Jetpack Compose

**Files:** [`ports/mobile/compose`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/mobile/compose)

Copy `EdxRose.kt` into your app and use `EdxRose.accent`.

## SwiftUI

**Files:** [`ports/mobile/swiftui`](https://github.com/Edx-X11/E_DX-Rose/tree/main/ports/mobile/swiftui)

Copy `EDXRose.swift` into your app and use `EDXRose.accent`.

Something not working, or a missing app? [Open an issue](https://github.com/Edx-X11/E_DX-Rose/issues).
