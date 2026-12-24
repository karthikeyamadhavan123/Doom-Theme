# Changelog

## 1.0.0 (December 2026)

First release of Doom Theme.

### Included

- GTK 2, GTK 3 and GTK 4 styling.
- Cinnamon styling: panel, menu, calendar, notifications, applets, dialogs and OSD.
- GNOME Shell styling and a Plank dock theme.
- Window frames for Metacity/Muffin and Xfwm, with hdpi and xhdpi sizes for Xfwm.
- One set of window button colours everywhere: a Doom Green close button that
  turns crimson on hover, and a maximize button that turns emerald.
- An original crest: the Cinnamon menu icon and the Fastfetch logo.
- An original wallpaper, 2560 x 1440.
- A Fastfetch configuration.
- JetBrains Mono, bundled.
- Yaru-viridian as the icon theme. It is not bundled. The installer applies it
  when it is present on the system.
- Doom-Cursor as the cursor theme, a separate project, applied the same way.
- An installer with backups, and an uninstaller that restores previous settings.

### Known gaps

- `install.sh` stops with an error if the wallpaper file is missing and
  `--no-wallpaper` is not set. The fix is in `wallpaper-guard.patch`, which is
  not applied.
- libadwaita applications ignore the theme unless you install with
  `--libadwaita`.
- GNOME Shell, Plank, GTK 2 and Cinnamon 6.2 and later have not been run.
