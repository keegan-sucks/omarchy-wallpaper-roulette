# Wallpaper Roulette

Wallpaper Roulette picks a random wallpaper on a timer and switches [Omarchy](https://omarchy.org) to the theme named by its folder.

Choose a folder organized by theme, or leave it blank to use the built-in wallpapers from all installed themes.

![preview](preview.png)

## How the theme matching works

Use the installed theme names as folder names.

```
~/.config/omarchy/backgrounds/
├── tokyo-night/
│   ├── spacePiano.png
│   └── skullIsland.png
├── everforest/
│   └── foggyWoods.png
└── catppuccin/
    └── catGirl.png
```

For example, `spacePiano.png` selects the `tokyo-night` theme. If the folder name doesn't match an installed theme, the wallpaper changes and the current theme stays in place. Omarchy's background switcher also picks up files in this layout.

## Install

```bash
omarchy plugin add https://github.com/keegan-sucks/omarchy-wallpaper-roulette --enable
```

Then place the icon in the bar (Omarchy menu → Bar → add widget) if it isn't
already, and open its settings to choose your wallpaper folder.

## Settings

| Setting | Default | Meaning |
|---|---|---|
| **Wallpaper directory** | *(empty)* | Folder laid out as `<dir>/<theme-slug>/image`. Empty = the built-in Omarchy wallpapers. |
| **Rotate every (minutes)** | `30` | How often to switch wallpaper. |
| **Auto-rotate** | `on` | Rotate on the timer. Off = change only on click or from the picker. |
| **Match theme to wallpaper** | `on` | Switch the Omarchy theme to the wallpaper's folder name. |
| **Notify on change** | `off` | Desktop notification on each rotation. |
| **Bar glyph** | `󰋫` | Nerd Font glyph shown in the bar. |

## Controls

- **Left-click** the bar icon: shuffle to a new wallpaper now.
- **Right-click**: open the wallpaper picker.
- From a script or keybinding:
  ```bash
  omarchy-shell -q io.github.keegan-sucks.wallpaper-roulette next     # shuffle now
  omarchy-shell -q io.github.keegan-sucks.wallpaper-roulette pick     # open the picker
  omarchy-shell -q io.github.keegan-sucks.wallpaper-roulette toggle   # pause/resume auto-rotate
  ```

## The wallpaper picker

Right-clicking the icon opens the stock Omarchy image carousel (the one behind
`omarchy-theme-bg-switcher` and the theme switcher), filled with **every
wallpaper the roulette can land on** across all of your theme folders, grouped
by theme. The current wallpaper is pre-selected.

- **←/→** or **Tab** move through the carousel, **Enter** or a click on the
  large preview applies, **Esc** dismisses.
- Each wallpaper is labelled `<Theme> <Name>`; just start typing to filter, so
  typing `tokyo` shows only the Tokyo Night wallpapers.
- Picking a wallpaper applies its theme (when *Match theme to wallpaper* is on)
  exactly as an automatic rotation would, and resets the rotation timer.

The picker is fed through symlinks named `<theme>--<file>` under
`~/.cache/omarchy/wallpaper-roulette/picker/`, which is what lets it show the
theme in the label and keep two themes' identically named wallpapers apart.
That folder and the thumbnails are refreshed in the background when the bar
loads, so the picker opens instantly.

## Rotate from the command line

The plugin is a thin wrapper around `scripts/rotate.sh` and `scripts/pick.sh`,
which work on their own:

```bash
scripts/rotate.sh --dir ~/.config/omarchy/backgrounds --apply-theme 1
scripts/rotate.sh --dry-run          # show what it would pick, change nothing
scripts/rotate.sh --list             # print every candidate as "theme<TAB>path"
scripts/rotate.sh --set ~/Pictures/wall.png --theme nord   # apply one wallpaper
scripts/pick.sh --dir ~/.config/omarchy/backgrounds        # open the picker
```

## Dependencies

Omarchy (uses `omarchy-theme-set` and `omarchy-theme-bg-set`, which ship with
it). No other external dependencies.

## Remove

```bash
omarchy plugin remove io.github.keegan-sucks.wallpaper-roulette
```

## License

MIT — see [LICENSE](LICENSE).
