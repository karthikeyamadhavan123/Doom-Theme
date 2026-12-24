# Doom Theme 1.0.0 — Colour Report

**Result:** every colour used by a Cinnamon, GTK, GNOME Shell or window-frame rule comes from the palette below, apart from the exceptions in section 3. Normal text meets 4.5:1 on its intended background. The exceptions are listed in section 5.

Every number below was measured on the 1.0.0 files.

## 1. Final palette and responsibilities

| Colour | Hex | Responsibility |
| --- | --- | --- |
| Obsidian | `#101412` | Deepest background: panel, tooltips, OSD |
| Forge | `#151B18` | Entries, sidebars, deepest surfaces |
| Graphite | `#1B2420` | Main background: views, menus |
| Surface | `#242E28` | Windows and cards |
| Charcoal | `#303A33` | Buttons and other secondary surfaces |
| Border | `#46534A` | Borders, separators, neutral button hover |
| Silver | `#AEB7B0` | Secondary text and information |
| Bone | `#E7E9E3` | Primary text |
| Doom Green | `#24513B` | Identity: close button at rest, large green areas |
| Emerald | `#347A55` | Selection, primary buttons, checked controls |
| Light Emerald | `#55A878` | Hover, focus, links, green text, thin indicators |
| Deep Emerald | `#193D2D` | Pressed |
| Antique Gold | `#B69A58` | Branding and royal details |
| Light Gold | `#D0B477` | Warnings, Fastfetch headings |
| Deep Gold | `#8F7540` | Fastfetch rules, darker gold details |
| Muted Crimson | `#C45B5B` | Error outlines, destructive borders, close hover |

Readability variants: Light Crimson `#DC8585`, Deep Crimson `#9E4545`, Crimson Shadow `#7A3535`, Crimson Well `#2E2222`, White `#FFFFFF`. `DESIGN.md` section 2 gives the reason for each.

## 2. Which green goes where

| Shape | Colour | Text on it |
| --- | --- | --- |
| Solid fill: selection, primary buttons, checked boxes | Emerald | White |
| Hovered fill | Light Emerald | Obsidian |
| Pressed fill | Deep Emerald | Bone |
| Large areas: selection-mode header, question bar | Doom Green | Bone |
| Tinted rows | Emerald at 36–60% | Bone |
| Text, focus rings, sliders, progress, links | Light Emerald | — |

## 3. Colours outside the palette

These are left in on purpose:

- **Named colour lists** (`blue_1`, `BLUEBERRY_*` and similar). No rule uses them. They exist so that an application asking for "blue" by name gets blue.
- **GTK 4 contact avatars.** They tell people apart, so they need different hues.
- **GNOME Software's "Work" tile** uses two shades close to Bone for hover and press.
- **Pure black and white** at low opacity, for shadows and highlights.

## 4. Contrast

WCAG ratios. 4.5 is the minimum for normal text, 3.0 for large text and interface marks.

| Pair | Ratio |
| --- | --- |
| Bone on Graphite / Surface / Charcoal | 13.00 / 11.47 / 9.65 |
| Silver on Obsidian / Graphite / Surface | 9.02 / 7.73 / 6.82 |
| 60% Bone on Graphite / Surface | 5.57 / 5.15 |
| Light Emerald text on Graphite / Surface | 5.50 / 4.85 |
| White on Emerald | 5.17 |
| Obsidian on Light Emerald (hover) | 6.42 |
| Bone on Deep Emerald (pressed) | 9.83 |
| Bone on Doom Green (close button, large areas) | 7.41 |
| Bone on 36% Emerald over Forge (menu category) | 9.68 |
| Bone on 43% Emerald over Graphite (list selection) | 8.22 |
| Obsidian on Light Gold (warning bar) | 9.26 |
| Light Gold text on Graphite | 7.94 |
| Light Crimson text on Graphite / Surface / Crimson Well | 5.86 / 5.17 / 5.66 |
| White / Bone on Deep Crimson | 6.19 / 5.06 |
| White on Crimson Shadow | 8.79 |
| White cross on Muted Crimson (close hover, mark) | 4.20 |
| Muted Crimson outline on Surface (mark) | 3.34 |

## 5. Known contrast exceptions

- Disabled text and past calendar events are deliberately below 4.5.
- Light Emerald icons on lightly tinted GNOME Shell buttons reach 4.44. They are icons, so the minimum is 3.0.
- Emerald on Surface is 2.71. This is why no thin element uses Emerald. A checked box still reads clearly because of its white mark.
- Border on Surface is 1.74. Borders are decoration; no state depends on them alone.

## 6. States

| State | GTK 3 and GTK 4 | Cinnamon | GNOME Shell | Metacity, Xfwm |
| --- | --- | --- | --- | --- |
| Primary action | Emerald | Emerald | Emerald | — |
| Hover on primary | Light Emerald | Light Emerald | Light Emerald | Light Emerald (maximize) |
| Pressed primary | Deep Emerald | — | Deep Emerald | Deep Emerald (maximize) |
| Focus | Light Emerald ring | Light Emerald | Light Emerald | — |
| Selection | Emerald or emerald tint | emerald tint | Emerald or emerald tint | — |
| Links | Light Emerald, visited Silver | Light Emerald, hover Bone | Light Emerald, hover Bone | — |
| Success | Light Emerald | — | — | — |
| Warning | Light Gold | Light Gold | Light Gold | — |
| Error | Muted Crimson, Light Crimson text | Light Crimson | Light Crimson | — |
| Destructive | Crimson Well, then Deep Crimson | same | Crimson Well | — |
| Close button | Doom Green, crimson on hover | same | — | same |

## 7. File checks

| Check | Result |
| --- | --- |
| CSS syntax (`tinycss2`, 7 files) | 0 errors, braces balanced |
| GTK 3.24 parser | 1 warning, in a rule inherited from upstream. GTK skips the rule |
| GTK 4.14 parser | 12 warnings, all in the GNOME accent picker rules from upstream. GTK skips them |
| SVG and XML (`xmllint`) | 113 files, 0 failures. All 110 SVG files render |
| PNG files | All present, including hdpi and xhdpi |
| Files referenced from CSS, rc and XML | 0 missing |
| `install.sh` | `bash -n` and ShellCheck clean |

`README.md` lists which components were run and which were only checked as files.
