# Doom Theme

**A dark metallic workspace with emerald accents and a little antique gold. Imposing in appearance, quiet in everyday use.**

Doom Theme is a desktop theme for Linux Mint Cinnamon inspired by Doctor Doom: steel armour, a deep green cloak and the royal identity of Latveria.

It is built on the `Everforest-Green-Dark` variant of [Everforest-GTK-Theme](https://github.com/Fausto-Korpsvart/Everforest-GTK-Theme), modified and extended to carry its own identity.

**Installed name:** the theme installs as `Doom-Theme`. That is the name you pick in your theme settings.

**Current version:** 1.0.0

---

## Contents

- [Design philosophy](#design-philosophy)
- [Preview](#preview)
- [Icon theme](#icon-theme)
- [Colour palette](#colour-palette)
- [Typography](#typography)
- [What is implemented](#what-is-implemented)
- [Installation](#installation)
- [Uninstallation](#uninstallation)
- [Manual configuration](#manual-configuration)
- [Project layout](#project-layout)
- [Dependencies](#dependencies)
- [Compatibility and testing](#compatibility-and-testing)
- [Known limitations](#known-limitations)
- [Planned work](#planned-work)
- [Reporting bugs and contributing](#reporting-bugs-and-contributing)
- [Licensing and attribution](#licensing-and-attribution)
- [Disclaimer](#disclaimer)

---

## Design philosophy

Doom Theme uses a deliberately narrow visual system.

- **Dark metallic neutrals** form the foundation and dominate the interface.
- **Emerald green** marks identity and interaction: focus, selection, primary actions and active states.
- **Silver** carries the armour look and secondary information.
- **Antique gold** is a small royal detail: the panel edge, the crest, and warnings.
- **Muted crimson** means an error or a destructive action, and nothing else.

The goal is not to make everything green. It is a consistent visual identity that still respects readability, usability and normal desktop conventions.

[DESIGN.md](DESIGN.md) is the full reference for the design rules.

---

## Preview

### Design reference

![Doom Theme 1.0.0 design reference](preview/design-reference.png)

The palette, a Cinnamon desktop, GTK controls, button states and window controls. The interface panels on the sheet are renders of the shipped theme files.

---

### Cinnamon desktop

Doom Theme running in Cinnamon 6.0.4 on Ubuntu 24.04, in a virtual display. The icons are Yaru-viridian.

![Doom Theme Cinnamon desktop](preview/doom-theme-desktop.png)

### Fastfetch

Doom Theme includes an optional Fastfetch configuration and logo artwork.

The configuration follows the project's visual identity while displaying dynamic system information.

![Doom Theme Fastfetch preview](preview/fastfetch.png)

### Terminal

The terminal has an optional colour configuration and a custom Bash prompt following the Doom Theme palette.

These are manual customisations and are not automatically applied by the theme installer.

![Doom Theme terminal preview](preview/terminal.png)

## Icon theme

Doom Theme uses **Yaru-viridian**, the green variant of Ubuntu's Yaru icons. It is not bundled. On Linux Mint and Ubuntu, install it with:

```bash
sudo apt install yaru-theme-icon
```

Do this before you run the installer. When you let the installer change your desktop settings, it switches your icons to Yaru-viridian, and uninstalling brings back the icons you had. If Yaru-viridian is not installed, the installer leaves your icons alone.

To set it by hand: **Themes → Icons → Yaru-viridian**.

### Cursor

The matching cursor is **Doom-Cursor**, a separate theme. Put its folder in `~/.icons` before you run the installer, and it is applied and restored the same way as the icons. Press `Ctrl+Alt+Esc` afterwards: Cinnamon can keep showing the old cursor until it restarts.

---

## Colour palette

These values are taken from the theme files themselves.

### Foundation: dark metallic neutrals

| Colour   | Hex       | Purpose                                     |
| -------- | --------- | ------------------------------------------- |
| Obsidian | `#101412` | Deepest background: panel, tooltips, OSD    |
| Forge    | `#151B18` | Entries, sidebars, deepest surfaces         |
| Graphite | `#1B2420` | Main background: views, menus               |
| Surface  | `#242E28` | Windows and cards                           |
| Charcoal | `#303A33` | Secondary surfaces: buttons                 |
| Border   | `#46534A` | Borders, separators, neutral button hover   |
| Silver   | `#AEB7B0` | Secondary text and information              |
| Bone     | `#E7E9E3` | Primary text                                |

### Primary accent: emerald armour

| Colour        | Hex       | Purpose                                                    |
| ------------- | --------- | ---------------------------------------------------------- |
| Doom Green    | `#24513B` | Identity: close button at rest, large green areas          |
| Emerald       | `#347A55` | Selection, primary buttons, checked controls               |
| Light Emerald | `#55A878` | Hover, focus rings, links, green text, sliders, progress   |
| Deep Emerald  | `#193D2D` | Pressed states                                             |

### Secondary accent: Latverian royalty

| Colour       | Hex       | Purpose                                   |
| ------------ | --------- | ----------------------------------------- |
| Antique Gold | `#B69A58` | Panel edge, crest, user avatar ring       |
| Light Gold   | `#D0B477` | Warnings, Fastfetch headings              |
| Deep Gold    | `#8F7540` | Fastfetch rules, darker gold details      |

### Errors

| Colour        | Hex       | Purpose                                          |
| ------------- | --------- | ------------------------------------------------ |
| Muted Crimson | `#C45B5B` | Error outlines, destructive borders, close hover |

### Readability variants

Muted Crimson and Bone do not reach 4.5:1 in every place text is needed. These shades exist only to fix that. They are not extra accents.

| Colour          | Hex       | Use                                                    |
| --------------- | --------- | ------------------------------------------------------ |
| Light Crimson   | `#DC8585` | Error text on dark backgrounds                         |
| Deep Crimson    | `#9E4545` | Crimson fills that hold text; close pressed            |
| Crimson Shadow  | `#7A3535` | Pressed destructive buttons                            |
| Crimson Well    | `#2E2222` | Resting background of destructive buttons              |
| White           | `#FFFFFF` | Text and marks on solid Emerald and crimson fills      |

[COLOUR-REPORT.md](COLOUR-REPORT.md) records the colour audit and the measured contrast ratios.

---

## Typography

The theme references a single font family, JetBrains Mono, bundled under `fonts/`. Hierarchy comes from weight and size rather than from a second or third family.

| Weight                 | Used for                                                   |
| ---------------------- | ---------------------------------------------------------- |
| JetBrains Mono Regular | General interface text, menus, labels, body copy           |
| JetBrains Mono Medium  | Selected and active labels                                 |
| JetBrains Mono Bold    | Title bars, headings, calendar month and current-day label |

When you let the installer change your desktop settings, it sets the interface font to JetBrains Mono 14, the title bar font to JetBrains Mono Bold 14, and the monospace font to JetBrains Mono 14. You can change these afterwards without breaking the theme.

---

## What is implemented

- GTK 2, GTK 3 and GTK 4 styling.
- Cinnamon desktop styling: panel, menu, notifications, OSD, applets.
- GNOME Shell styling.
- Metacity/Muffin window decorations, in three frame variants.
- An original crest icon for the Cinnamon menu.
- Matching close, maximize and minimize states in GTK, Metacity/Muffin and Xfwm.
- Xfwm window decorations, with HiDPI and extra-HiDPI variants.
- A Plank dock theme.
- Bundled JetBrains Mono font.
- An installer and uninstaller with backups.
- A matching wallpaper.

Not every component has been tested on a running desktop. See [Compatibility and testing](#compatibility-and-testing) for the honest status of each.

---

## Installation

### Requirements

- A Linux desktop that can use GTK themes.
- A terminal.
- Bash.
- For GTK 2 applications: the Adwaita and pixmap GTK 2 engines. On Debian and Mint these come from `gnome-themes-extra` and `gtk2-engines-pixbuf`. Without them, GTK 2 applications fall back to a default look. GTK 3, GTK 4 and Cinnamon do not need these.

No root access is needed. Everything is installed under your home directory.

### Method 1 — download a ZIP

1. Download the repository as a ZIP from GitHub.
2. Extract it.
3. Open a terminal in the extracted folder.
4. Run:

```bash
chmod +x install.sh
./install.sh
```

### Method 2 — clone the repository

```bash
git clone https://github.com/karthikeyamadhavan123/Doom-Theme.git
cd Doom-Theme
chmod +x install.sh
./install.sh
```

### What the installer does

1. Copies `Doom-Theme`, `Doom-Theme-hdpi` and `Doom-Theme-xhdpi` into `~/.themes`.
2. Installs the bundled fonts into `~/.local/share/fonts/DoomTheme`.
3. Copies the wallpaper into `~/Pictures/Doom-Theme`.
4. Asks before changing any desktop setting.

If you say no to step 4, the files are still installed but your current settings are left alone. You can then apply the theme yourself from your desktop's appearance settings.

Nothing is deleted. Anything that would be replaced is first moved into a timestamped backup folder.

### Installer options

| Option           | Description                                                    |
| ---------------- | -------------------------------------------------------------- |
| `--apply`        | Apply the theme, fonts and wallpaper without asking.           |
| `--no-apply`     | Copy files only; never change desktop settings.                |
| `--no-fonts`     | Skip font installation and font settings.                      |
| `--no-wallpaper` | Skip wallpaper installation and settings.                      |
| `--libadwaita`   | Also apply GTK 4 styling through `~/.config/gtk-4.0`.          |
| `--uninstall`    | Uninstall the theme and optionally restore previous settings. |
| `--yes`, `-y`    | Answer yes to questions. Same as `--apply` when installing.    |
| `-h`, `--help`   | Show the built-in help.                                        |

**Note on `--libadwaita`:** this writes into `~/.config/gtk-4.0`, which affects every GTK 4 and libadwaita application, not just one. Existing files there are backed up first.

---

## Uninstallation

Run this from the project folder:

```bash
./install.sh --uninstall
```

The uninstaller:

- Asks whether to restore your previous desktop settings.
- Moves installed files into the backup folder instead of deleting them.
- Restores files that were backed up before installation.

Backups live under:

```text
~/.local/share/doom-theme/
```

To restore only your previous desktop settings:

```bash
bash ~/.local/share/doom-theme/restore-settings.sh
```

Once you are sure you no longer need them, you can delete the backup folder yourself.

---

## Manual configuration

Some touches are controlled by the desktop, not by the theme.

### Cinnamon menu button

Right-click the Menu button, choose Configure, open the Panel section and set its text to `MENU`.

### Cinnamon menu icon

Right-click the Menu button, choose Configure, turn on the custom icon and pick:

```text
~/.themes/Doom-Theme/metacity-1/assets/icons/menu.svg
```

### Cinnamon clock

Right-click the clock, choose Configure, enable a custom date format and use something like:

```text
%a %b %e  %H:%M:%S
```

### GNOME Shell

Enable the User Themes extension before the GNOME Shell theme can be applied.

### Fastfetch

The repository includes a Fastfetch configuration under `fastfetch/`.

It contains:

- `config.jsonc` — Doom Theme Fastfetch configuration.
- `logo.txt` — the crest, drawn in block characters.

Install Fastfetch separately (its icons need a Nerd Font), then copy the supplied configuration and logo into the appropriate Fastfetch configuration directory.

The configuration is optional and does not affect the desktop theme installation.

### Terminal and Bash

Terminal colours and the Bash prompt are optional manual customisations.

The intended colour assignments are:

| Element            | Colour                 |
| ------------------ | ---------------------- |
| Background         | Graphite `#1B2420`     |
| Default foreground | Bone `#E7E9E3`         |
| Username           | Light Gold `#D0B477`   |
| Hostname           | Silver `#AEB7B0`       |
| Working directory  | Light Emerald `#55A878` |
| Prompt symbol      | Antique Gold `#B69A58` |

Configure the terminal background and foreground through your terminal emulator's profile settings.

For the prompt, add this line to the end of `~/.bashrc`:

```bash
PS1='\[\033[38;2;208;180;119m\]\u\[\033[38;2;174;183;176m\]@\h\[\033[0m\]:\[\033[38;2;85;168;120m\]\w\[\033[38;2;182;154;88m\]\$\[\033[0m\] '
```

Then reload with `source ~/.bashrc`, or open a new terminal.

That gives a gold username, silver `@hostname`, green working directory and a
gold prompt symbol, matching the table above. It uses 24-bit colour
escapes, so the exact hex values come through on any terminal with truecolor
support. Mint's default terminal has it.

To go back to the Mint default, remove the line, or replace it with:

```bash
PS1='\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
```

These changes are not installed or modified by the theme installer.

---

## Project layout

| Path                | Contents                                                                      |
| ------------------- | ----------------------------------------------------------------------------- |
| `Doom-Theme/`       | Main theme: GTK 2, GTK 3, GTK 4, Cinnamon, GNOME Shell, Metacity, Xfwm, Plank |
| `Doom-Theme-hdpi/`  | HiDPI Xfwm window decorations                                                 |
| `Doom-Theme-xhdpi/` | Extra-HiDPI Xfwm window decorations                                           |
| `fonts/`            | Bundled JetBrains Mono font and its licence                                   |
| `preview/`          | Screenshots and the design reference sheet                                    |
| `install.sh`        | Installer and uninstaller                                                     |
| `fastfetch/`        | Fastfetch configuration and crest logo                                        |
| `wallpaper/`        | The matching wallpaper                                                        |

---

## Dependencies

### Bundled

JetBrains Mono, under the SIL Open Font License 1.1, and the wallpaper.

### The wallpaper

`wallpaper/doom-theme-wallpaper.png` is original artwork at 2560 x 1440: a castle above a misty valley, with armour plate and a green cloak in the foreground. It contains no names, logos or characters.

The theme does not need the wallpaper. If you do not want it, run the installer with `--no-wallpaper`. If you delete the file, use that option too: the installer stops with an error when the file is missing and the option is not set. `wallpaper-guard.patch` in the project root changes that to a silent skip; it is not applied by default.

### Referenced but not bundled

`Doom-Theme/index.theme` points at two themes that Doom Theme does **not** ship:

| Theme                | Type         |
| -------------------- | ------------ |
| `Yaru-viridian`      | Icon theme   |
| `Doom-Cursor`        | Cursor theme |

Install these separately if you want the exact icon and pointer appearance. Without them your desktop falls back to whatever icon and cursor themes you already have. Everything else still works.

Doom Theme does not provide an application and file icon theme. It includes
one original icon, the crest for the Cinnamon menu, and relies on an external
icon theme for everything else.

See [CONTRIBUTING.md](CONTRIBUTING.md)

---

## Compatibility and testing

Doom Theme primarily targets Linux Mint Cinnamon.

The table below separates what has been _checked in the files_ from what has been _tested on a running desktop_. Please do not read a checked entry as a tested one.

| Component               | Status in 1.0.0                                                                                                          |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Cinnamon 6.0.4          | Run in a virtual display: panel, menu, calendar, notifications, OSD, alt-tab, dialogs, window buttons                    |
| Cinnamon 6.2 to 6.4     | Selectors included, not run                                                                                                |
| Cinnamon 6.6+           | `.appmenu-*` rules included, not run                                                                                     |
| Linux Mint itself       | Not run. The Cinnamon test used Ubuntu 24.04                                                                             |
| GTK 3.24                | Rendered at 1x and 2x scale; one harmless parser warning                                                                |
| GTK 4.14                | Rendered; 12 harmless parser warnings                                                                                    |
| GTK 2                   | Assets checked by eye, not run in an application                                                                         |
| Xfwm 4.18               | Run at normal and xhdpi sizes; hdpi assets checked by eye                                                                |
| Metacity 3.52           | Frame theme loaded and drawn                                                                                             |
| GNOME Shell, Plank      | Syntax and colours checked, not run                                                                                      |
| Installer               | Install, reinstall, `--libadwaita`, uninstall and restore run as a normal user; ShellCheck clean                |

If you run Doom Theme on a desktop that is not listed as tested, a compatibility report is a genuinely useful contribution. See [CONTRIBUTING.md](CONTRIBUTING.md).

---

## Known limitations

- GTK cannot force every window title into uppercase, so title case varies by application.
- Some Cinnamon window-button settings are controlled by Cinnamon, not by the theme.
- Some CSS properties inherited from upstream are ignored by particular desktop versions.
- GTK 4 and libadwaita applications do not follow third-party themes consistently.
- A matching application and file icon theme is not yet available; an external icon theme is still required.
- Several components still need runtime testing across different desktop environments and versions.

Fixes and detailed notes are in [CHANGELOG.md](CHANGELOG.md).

---

### Flatpak Application Support

Flatpak applications run in a sandbox and may not automatically have access to user-installed GTK themes.

To apply Doom Theme to Flatpak applications:

1. Install and open [Flatseal](https://flathub.org/apps/com.github.tchx84.Flatseal).
2. Select the application you want to customise, or **All Applications**.
3. Under **Filesystem → Other files**, add:

   `~/.themes:ro`

4. Under **Environment → Variables**, add:

   `GTK_THEME=Doom-Theme`

5. Restart the affected application.

> **Note:** Some applications, particularly those using libadwaita, may not
> support complete GTK theme customisation. Appearance can vary between
> applications.

## Planned work

These are intentions, not promises, and not yet implemented:

- A matching application and file icon set.
- Additional Cinnamon menu and applet refinements.
- Runtime testing across more Cinnamon, GNOME and Xfce versions.
- Optional, modular styling for individual applications.
- Further accessibility and contrast work.
- Improvements to the installation and uninstallation process.

---

## Reporting bugs and contributing

Bug reports, compatibility reports, screenshots and code are all welcome.

**To report a bug**, open a GitHub Issue and include your distribution and version, your desktop environment and version, the affected component, what you expected, what happened, and a screenshot if the problem is visual.

**To contribute**, read these first:

- [DESIGN.md](DESIGN.md) — the visual identity and the rules that protect it.
- [CONTRIBUTING.md](CONTRIBUTING.md) — areas open for contribution and the pull request workflow.

Contributions are not limited to bug fixes. Icons, GTK styling, Cinnamon components, window decorations, optional application themes, accessibility and documentation are all open.

**Improve the execution. Preserve the identity.**

---

## Licensing and attribution

Doom Theme is a modified version of Everforest-GTK-Theme (`Everforest-Green-Dark`) by Fausto-Korpsvart, which is licensed under the GNU General Public License version 3.

The root [LICENSE](LICENSE) is the full GPL-3.0 text. It covers the theme files derived from that upstream work, and it also covers the project's own original files — the installer, the documentation, the preview images and the wallpaper — which are released under **GPL-3.0** by choice.

It does **not** automatically cover every file in this repository. Some components keep their own licences:

- `Doom-Theme/gnome-shell/gnome-shell.css` carries a GNU LGPL 2.1 header from GNOME Shell.
- The bundled fonts are under the SIL Open Font License 1.1, with their licence files in `fonts/`.

[CREDITS.md](CREDITS.md) lists every component, its origin and its licence, and marks the items that still need the maintainer to confirm their status.

Please read those notices before you redistribute this theme or any part of it.

---

## Disclaimer

Doom Theme is an independent, community-driven fan project inspired by the visual style of Doctor Doom. It contains no official artwork.

It is not affiliated with, endorsed by or sponsored by Marvel, Disney, Linux Mint, the Linux Mint team, or the authors of the upstream theme. "Doctor Doom", "Latveria", "Marvel" and "Linux Mint" belong to their respective owners.
