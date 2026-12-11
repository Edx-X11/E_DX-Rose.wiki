# Using It in Your Own UI

## The quickest way: CSS variables

```css
@import url("https://edx-x11.github.io/E_DX-Rose/edx-rose.css");

body   { background: var(--edx-background); color: var(--edx-text); }
.card  { background: var(--edx-surface); border: 1px solid var(--edx-border); border-top: 3px solid var(--edx-accent); }
.muted { color: var(--edx-text-muted); }
a      { color: var(--edx-link); }
button { background: var(--edx-accent-strong); color: var(--edx-text-bright); }
.error { color: var(--edx-error); }
```

Every colour also has a variable by id: `var(--edx-night2)`, `var(--edx-bloom1)`, `var(--edx-sky)`.

## Other formats

- **Tailwind CSS:** classes like `bg-edx-night1 text-edx-text border-edx-border` (see [Design and web](Design-and-web)).
- **Sass / Less / JSON / design tokens:** same names, same values.
- **Unity, Godot, Android, Compose, SwiftUI:** a colour class you drop into the project.

## Rules that make it look like E_DX Rose

- Step backgrounds up from `night0` to `night3`; keep `night4` for borders.
- Body text `petal2`, secondary `petal1`, hints `petal0`. `petal3` for headings and text on pink buttons.
- `bloom1` is the accent: links, focus, the active tab. `bloom0` fills buttons. `bloom2` for hover.
- Weather colours mean something: `red` errors, `amber` warnings, `green` success, `blue`/`sky` information. Use `cyan` and `lilac` for code and charts.
- A thin `bloom1` bar along the top of a card is the E_DX signature (the panel and the weather apps both use it).
