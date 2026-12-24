# Doom Theme — Design Principles

**Forged in steel. Cloaked in emerald. Marked in gold.**

This document is the reference for how Doom Theme should look and why. If a contribution and this document disagree, this document wins.

It is split into two kinds of rules:

- **Design identity** — what makes Doom Theme recognisable. Changing it needs maintainer approval.
- **Implementation** — how the identity is built in CSS, SVG and XML. Contributors can improve this freely, as long as the identity survives.

Section 11 draws the line between the two in detail.

---

## 1. Project identity

Doom Theme is a Linux desktop theme inspired by Doctor Doom: metallic silver armour, a deep emerald cloak and Latverian royalty. Medieval craftsmanship, advanced technology.

It should feel:

- Dark, imposing and precise.
- Metallic rather than glossy.
- Elegant rather than decorative.
- Readable and consistent before it is dramatic.
- The same across every component.

Doom Theme is built on `Everforest-Green-Dark` from Everforest-GTK-Theme, modified and extended to carry its own identity. It installs as `Doom-Theme`.

**The goal is not to make everything green.** A desktop covered in green and gold fails this test just as badly as one with no identity at all. The artwork is original: use steel, cloth, stone and heraldry, and never the character, his mask or any official logo.

---

## 2. Core colour palette

These values are the ones actually used in the theme files. They match `preview/design-reference.png` and the tables in `README.md`.

### Foundation: dark metallic neutrals

| Name | Hex | Role |
| --- | --- | --- |
| Obsidian | `#101412` | Deepest background: panel, tooltips, OSD |
| Forge | `#151B18` | Entries, sidebars, deepest surfaces |
| Graphite | `#1B2420` | Main background: views, menus |
| Surface | `#242E28` | Windows and cards |
| Charcoal | `#303A33` | Secondary surfaces: buttons, switch tracks |
| Border | `#46534A` | Borders, separators, neutral button hover |
| Silver | `#AEB7B0` | Secondary text, information, inactive labels |
| Bone | `#E7E9E3` | Primary text |

### Primary accent: emerald armour

| Name | Hex | Role |
| --- | --- | --- |
| Doom Green | `#24513B` | Identity: close button at rest, large green areas |
| Emerald | `#347A55` | Selection, primary buttons, checked controls |
| Light Emerald | `#55A878` | Hover, focus, links, green text, thin indicators |
| Deep Emerald | `#193D2D` | Pressed |

### Secondary accent: Latverian royalty

| Name | Hex | Role |
| --- | --- | --- |
| Antique Gold | `#B69A58` | Branding: panel edge, crest, avatar ring |
| Light Gold | `#D0B477` | Warnings, Fastfetch headings |
| Deep Gold | `#8F7540` | Fastfetch rules, darker gold details |

### Errors

| Name | Hex | Role |
| --- | --- | --- |
| Muted Crimson | `#C45B5B` | Error outlines, destructive borders, close hover |

### Readability variants

These are not extra accents. Each one exists because a palette colour does not reach the contrast in section 10 for one specific job.

| Name | Hex | Why it exists |
| --- | --- | --- |
| Light Crimson | `#DC8585` | Error text. Muted Crimson reaches only 3.34 on Surface |
| Deep Crimson | `#9E4545` | Crimson fills behind text. White on Muted Crimson reaches only 4.20 |
| Crimson Shadow | `#7A3535` | Pressed destructive buttons |
| Crimson Well | `#2E2222` | Resting background of destructive buttons |
| White | `#FFFFFF` | Text on Emerald. Bone reaches only 4.23 there, White reaches 5.17 |

Do not add new values to these tables without maintainer approval. If an interaction state needs a shade that does not exist yet, open an issue rather than inventing one in a pull request.

---

## 3. Colour responsibilities

Each colour has one job. Keeping these jobs separate is what makes the theme readable.

### Neutrals — the foundation

The neutral range does the bulk of the work and must stay visually dominant. It covers desktop and application backgrounds, panels, menus, cards, borders, text and disabled elements.

If you removed every accent colour, the theme should still be a usable, coherent dark desktop.

### Emerald — identity and interaction

Green tells the user what they can act on and what is active. The four greens are not interchangeable:

| Shape | Colour | Text on it |
| --- | --- | --- |
| Solid fill: selected item, primary button, checked box | Emerald | White |
| Hovered fill | Light Emerald | Obsidian |
| Pressed fill | Deep Emerald | Bone |
| Large area: selection-mode header, question bar | Doom Green | Bone |
| Tinted row: menu category, sidebar item | Emerald at 36–43% | Bone |
| Line, ring, slider, progress bar, icon, link, text | Light Emerald | — |

The rule behind the table: **Emerald is for fills, Light Emerald is for anything thin.** Emerald on Surface is only 2.71:1, which is too weak for a focus ring or a link.

### Silver — armour and secondary information

Silver is for secondary text, inactive labels, visited links and neutral indicators. It should never look like an action.

### Antique Gold — royal detail

Gold has two uses: small branding details (the panel edge, the crest, the avatar ring) and warnings or requests for attention. Gold never marks selection or focus. If gold is the first thing you notice on the desktop, there is too much of it.

### Muted Crimson — errors and destruction

Crimson is for error states, destructive actions and the close button **on hover and press**. It is not used for branding. A resting title bar has no red in it.

---

## 4. Design restrictions

### Accent families that must not be introduced

These must never become theme accents:

- Blue
- Cyan, turquoise and teal
- Purple
- Orange
- Bright or neon green
- Any other competing accent family

This applies to theme styling. Two things are **not** covered by it:

1. **Third-party application icons.** Their own colours may stay. A recognisable icon is more useful than a uniform palette. Do not recolour every application icon green or gold.
2. **Application content.** Images, web pages, documents and media inside an application follow the application, not the theme.

Named colour lists inherited from upstream (for example `blue_1`–`blue_5`) exist so that an application asking for "blue" by name gets blue. No theme rule references them. They are compatibility shims, not accents, and should be left alone.

### Visual restrictions

Avoid:

- Glow effects.
- Gradients with no functional purpose. The header bar's step from Surface to Graphite is the one exception: it gives the metal its weight.
- Heavy borders and outlines stacked on each other.
- Decoration that makes a control harder to read.
- Low-contrast text.
- Visual noise generally.

---

## 5. Typography and readability

Doom Theme uses one family, JetBrains Mono, bundled under `fonts/`. Hierarchy is carried by weight and size, not by swapping families.

| Weight | Role |
| --- | --- |
| JetBrains Mono Regular (400) | Interface text, menus, labels, body copy |
| JetBrains Mono Medium (500) | Selected and active labels |
| JetBrains Mono Bold (700) | Title bars, section headings, menu titles, calendar month and current-day label |
| JetBrains Mono (any weight) | Terminals, file sizes, timestamps, clock |

Principles:

- JetBrains Mono Regular is the default. Do not introduce a second family for a single component.
- Use weight and size for hierarchy before you reach for colour. With one family this is the only structural lever, so use it deliberately: one step of weight, or one step of size, not both at once.
- Bold is for chrome, not body text. A monospace bold is heavy and tires the eye over long passages.
- The family is monospaced throughout, so columns of data already line up. Do not reach for a weight change to mark data that alignment alone makes clear.
- Monospace is for data that lines up in columns, not for emphasis.
- Never put text below the readable contrast ratios in section 10 just to get a visual effect.
- Do not hard-code font sizes where the desktop's own font scaling should apply. Users change their interface font size and the theme must survive it.

---

## 6. Interaction states

Every interactive element needs four distinguishable states. Missing or ambiguous states are the most common bug in a theme.

| State | Treatment |
| --- | --- |
| Normal | Neutral surface, neutral text, no accent |
| Hover | A lighter surface with a Silver outline, or Light Emerald where the element is a primary action |
| Focus | A Light Emerald ring. Keyboard focus must always be visible, including on elements reached only by Tab |
| Active / pressed | Deep Emerald, or Crimson Shadow for destructive actions |
| Selected | Emerald |
| Disabled | Reduced contrast neutral. Must read as unavailable, not merely as dim |
| Warning | Light Gold |
| Error | Muted Crimson outline, Light Crimson text |
| Backdrop | The window is unfocused. Accents fade; the layout does not move |

Three rules that are easy to get wrong:

- A state must never be signalled by colour alone where that colour is the only cue. Shape, border or background weight should back it up.
- When a fill changes, check the text on it. Light Emerald needs dark text; every other green needs light text.
- Hover and focus are different things. A mouse hover is not keyboard focus, and styling one must not remove the other.

---

## 7. GTK styling principles

Doom Theme styles GTK 2, GTK 3 and GTK 4.

- **Build on upstream, do not fork it mentally.** Most of the GTK CSS comes from Everforest-GTK-Theme. The project's own rules sit in a clearly marked override block at the end of each stylesheet. Keep new overrides there so the next upstream refresh is possible.
- **Prefer the narrowest selector that works.** A rule that targets every `button` will reach buttons you have never seen.
- **Change colour, not geometry,** unless geometry is the actual problem. Padding and sizing changes ripple through applications in ways that are hard to test.
- **Keep GTK 3 and GTK 4 consistent.** A dialog should not look different depending on which toolkit an application uses.
- **Do not wrap `-gtk-recolor()` in `-gtk-scaled()` in GTK 3.** GTK 3 then ignores the CSS colour and draws the image black.
- **GTK 2 is legacy but still shipped.** It uses the Adwaita and pixmap engines and PNG assets rather than CSS. Changes here need the matching assets regenerated, not just a colour swap.
- **Do not leave parser errors behind.** Run the stylesheet through the GTK parser before submitting.
- Corner radii are square-leaning by design. This is part of the industrial feel, not an accident.

---

## 8. Cinnamon desktop styling

Cinnamon is the primary target and should receive the most attention.

- The panel is Obsidian with a thin Antique Gold edge. It reads as part of the desktop, not as a floating widget.
- Menu and applet selection is an emerald tint with Bone text.
- Notifications use neutral cards. Their icon carries the severity.
- OSD levels (volume, brightness) use Light Emerald. The current date uses Emerald.
- Windows asking for attention use gold, not crimson.
- Dialogs follow the same split as everything else: emerald confirms, crimson destroys.
- Cinnamon class names change between releases. When you add a selector, state which Cinnamon version you checked it against. Do not delete a selector for an older version just because your version does not use it.

---

## 9. Window decorations and controls

Doom Theme ships Metacity/Muffin frames, Xfwm decorations with HiDPI variants, and CSD header bar styling in GTK.

### Current implemented behaviour

| Control | Normal | Hover | Pressed | Unfocused window |
| --- | --- | --- | --- | --- |
| Close | Doom Green plate, Bone cross | Muted Crimson, white cross | Deep Crimson, white cross | Faded Doom Green in Metacity and Xfwm |
| Maximize / restore | Neutral | Light Emerald plate, Obsidian glyph | Deep Emerald plate, Bone glyph | Neutral, faded |
| Minimize | Neutral | Lighter neutral | Neutral | Neutral, faded |

GTK header bars, Metacity/Muffin and Xfwm (normal, hdpi and xhdpi) all follow this table. The exact neutral used for minimize differs slightly between toolkits, because GTK and Metacity draw it as a transparent overlay.

### Remaining work

- Refine the Cinnamon logout button.
- Test on Cinnamon 6.2 and later.

A contributor is welcome to take it on. If you do:

- Change CSD and Metacity together, plus the Xfwm PNG assets and both HiDPI variants. A control that behaves one way in a GTK application and another in a legacy window is worse than one that is consistently neutral.
- Keep close visually distinct from the other two at every state. Position and glyph do most of that work, and the hover split reinforces it.
- Keep the resting title bar quieter than the window content. Crimson appears only when the pointer is on the close button.
- Update the table above and the one before it in the same pull request.

### General rules for decorations

- Borders are thin and neutral. The frame should not compete with the window content.
- Active and inactive windows must be clearly distinguishable.
- No glow, no decorative gradient on frames.
- The button layout in `index.theme` is `close,minimize,maximize:menu`. Changing it is a design decision, not an implementation one.

---

## 10. Accessibility and contrast

Accessibility is part of the design, not a later addition.

Expectations:

- Normal body text should reach a contrast ratio of at least **4.5:1** against its background.
- Large text and non-text interface indicators should reach at least **3:1**.
- Keyboard focus must be visible on every focusable element.
- Disabled elements should be clearly disabled while still being legible enough to read.
- No state should be communicated by hue alone.

Measured ratios for the current palette are recorded in `COLOUR-REPORT.md`. A few examples: Bone on Graphite reaches 13.00, Silver on Graphite 7.73, Light Emerald on Graphite 5.50, White on Emerald 5.17.

If a contribution improves contrast, it is welcome even if it slightly changes a shade — as long as the shade stays inside its own colour family and the change is explained in the pull request.

---

## 11. Design identity versus implementation

This is the distinction that matters most for contributors.

### Design identity — maintainer approval required

These define what Doom Theme *is*:

- The palette values and the readability variants.
- The job each colour has: emerald, silver, gold and crimson.
- The dark metallic neutrals as the foundation.
- The restriction on other accent families.
- The typographic families.
- The overall dark, metallic direction.
- The window control colour scheme.

If you want to change any of these, open a GitHub Issue or Discussion first and explain the problem you are solving. Do not open a pull request that changes them as a side effect of something else.

### Implementation — contribute freely

These are how the identity gets built, and they are open:

- Any CSS, SVG, XML, gtkrc or asset that applies the existing palette.
- Fixing a component that uses the wrong colour for its role.
- Adding missing selectors or missing states.
- Supporting a new desktop version.
- Improving contrast within the existing families.
- Removing dead or unreachable rules.
- Adding icons.
- Styling for an individual application, kept optional and modular.
- Installer, packaging, documentation and screenshots.
- Optional supporting-tool configurations, provided they do not change the core desktop theme identity.
- Fastfetch configuration and terminal customisation that follow the established colour responsibilities.

A good rule of thumb: if your change could be described as *"Doom Theme now does this correctly"*, it is implementation. If it would be described as *"Doom Theme now looks different"*, it is identity.

---

## 12. Application-specific styling

The theme already carries styling for Nautilus, Nemo, gedit, terminal applications and a few browser window types, most of it inherited from upstream.

New application styling is welcome under three conditions:

1. **Optional.** The core theme must look correct without it.
2. **Modular.** Keep it in its own clearly marked block or file so it can be reviewed and removed independently.
3. **Not a dependency.** Styling for a music player must never become something the desktop theme requires.

Follow the same colour responsibilities. An application theme is Doom Theme applied to that application, not a new design.

---

## 13. Icon design direction

Doom Theme does not ship an application and file icon theme. It includes one
original icon: the crest for the Cinnamon menu.

The crest is a gold keep on a split green shield with a steel rim. The same
drawing, in block characters, is the Fastfetch logo. It is original artwork.

Direction for anyone taking it on:

- Graphite, Silver and Bone carry the shapes. Emerald and gold are for accents and identity marks, not fills.
- Folder icons are the highest-value starting point, since they are everywhere in a file manager.
- Symbolic icons should be monochrome and follow the text colour, not the accents.
- **Do not recolour third-party application icons.** An application's icon is how users find it.
- Geometry should be squarer and more technical than rounded and friendly, in line with the rest of the theme.
- Legibility at 16px matters more than detail at 256px.

Start with a proposal in an issue before drawing a full set, so the direction can be agreed early.

---

## 14. Design evolution

Doom Theme is not frozen.

The implementation should keep improving through better component coverage, accessibility work, compatibility fixes, better assets and bug fixes.

The identity should stay stable while the quality of its execution rises.

---

## 15. Guiding principle

**Improve the execution. Preserve the identity.**

Doom Theme should become more complete, more consistent, more accessible and more reliable without losing what makes it recognisably Doom Theme.
