# Niku Repository Map

Quick navigation guide for the Niku Niri dotfiles repository (Arch Linux / Wayland).

## Overview

Niku is a modular [Niri](https://github.com/niri-wm/niri) desktop configuration ("rice") with coordinated dynamic theming. Wallpapers drive a Material You–style color generator (Python template processor + Matugen-style `config.toml` and templates) that writes color files consumed across desktop apps and reloads them via post-hooks.

## Top-Level Structure

- `install.sh` — Interactive Bash installer entry point.
- `lib/vars.sh` — Shared installer constants (paths, repo URL, `AUR_HELPER="yay"`, backup/log paths).
- `lib/functions.sh` — Installer helper functions (logging/UI, package checks, backup, symlink/copy, fonts, wallpapers).
- `packages/pkglist.txt` — Package list installed via `yay`.
- `config/` — Application configs intended to be symlinked or copied into `~/.config/`.
- `fonts/` — Bundled font files installed to `~/.local/share/fonts/niku`.
- `assets/` — Project logo and showcase screenshots (`assets/showcase/`).
- `README.md` — User-facing documentation, install guide, and keybinds.
- `AGENTS.md` — Development rules and safety guidelines.
- `install.log` — Runtime installer log (present in repo root).

## `config/` Breakdown

- `config/niri/` — Compositor config (`config.kdl`, symlinked to `presets/config-keybind.kdl`), keybinds (`modules/keybinds.kdl`), presets (`presets/config-keybind.kdl`, `presets/config-no-bind.kdl`), `.keybind` marker, and generated `colors/niri-colors.kdl`.
- `config/waybar/` — Bar config/styles (`config.jsonc` and `style.css` symlinked to the active theme under `themes/`), `.current_theme` state, themes (`default`, `minimal`, `minimal-2`, `minimal-3`, `stars`, `xtend`), and generated `colors/colors.css`.
- `config/rofi/` — Launcher config (`config.rasi` points to active theme via `@theme`), themes (`default.rasi`, `minimal.rasi`, `xtend.rasi`), menu applets (`applets/*.rasi`), JSON data (`scripts/cheatsheet.json`, `scripts/color-scheme-options.json`), wallpaper thumbs (`images/`), and generated `colors.rasi`.
- `config/niku/` — Core automation and theming:
  - `Color-Generator/matugen/config.toml` — Defines template input/output mappings and `post_hook` reload commands.
  - `Color-Generator/matugen/templates/` — Source templates for Niri, Waybar, Rofi, Kitty, Btop, Cava, GTK 3/4, Yazi, Hyprlock, OBS, Zathura, etc. (`scripts/spice.sh` helper also here).
  - `Color-Generator/Script/template-processor.py` — Python CLI that extracts colors from a wallpaper image (or JSON) and renders templates defined in `config.toml`, using modules under `Script/lib/`. Also includes `gtk-refresh.py`.
  - `scripts/bash/` — Desktop workflow scripts invoked by Niri keybinds and Rofi applets (see below).
  - `scripts/python/music.py` — Music utility script.
  - `configs/hypr/` — Hyprlock config, scripts, and generated `colors/hyprlock-color.conf`.
- `config/swaync/` — Notification center (`config.json`, `style.css` importing `~/.config/waybar/colors/colors.css`).
- `config/swaylock/` — Screen lock config (`config`).
- `config/wlogout/` — Power menu (`layout`, `style.css`, `icons/`, `wallust/colors-wlogout.css`).
- `config/kitty/` — Terminal config (`kitty.conf` includes `./colors.conf`).
- `config/fish/` — Shell config (`config.fish`, `conf.d/`, `fish_variables`).
- `config/btop/` — System monitor (`btop.conf` selects `themes/btop-colors.theme`).
- `config/cava/` — Audio visualizer (`themes/`, GLSL `shaders/`).
- `config/fastfetch/` — System info (`config.jsonc`, `ascii.txt`, `logo.txt`).
- `config/gtk-3.0/`, `config/gtk-4.0/` — GTK appearance (`settings.ini`, `gtk.css`, assets/bookmarks).
- `config/yazi/` — File manager (`yazi.toml`, `keymap.toml`, `theme.toml`, `package.toml`, `init.lua`, `plugins/`).
- `config/nwg-look/` — GTK settings tool config (`config`).
- `config/spicetify/` — Spicetify config (`config-xpui.ini`), custom apps, extensions, and themes (`Themes/niku`, `Themes/marketplace`).
- `config/nvim/` — Empty directory in the current checkout.

## Key Scripts (`config/niku/scripts/bash/`)

- `wall_selector.sh` — Rofi picker over `~/Pictures/Wallpapers`; updates `~/.local/share/bg`, applies wallpaper via `awww img`, then calls `matugen.sh`.
- `matugen.sh` — Runs `template-processor.py` with `~/.local/share/bg` and `Color-Generator/matugen/config.toml`, resets GTK theme to `adw-gtk3`, generates blurred/resized Rofi images via ImageMagick, and sends a notification. Reads scheme/mode from `Color-Generator/command/current_command/{scheme,mode}/` (defaults to `tonal-spot` / `dark` if empty).
- `color-scheme-options.sh` — Rofi menu backed by `config/rofi/scripts/color-scheme-options.json` to switch scheme/mode and re-run `matugen.sh`.
- `toggle-color-mode.sh` — Toggles dark/light mode and re-runs `matugen.sh`.
- `waybar-theme-rofi.sh` — Rofi switcher that symlinks `config/waybar/{config.jsonc,style.css}` to a theme in `themes/`, updates `.current_theme`, and restarts Waybar.
- `rofi-theme-switcher.sh` — Rofi switcher that rewrites the `@theme` line in `config/rofi/config.rasi`.
- `toggle-keybind.sh` — Swaps `config/niri/config.kdl` symlink between `presets/config-keybind.kdl` and `presets/config-no-bind.kdl`, tracked by `.keybind` / `.no-keybind`.
- `refresh.sh` — Restarts `waybar`, `rofi`, and `swaync`.
- `toggle_waybar.sh`, `wlogout.sh`, `hyprlock.sh`, `clip.sh`, `emoji.sh`, `key.sh`, `syslauncher.sh`, `volume.sh`, `network.sh`, `media.sh`, `caffeine_*.sh`, `music/*.sh` — Utility/applet scripts bound in Niri.

## Installer Flow

`install.sh` loads `lib/vars.sh` and `lib/functions.sh`, tees output to `install.log`, checks GitHub for the latest commit (`check_repo_updates`), and presents a menu:

1. **Full Install (`full_install`)**: `ensure_git` → `ensure_aur_helper` (`yay`) → `install_packages` → `link_configs` → `install_fonts` → `install_wallpapers`.
2. **Install Packages (`install_packages`)**: Parses `packages/pkglist.txt`, skips packages already present (`pacman -Qi`), installs missing ones via `yay -S --needed --noconfirm`.
3. **Link Config Files (`link_configs`)**: For each entry in `config/*`, backs up existing `~/.config/<name>` to `~/.config.backup/<YYYY-MM-DD>/<name>`, then symlinks `~/.config/<name>` → `config/<name>`.
4. **Copy Config Files (`copy_configs`)**: Same backup flow, then recursively copies `config/<name>` to `~/.config/<name>`.
5. **Exit**.

## Component Relationships

```
Wallpaper (~/Pictures/Wallpapers)
  └─ wall_selector.sh ──► ~/.local/share/bg + awww img
       └─ matugen.sh
            ├─ Color-Generator/Script/template-processor.py (lib/*)
            ├─ Color-Generator/matugen/config.toml
            └─ templates/* ──► generated color files:
                 ├─ niri/colors/niri-colors.kdl        (post_hook: niri msg action load-config-file)
                 ├─ waybar/colors/colors.css           (post_hook: SIGUSR2 waybar + swaync-client -rs)
                 │    └─ also imported by swaync/style.css
                 ├─ rofi/colors.rasi
                 ├─ kitty/colors.conf                  (post_hook: USR1 kitty)
                 ├─ btop/themes/btop-colors.theme
                 ├─ cava/config                        (post_hook: USR1 cava)
                 ├─ gtk-3.0/colors.css, gtk-4.0/colors.css
                 ├─ yazi/flavors/niku.toml
                 ├─ niku/configs/hypr/colors/hyprlock-color.conf
                 ├─ obs-studio/themes/niku.obt
                 └─ zathura/zathurarc

Niri (config/niri/config.kdl)
  ├─ includes colors/niri-colors.kdl and modules/keybinds.kdl
  ├─ starts awww-daemon, waybar, wlsunset, playerctld, cliphist, polkit agent
  └─ keybinds invoke config/niku/scripts/bash/*
```

## Where to Look for Common Changes

- **Keybinds / window rules / startup apps**: `config/niri/modules/keybinds.kdl` and `config/niri/config.kdl` (also check `config/niri/presets/`).
- **Dynamic colors / adding a themed app**: Add a template in `config/niku/Color-Generator/matugen/templates/`, register it in `config/niku/Color-Generator/matugen/config.toml`, and update the app config to import the generated file.
- **Color extraction or palette logic**: `config/niku/Color-Generator/Script/template-processor.py` and `Script/lib/`.
- **Waybar layout/style**: `config/waybar/themes/<theme>/{config.jsonc,style.css}` (active theme is symlinked at `config/waybar/{config.jsonc,style.css}`).
- **Rofi launcher/applets**: `config/rofi/themes/`, `config/rofi/applets/`, and `config/rofi/scripts/*.json`.
- **Installer behavior or paths**: `install.sh`, `lib/vars.sh`, `lib/functions.sh`.
- **Packages/dependencies**: `packages/pkglist.txt`.

## Current Repo Quirks to Note

- Most `config/<app>/` directories contain a self-named symlink pointing to `/home/levi/.niku/config/<app>` (e.g., `config/waybar/waybar`), and `config/niri/config.kdl`, `config/waybar/{config.jsonc,style.css}`, and `config/rofi/config.rasi` reference `/home/levi/.config/...`.
- `matugen.sh`, `color-scheme-options.sh`, and `toggle-color-mode.sh` reference `config/niku/Color-Generator/command/current_command/{scheme,mode}/`, which is not present in the checked-in tree.
- `config/niku/Color-Generator/matugen/config.toml` keeps `[templates.spicetify]` commented out.
- `config/niri/config.kdl.bak` and `config/fish/fish_variablesqREXYAjBVE` exist in the checkout as local/artifact files.
