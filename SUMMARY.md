Inspected the repository structure, installer scripts, Niri/Waybar/Rofi configs, and the Matugen/Python color-generation pipeline, then created a concise MAP.md for quick navigation without duplicating AGENTS.md.

Files changed

- MAP.md (new) — Documents the project overview, top-level and config/ layout, key scripts under config/niku/scripts/bash/, installer flow, component/theming relationships, common modification locations, and notable repo quirks observed in the current checkout.

Validation

- Run:
  - find across the repo and config/niku/ to verify actual directories, files, and symlinks (find config -maxdepth 2 -type l -ls).
  - Read install.sh, lib/vars.sh, lib/functions.sh, packages/pkglist.txt, config/niri/config.kdl, config/niri/modules/keybinds.kdl, config/niku/Color-Generator/matugen/config.toml, config/niku/Color-Generator/Script/template-processor.py, key bash scripts (matugen.sh, wall_selector.sh, waybar-theme-rofi.sh, rofi-theme-switcher.sh, color-scheme-options.sh, toggle-color-mode.sh, toggle-keybind.sh, refresh.sh), and consumer configs (config/waybar/style.css, config/rofi/config.rasi, config/swaync/style.css, config/kitty/kitty.conf, config/fish/config.fish, config/btop/btop.conf).
  - git status after writing MAP.md.
- Not run: No runtime scripts, installer actions, or linters were run (documentation-only change).

Risks / manual steps

- No reloads or restarts needed.
- Note: git status shows 5 modified generated color files (config/btop/themes/btop-colors.theme, config/niku/configs/hypr/colors/hyprlock-color.conf, config/niri/colors/niri-colors.kdl, config/rofi/colors.rasi, config/waybar/colors/colors.css) that were not edited by this task—likely updated externally by the live desktop theme generator. They were left untouched.
