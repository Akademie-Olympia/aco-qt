# Qt configuration (qt6ct)

Makes Qt and KDE apps, above all the file manager Dolphin, look like the rest of the ACO desktop: the palette comes
from [aco-theme](https://github.com/Akademie-Olympia/aco-theme) (profile, light/dark, accent), Breeze draws the
widgets, Breeze icons are recoloured to the palette, and the fonts are the ACO ones.

- `~/.config/qt6ct/qt6ct.conf` – style, icons, fonts and the path to the rendered palette.
- `aco-theme/colors.conf.tpl` – the Qt palette, rendered to `~/.config/aco/theme/qt6ct/colors.conf`.
- `aco-theme/kdeglobals.tpl` and `aco-theme/color-schemes/ACO.colors.tpl` – the KDE colour scheme "ACO". KDE apps
  outside Plasma apply a colour scheme of their own (Breeze, if none is set), so it has to exist as a file. Both are
  rendered to `~/.config/aco/theme/qt6ct/`, together with defaults for Dolphin and Ark (`dolphinrc`, `arkrc`:
  `[UiSettings] ColorScheme=ACO`, the place where these apps look); aco-hypr adds that folder to `XDG_CONFIG_DIRS` and `XDG_DATA_DIRS`, so
  it acts as a system default and your own `~/.config/kdeglobals` still wins.

aco-hypr sets `QT_QPA_PLATFORMTHEME=qt6ct` and the two `XDG_*_DIRS` entries for the session. Open apps pick up a new palette when they are restarted.
Adjust fonts or icons with `qt6ct` (it writes this file) or by editing it.

Package: `aco-arch-dotfiles-qt6ct`. Dependencies: qt6ct, breeze, breeze-icons, aco-theme.
Details: [PACKAGING.md](PACKAGING.md). [MIT licence](LICENSE).
