AGENTS.md — Niku Dotfiles
Project identity
Niku is a minimal, modular Niri desktop configuration ("rice") for Arch Linux. This repository contains dotfiles, themes, assets, scripts, fonts, package lists, and an installer. It is not a general-purpose Linux distribution or standalone desktop environment.

Project goals:
- Keep the desktop clean, readable, cohesive, and practical.
- Provide a Niri-based Wayland workflow.
- Keep configuration modular and understandable.
- Coordinate application colors using Matugen and generated templates.
- Make installation and customization approachable.
- Preserve Niku's existing visual identity and behavior.
Do not turn this repository into a different dotfiles framework or impose a new architecture without an explicit request.
Mandatory workflow
Before implementing a feature, fixing a bug, or refactoring:
1. Read this AGENTS.md completely.
2. Read README.md for the user-facing installation and customization contract.
3. Inspect file-structure.txt; if stale, inspect the actual directory tree.
4. Read the relevant source/configuration files sufficiently to understand behavior.
5. Trace related scripts, templates, generated files, and callers before editing.
6. Inspect nearby examples and follow their actual conventions.
7. Explain intended changes and affected files before broad or risky changes.
The checked-in implementation is the source of truth. This file and README.md are navigation aids. If they disagree with the current repository, verify the implementation and update documentation when appropriate. Do not infer behavior from filenames alone.
Repository map
Use this as an initial guide; verify paths before relying on it.
.
├── assets/                  # Logo and showcase screenshots
├── config/
│   ├── btop/
│   ├── cava/                # Themes and GLSL shaders
│   ├── fastfetch/
│   ├── fish/
│   ├── gtk-3.0/
│   ├── gtk-4.0/
│   ├── kitty/
│   ├── niku/
│   │   ├── Color-Generator/
│   │   │   ├── matugen/     # Config, scripts, templates
│   │   │   └── Script/      # Python generator and library
│   │   ├── configs/
│   │   └── scripts/
│   ├── niri/
│   ├── nvim/
│   ├── nwg-look/
│   ├── rofi/
│   ├── spicetify/
│   ├── swaylock/
│   ├── swaync/
│   ├── waybar/
│   ├── wlogout/
│   └── yazi/
├── fonts/
├── lib/
│   ├── functions.sh
│   └── vars.sh
├── packages/
│   └── pkglist.txt
├── install.sh
├── file-structure.txt
└── README.md
Main areas:
- config/niri/: Niri compositor configuration, presets, keybinds, and colors.
- config/waybar/: Waybar layouts, module configuration, styles, and themes.
- config/rofi/: launcher/app menus, applets, themes, and related data.
- config/fish/: Fish configuration and startup fragments.
- config/niku/: Niku scripts, configuration, color generation, and integration glue.
- config/niku/Color-Generator/: Matugen configuration/templates and Python color-generation code.
- config/gtk-3.0/, config/gtk-4.0/: GTK appearance and settings.
- config/cava/: audio visualizer themes and GLSL shaders.
- Other application directories contain their respective application configurations.
- lib/vars.sh: shared installer variables and paths.
- lib/functions.sh: reusable installer functions.
- install.sh: installer entry point and interactive menu.
- packages/pkglist.txt: package list consumed by the installer.
- fonts/: bundled font files.
- assets/: project logo and showcase screenshots.
Add new application configuration under config/<application>/ unless the existing design or task gives a clear reason otherwise.
Platform assumptions
- Primary target: Arch Linux.
- Primary compositor: Niri on Wayland.
- Integrated tools include Waybar, Rofi, Fish, Kitty, GTK, SwayNC, Wlogout, Yazi, Cava, Btop, Fastfetch, and Matugen.
- The installer uses pacman and the configured AUR helper (yay in the inspected implementation).
- User configuration is installed under $HOME, especially $HOME/.config.
- Fonts are installed under $HOME/.local/share/fonts/niku.
- Wallpapers are optionally cloned into $HOME/Pictures/Wallpapers.
Do not claim compatibility with other distributions or compositors without testing and an explicit project decision. Keep platform-specific behavior isolated.
Existing implementation conventions
These conventions are visible in the current installer and repository structure. Verify nearby files and preserve their actual style rather than applying a generic style guide.
Bash
The installer entry point currently uses:
- #!/usr/bin/env bash
- set -euo pipefail
- shared files loaded with source
- snake_case function names
- uppercase shared configuration variables
- output helpers: section, info, success, warn, and error
When editing shell scripts:
- Preserve local indentation, naming, output style, and control flow.
- Quote variable expansions and path arguments.
- Use local for function-local variables where appropriate.
- Keep shared installer paths/settings in lib/vars.sh.
- Keep reusable installer operations in lib/functions.sh.
- Use command -v to check command availability.
- Handle filenames safely; do not parse ls output.
- Check optional dependencies before using them.
- Return meaningful nonzero statuses for failures.
- Avoid broad || true, empty error handlers, and hidden failures.
- Do not add a competing logging/color/output framework.
- Do not add sudo casually. Privileged operations must be necessary and explained.
- Do not make scripts silently destructive or non-interactive when the existing workflow expects confirmation.
- Avoid unnecessary subshells, repeated process launches, and fragile text parsing.
Python
Python code exists under config/niku/Color-Generator/Script/ and Script/lib/.

Before changing it:
- Inspect neighboring modules and follow their imports, naming, formatting, and error-handling style.
- Reuse existing color, palette, image, contrast, scheme, renderer, and theme modules where appropriate.
- Preserve existing command-line behavior and template formats.
- Avoid new third-party dependencies unless required and approved.
- Do not assume a formatter or type-checker is configured; inspect the repository.
- Do not introduce a new framework for a small feature.
Configuration files and templates
Preserve each target application's syntax and conventions:
- Niri: valid KDL and the existing modular/preset organization.
- Waybar: JSONC and CSS; preserve meaningful comments.
- Rofi: Rasi syntax and existing theme organization.
- Fish: Fish syntax and startup conventions.
- GTK: GTK CSS/settings formats.
- Matugen: existing config.toml, template names, and output expectations.
- Yazi: TOML and Lua conventions.
- Cava shaders: GLSL version, interfaces, and rendering assumptions.
Validate changed files with an appropriate parser or application check when available. Do not reformat entire files for a small change.
Naming and organization
- Use descriptive names consistent with the containing directory.
- Keep shell functions in snake_case.
- Keep application-specific files in their application's directory.
- Keep Matugen templates in the existing templates directory.
- Avoid duplicate themes, scripts, or templates when an existing one can be extended.
Installer safety — critical
The installer can alter a user's real desktop configuration. The inspected implementation can:
- install packages through pacman/yay;
- move existing configuration paths into a dated backup directory;
- create symlinks into $HOME/.config;
- copy configuration directories into $HOME/.config;
- install fonts and refresh the font cache;
- clone or update a wallpaper repository;
- write an installation log in the repository.
Therefore:
1. Never run install.sh, full_install, link_configs, copy_configs, or package installation as a test unless the user explicitly asks and confirms the target environment.
2. Never run the installer with sudo.
3. Do not change the user's live $HOME/.config during routine development or validation.
4. Do not overwrite, delete, or move user files without explicit approval.
5. Do not add automatic backup cleanup.
6. Preserve the user's ability to review package lists and installer actions.
7. When changing backup/link/copy behavior, explain old and new behavior and failure cases.
8. Prefer temporary HOME/config directories and mocked commands for tests.
9. Do not install packages or clone repositories merely to test a code change.
10. Treat logs, caches, and generated files as runtime artifacts unless intentionally tracked.
For changes that affect a real system, explain the impact and propose a safe validation method first.
Paths, symlinks, and machine-specific data
This is a personal dotfiles repository; portability matters.
- Prefer $HOME, XDG variables, and paths derived from the script's own location.
- Do not add hardcoded /home/<user>/..., /mnt/..., or machine-specific device paths.
- Do not assume a username, hostname, monitor layout, GPU, display resolution, or hardware.
- Inspect symlink targets before editing them.
- The supplied tree shows some symlinks with /home/levi/... targets. Treat them as machine-specific until verified; do not copy that pattern into new files.
- Do not change a symlink into a regular file or vice versa unless required.
- Determine whether a path is generated, linked, copied, or source-controlled before modifying it.
- Make hardware-specific settings easy to override and document their assumptions.
Theming and color generation
Niku uses Matugen and application-specific templates to coordinate its appearance.

Before changing colors or theme generation:
1. Inspect the Matugen configuration.
2. Find the template that generates the target application's colors.
3. Find the script/command that invokes Matugen.
4. Find where the generated file is written and consumed.
5. Check whether the application needs a reload/restart.
6. Check related light/dark mode templates.
Rules:
- Prefer existing generated color variables over unrelated hardcoded colors.
- Do not edit generated output as the source of truth; locate the source template or generator.
- Do not rename template outputs without updating every consumer.
- Preserve palette semantics and contrast behavior.
- Avoid changes that break the shared theme across applications.
- Keep user-customizable values separate from generated values where the current design supports it.
- Do not assume every color file is generated. Verify its role.
Feature implementation
For every feature:
1. Identify the user-visible behavior and expected result.
2. Find the configuration, script, template, or installer path responsible.
3. Reuse existing mechanisms before creating new ones.
4. Make the smallest complete change.
5. Preserve current behavior unless explicitly asked to change it.
6. Consider fresh installation, upgrades/re-runs, and partial installation.
7. Consider missing optional applications and commands.
8. Keep error messages actionable.
9. Update README/documentation if user-facing behavior, dependencies, installation, or customization changes.
10. Report what changed and what was actually tested.
Do not add features merely because they are common in other dotfiles projects. The user's request and Niku's existing design take priority.
Testing and validation
Choose checks appropriate to changed files. Never claim a test passed unless it was run and its result checked.

Possible checks, when installed and safe:
- Bash syntax: bash -n install.sh lib/functions.sh lib/vars.sh and changed Bash scripts.
- Shell linting: shellcheck on changed scripts, accounting for intentional conventions.
- Python syntax: python -m compileall on relevant source (avoid committing __pycache__).
- Run existing Python tests if present; do not invent a test framework without need.
- JSON: validate strict JSON with jq; use a JSONC-aware validator for JSONC.
- TOML: validate with an available TOML parser.
- KDL: use an available Niri/KDL validation command.
- CSS/Rasi/GLSL: use relevant validators or a safe visual test environment.
- Installer: use temporary HOME/config directories and mocked package-manager commands. Never test against the actual desktop configuration.
If a validator is unavailable, say so and use the safest useful alternative. Separate checks run, checks not run, and manual verification still needed.
Dependencies and package list
packages/pkglist.txt is consumed by the installer. Changes to it change the installation contract.

Before adding/removing a package:
- Confirm which feature requires it.
- Check whether it is an official repository or AUR package.
- Check for duplicates or alternate package names.
- Decide whether it is mandatory or optional.
- Consider graceful behavior when it is absent.
- Update README/installer messaging if user expectations change.
Do not add packages just because they are available. Do not silently switch package managers or AUR helpers.
Generated files and repository hygiene
Do not commit accidental runtime or machine-generated artifacts unless intentionally tracked:
- __pycache__/ and *.pyc;
- temporary/editor swap files;
- backup copies;
- logs such as install.log;
- generated previews or cache thumbnails;
- local machine state;
- downloaded archives or build outputs.
Before deleting or changing a suspicious file, inspect Git tracking status and references. A file that looks generated may be intentionally committed.

Check git status before broad edits. Preserve unrelated uncommitted work. Never reset or discard user changes.
Fonts, assets, and licensing
The repository contains bundled fonts and visual assets.
- Check redistribution/license terms before adding fonts, icons, images, or themes.
- Do not assume a system-installed font is legally redistributable.
- Preserve attribution and license notices.
- Keep assets in the existing asset/font organization.
- Optimize large assets only when requested or clearly necessary.
- Do not replace branding or showcase assets unless requested.
Documentation
Update README.md when a change affects:
- installation steps;
- supported platform/compositor;
- dependencies or package requirements;
- keybinds or user workflows;
- customization locations;
- wallpaper/font setup;
- installer options or backup behavior;
- visible features.
Keep documentation accurate and concise. Do not document planned behavior as implemented. Update file-structure.txt when the repository layout changes materially, if it is intended to remain maintained.
Git and change discipline
- Inspect git status before editing.
- Keep changes scoped to the request.
- Do not overwrite uncommitted changes.
- Do not force-push, rewrite history, delete branches, or create commits unless explicitly requested.
- Do not modify external repositories unless required.
- Review the final diff for unrelated changes, accidental generated files, whitespace damage, and machine-specific paths.
Required final report
After each task, report:
Summary
What behavior or issue changed.
Files changed
Each changed file and its purpose.
Validation
Exact checks run and their outcomes. Identify checks not run.
Risks / manual steps
Any required reload, restart, package installation, user confirmation, or manual verification.

Do not claim the feature works on a live desktop unless it was tested in that environment.
Final rule
Work with Niku's existing design, not against it. Learn conventions from nearby files, preserve the project's visual and technical identity, make minimal well-reasoned edits, and protect the user's real system configuration.
