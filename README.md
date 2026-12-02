# Apple Style Borders

macOS-inspired visuals for OBS Studio: window chrome, Picture-in-Picture, light and dark backdrops, and streaming polish filters/sources.

**Version 1.5.0** — built on the official [obs-plugintemplate](https://github.com/obsproject/obs-plugintemplate) CMake + CI layout. Release builds require **OBS Studio 33+**.

### AI assistance

This plugin was built with AI coding assistance (Cursor). David Dyck directed the design and reviewed and tested the code.

### Filters

| Filter | What it does |
|--------|----------------|
| **Apple Border** | Rounds the source (uniform or per-corner), draws a styled stroke (hairline, thick, glass, double, inner glow, …), optional gradient border, and a soft drop shadow with presets. |
| **Apple Picture-in-Picture** | Composites another video source or scene into a corner, with Apple chrome on the inset. |
| **Apple Vignette** | Soft circular / elliptical edge darkening. |
| **Apple Spotlight** | Soft radial brightening (center or offset). |
| **Apple Frost** | Frosted-glass multi-sample blur + light wash. |

### Sources

| Source | What it does |
|--------|----------------|
| **Apple Backdrop** | Bundled Apple-style light and dark panel JPG presets. |
| **Apple Lower Third** | Frosted rounded bar with accent, style presets, and title/subtitle text. |
| **Apple Soft Gradient** | Procedural multi-hue animated soft mesh gradient. |

The user-facing product name is **Apple Style Borders**. The internal module id, binary, and install folder remain `obs-apple-borders`, so existing installs and scene collections keep working.

Stable plugin IDs (do not rename — existing scenes depend on them):

- Filters: `apple_border_filter`, `apple_pip_filter`, `apple_frost_filter`, `apple_vignette_filter`, `apple_spotlight_filter`
- Sources: `apple_backdrop_source`, `apple_lower_third_source`, `apple_soft_gradient_source`

---

## Install (no terminal)

Download the installer for your system from [Releases](https://github.com/dyckdavid/obs-apple-borders/releases) (or from the Actions artifacts on a build). You do **not** need to use a terminal.

### macOS

1. Download the **`.dmg`** (preferred) or the **`.pkg`**.
2. If you downloaded the DMG: open it, then double-click the **`.pkg`** inside.
3. Click through the installer. It installs for your user account into  
   `~/Library/Application Support/obs-studio/plugins`.
4. Fully quit OBS Studio, then open it again.
5. Use a filter or source as usual (right-click a source → **Filters**, or **+** → Sources).

If macOS warns that the installer is from an unidentified developer (unsigned CI builds): **right-click** the `.pkg` → **Open** → **Open**.

### Windows

1. Download the **`.exe`** installer.
2. Double-click it and follow the prompts.
3. The installer places the plugin in the OBS 33 folder  
   `C:\ProgramData\obs-studio\plugins\obs-apple-borders\`  
   (`obs-apple-borders.dll` next to `data\`). It also removes an older copy from `C:\Program Files\obs-studio` if one is there.
4. Finish the installer, then restart OBS Studio.

A **`.zip`** is also published. Close OBS, then copy the `obs-apple-borders` folder into `C:\ProgramData\obs-studio\plugins\`. For a portable OBS install, copy that same folder into the portable `plugins` directory instead. Portable mode does not load plugins from ProgramData.

### Linux (Ubuntu / Debian)

1. Download the **`.deb`** package.
2. Double-click it in your file manager (Ubuntu Software / Discover / GDebi), or open it with your package installer.
3. Restart OBS Studio.

### Arch Linux & Omarchy

Omarchy is Arch-based and typically runs OBS under **Hyprland / Wayland**. The package installs the OBS 33 plugin paths and the older `obs-plugins` paths, so it loads the same way on X11 or Wayland.

1. Download the **`.pkg.tar.zst`** from [Releases](https://github.com/dyckdavid/obs-apple-borders/releases).
2. Double-click it in your file manager (opens the graphical package installer), **or** run:

```bash
sudo pacman -U obs-apple-borders-1.5.0-x86_64.pkg.tar.zst
```

3. Fully quit OBS Studio, then open it again.

Installed files:

| Path | Contents |
|------|----------|
| `/usr/lib/obs-modules/plugins/obs-apple-borders.so` | Plugin module (OBS 33) |
| `/usr/share/obs/obs-modules/plugins/obs-apple-borders/` | Effects, locale, backgrounds |
| `/usr/lib/obs-plugins/obs-apple-borders.so` | Same module, legacy path OBS 33 still loads |
| `/usr/share/obs/obs-plugins/obs-apple-borders/` | Same data, legacy path |

AUR-ready PKGBUILDs live in [`packaging/arch/`](packaging/arch/) (source build + `-bin` that uses the release asset).

---

## After installing

1. Restart OBS Studio completely.
2. Check **Help → Log Files → View Current Log** and search for `obs-apple-borders`.
3. Add **Apple Border** (or another filter/source) from the Filters / Sources lists.

---

## GitHub Release tags

Push a version tag to publish a draft GitHub Release with all installers attached:

```text
v1.5.0
```

Also accepted: `1.5.0`, and prerelease forms like `v1.5.0-beta1` / `v1.5.0-rc1`.

Attached artifacts typically include:

| Platform | Files |
|----------|--------|
| macOS | Universal `.pkg`, `.dmg` (pkg + short README), optional `.tar.xz` |
| Windows | `.exe` installer, `.zip` |
| Ubuntu | `.deb` (and debug symbols when produced) |
| Arch Linux | `.pkg.tar.zst` |

See [CHANGELOG.md](CHANGELOG.md) for release notes.

---

## macOS codesigning & notarization (for David)

CI **always** builds unsigned installers. Signing and notarization run **only when the secrets below are present**. Without them, builds still succeed.

Add these under **GitHub → Settings → Secrets and variables → Actions**:

| Secret | What it is |
|--------|------------|
| `APPLE_APPLICATION_IDENTITY` | Developer ID Application identity string, e.g. `Developer ID Application: Your Name (TEAMID)` |
| `APPLE_INSTALLER_IDENTITY` | Developer ID Installer identity string, e.g. `Developer ID Installer: Your Name (TEAMID)` |
| `APPLE_CERTIFICATE` | Your `.p12` signing certificate, **base64-encoded** |
| `APPLE_CERTIFICATE_PASSWORD` | Password for that `.p12` |
| `APPLE_KEYCHAIN_PASSWORD` | Optional password for the temporary CI keychain |
| `APPLE_ID` | Apple ID email used for notarization |
| `APPLE_ID_PASSWORD` | App-specific password from [appleid.apple.com](https://appleid.apple.com) (not your normal Apple ID password) |
| `APPLE_PROVISIONING_PROFILE` | Optional; base64 provisioning profile if you use one |

Legacy `MACOS_*` secret names from the OBS plugin template are still accepted as fallbacks.

Notarization is attempted on version tags (`v*.*.*`) when Apple ID secrets are present.

---

## Build from source

| Tool | Notes |
|------|--------|
| **OBS Studio** 33+ | Runtime for release builds. A source build follows the `libobs` you compile against. |
| **CMake** 3.28+ | Plugin template. Windows CI uses CMake that knows the Visual Studio 2026 generator. |
| **Ninja** / **Xcode 26.5** / **VS 2026** | Platform toolchain. macOS and Windows CI build libobs from OBS Studio 33.0.3. |
| **libobs** | OBS deps, Homebrew, or `libobs-dev` / OBS PPA / Arch `obs-studio` |

### Linux (Ubuntu)

```bash
sudo apt install build-essential cmake ninja-build pkg-config \
  libobs-dev libsimde-dev zsh jq ccache

cmake --preset ubuntu-x86_64
cmake --build --preset ubuntu-x86_64
cmake --install build_x86_64 --prefix release/RelWithDebInfo
```

### Linux (Arch / Omarchy)

```bash
sudo pacman -S --needed base-devel cmake ninja obs-studio

cmake --preset archlinux-x86_64
cmake --build --preset archlinux-x86_64
sudo cmake --install build_arch_x86_64
```

Or use the PKGBUILD:

```bash
cd packaging/arch/obs-apple-borders
makepkg -si
```

### macOS

```bash
cmake --preset macos
cmake --build --preset macos --config RelWithDebInfo
```

### Windows

```powershell
cmake --preset windows-x64
cmake --build --preset windows-x64 --config RelWithDebInfo
```

---

## Repository layout

```text
obs-apple-borders/
├── CMakeLists.txt
├── buildspec.json              # name, version, UUIDs, OBS/deps pins
├── cmake/                      # obs-plugintemplate helpers
├── packaging/arch/             # AUR-ready PKGBUILDs
├── .github/                    # build + package + release workflows
├── resources/macos/            # DMG README for end users
├── data/                       # effects, locale, backgrounds
└── src/
    ├── common/                 # shared chrome / effect / filter helpers
    ├── filters/
    └── sources/
```

---

## Compatibility

Scene collections from v1.2.x through v1.4.x keep working: filter/source **IDs** and existing **setting keys** are unchanged.

Release binaries are built against OBS Studio 33.0.3. OBS 33 still loads older plugin folders, but those locations are marked Legacy and Program Files plugins stop loading in OBS 34. This package uses the OBS 33 locations:

- **Windows:** `C:\ProgramData\obs-studio\plugins\obs-apple-borders\obs-apple-borders.dll` with `data\` beside it. A copy also sits in `bin\64bit\` so OBS 33 can still find it in the previous ProgramData layout.
- **Linux:** `/usr/lib/obs-modules/plugins/` and `/usr/share/obs/obs-modules/plugins/`, with the same files also installed under the older `obs-plugins` paths.
- **macOS:** unchanged, `~/Library/Application Support/obs-studio/plugins/obs-apple-borders.plugin`.

Backdrop images use `gs_image_file_ex` when the installed `libobs` headers provide it (OBS 33) and `gs_image_file4` otherwise.

---

## License

MIT — see [LICENSE](LICENSE).

When you distribute a binary linked against OBS Studio (`libobs`, GPL-2.0), follow OBS’s licensing requirements for the combined work.
