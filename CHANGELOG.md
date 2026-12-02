# Changelog

## Unreleased

- Renamed the user-facing product to **Apple Style Borders** (the internal module id `obs-apple-borders` is unchanged).
- Documented AI coding assistance in the README.

## 1.5.0

### OBS Studio 33

- CI builds libobs from OBS Studio **33.0.3** with obs-deps **2026-10-23**.
- macOS runner is `macos-26` with Xcode 26.5. Windows runner is `windows-2025-vs2026` (Visual Studio 2026, Windows SDK 10.0.26100). Ubuntu packages are built on `ubuntu-26.04` against the OBS PPA.
- Windows installer and zip use the OBS 33 ProgramData layout (`plugins\<name>\<name>.dll` next to `data\`) and remove a previous copy from `Program Files\obs-studio`. The legacy `bin\64bit` copy is still included.
- Linux packages install to `obs-modules/plugins` and keep the legacy `obs-plugins` paths.
- Backdrop image loading uses `gs_image_file_ex` on OBS 33 and `gs_image_file4` when building against older headers.
- Arch builds install the `simde` headers that OBS 33’s `libobs` package now requires.

## 1.4.0

### Arch Linux & Omarchy

- Native Arch package (`.pkg.tar.zst`) built in CI against Arch’s `obs-studio`, attached to GitHub Releases alongside macOS / Windows / Ubuntu assets.
- Install with a double-click in a graphical package installer, or `sudo pacman -U file.pkg.tar.zst`.
- AUR-ready PKGBUILDs under `packaging/arch/` (source + `-bin` that uses the release asset).
- Install paths match Arch OBS: `/usr/lib/obs-plugins` and `/usr/share/obs/obs-plugins`.
- Documented for Arch and Omarchy (Hyprland / Wayland) in the README.

### Borders & chrome

- Border style presets: Hairline Light/Dark, Thick, Glass, Soft Glow, Double, Inner Glow, Inset, Solid Light/Dark, Accent Blue, None, Custom.
- Per-corner radius (optional) with sensible uniform default.
- Gradient border color (start/end + angle).
- Shadow presets: None, Soft, Medium, Deep, Floating, Custom.
- Properties UI grouped into Shape / Border / Shadow with sensible defaults.

### Backdrops

- Eight new bundled Apple-style backgrounds (light + dark), same quiet panel aesthetic — no neon/gamer look:
  Porcelain Shelf, Linen Panels, Cloud Layers, Paper Tiles, Charcoal Panels, Midnight Stack, Slate Ribbons, Dusk Veil.

### Other

- Linux lower-third text prefers **Noto Sans** (common on Arch / Omarchy).
- Version bumped to 1.4.0 everywhere. macOS signing/notarization CI steps unchanged.

## 1.3.0

- Migrated to obs-plugintemplate CMake + CI layout.
- Cross-platform installers: macOS signed/notarized pkg+dmg, Windows Inno exe+zip, Linux deb on `v*` tags.

## 1.2.2

- Initial public import.
