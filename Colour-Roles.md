# Colour Roles

Ports don't pick colours one by one: they use these roles, so the palette reads the same in a terminal, an editor and a web page. Use the roles in your own designs too.

| Role | Colour | Hex | Contrast on background | CSS variable |
|---|---|---|---|---|
| `background` | `night1` | <img src="https://img.shields.io/badge/-160c12-160c12?style=flat-square" alt="#160c12" height="16"> `#160c12` | 1.00:1 | `var(--edx-background)` |
| `surface` | `night2` | <img src="https://img.shields.io/badge/-24131b-24131b?style=flat-square" alt="#24131b" height="16"> `#24131b` | 1.08:1 | `var(--edx-surface)` |
| `raised` | `night3` | <img src="https://img.shields.io/badge/-331a26-331a26?style=flat-square" alt="#331a26" height="16"> `#331a26` | 1.20:1 | `var(--edx-raised)` |
| `frame` | `night0` | <img src="https://img.shields.io/badge/-0f080c-0f080c?style=flat-square" alt="#0f080c" height="16"> `#0f080c` | 1.03:1 | `var(--edx-frame)` |
| `border` | `night4` | <img src="https://img.shields.io/badge/-4a2735-4a2735?style=flat-square" alt="#4a2735" height="16"> `#4a2735` | 1.49:1 | `var(--edx-border)` |
| `text` | `petal2` | <img src="https://img.shields.io/badge/-f1dfe3-f1dfe3?style=flat-square" alt="#f1dfe3" height="16"> `#f1dfe3` | 14.98:1 | `var(--edx-text)` |
| `textMuted` | `petal1` | <img src="https://img.shields.io/badge/-b9a0a7-b9a0a7?style=flat-square" alt="#b9a0a7" height="16"> `#b9a0a7` | 7.90:1 | `var(--edx-text-muted)` |
| `textFaint` | `petal0` | <img src="https://img.shields.io/badge/-9e8c99-9e8c99?style=flat-square" alt="#9e8c99" height="16"> `#9e8c99` | 6.08:1 | `var(--edx-text-faint)` |
| `textBright` | `petal3` | <img src="https://img.shields.io/badge/-fff4f6-fff4f6?style=flat-square" alt="#fff4f6" height="16"> `#fff4f6` | 17.82:1 | `var(--edx-text-bright)` |
| `accent` | `bloom1` | <img src="https://img.shields.io/badge/-e7a3ad-e7a3ad?style=flat-square" alt="#e7a3ad" height="16"> `#e7a3ad` | 9.35:1 | `var(--edx-accent)` |
| `accentStrong` | `bloom0` | <img src="https://img.shields.io/badge/-c46b78-c46b78?style=flat-square" alt="#c46b78" height="16"> `#c46b78` | 5.22:1 | `var(--edx-accent-strong)` |
| `link` | `bloom2` | <img src="https://img.shields.io/badge/-f3c1c9-f3c1c9?style=flat-square" alt="#f3c1c9" height="16"> `#f3c1c9` | 12.13:1 | `var(--edx-link)` |
| `error` | `red` | <img src="https://img.shields.io/badge/-ec7a98-ec7a98?style=flat-square" alt="#ec7a98" height="16"> `#ec7a98` | 7.12:1 | `var(--edx-error)` |
| `danger` | `storm` | <img src="https://img.shields.io/badge/-c45478-c45478?style=flat-square" alt="#c45478" height="16"> `#c45478` | 4.46:1 | `var(--edx-danger)` |
| `warning` | `amber` | <img src="https://img.shields.io/badge/-f0a359-f0a359?style=flat-square" alt="#f0a359" height="16"> `#f0a359` | 9.21:1 | `var(--edx-warning)` |
| `success` | `green` | <img src="https://img.shields.io/badge/-8fd6a5-8fd6a5?style=flat-square" alt="#8fd6a5" height="16"> `#8fd6a5` | 11.26:1 | `var(--edx-success)` |
| `info` | `blue` | <img src="https://img.shields.io/badge/-6694d9-6694d9?style=flat-square" alt="#6694d9" height="16"> `#6694d9` | 6.21:1 | `var(--edx-info)` |
| `cursor` | `bloom1` | <img src="https://img.shields.io/badge/-e7a3ad-e7a3ad?style=flat-square" alt="#e7a3ad" height="16"> `#e7a3ad` | 9.35:1 | `var(--edx-cursor)` |
| `selection` | `night3` | <img src="https://img.shields.io/badge/-331a26-331a26?style=flat-square" alt="#331a26" height="16"> `#331a26` | 1.20:1 | `var(--edx-selection)` |
| `selectionText` | `petal3` | <img src="https://img.shields.io/badge/-fff4f6-fff4f6?style=flat-square" alt="#fff4f6" height="16"> `#fff4f6` | 17.82:1 | `var(--edx-selection-text)` |

## The layers

1. **Frame** (`night0`): title bars, gutters, the outermost edge.
2. **Background** (`night1`): the page or editor.
3. **Surface** (`night2`): cards, sidebars, panels.
4. **Raised** (`night3`): hover, the selected row, the active line.
5. **Border** (`night4`): lines between things, never text.
