# Phase 5: App icons and app names on Linux (and names on macOS)

**Goal:** apps show their real icons on Linux, and app names, Do Not Track and the AI prompt work the same way on all three OSes.

**Depends on:** phase 3 (it provides `app_id`). **Effort:** 2–2.5 days.

---

## 1. Icons on Linux

### Background

`icon::icon_data_url(exe_path)` returns a PNG data URL for the web app's `<img>` (`icon.rs:1-17`). Windows uses `SHGetFileInfoW`; macOS reads the bundle's `.icns` through `sips`; Linux returns `None` (`icon.rs:220-223`). The HTTP layer caches icons by **app name → process path** (`http_api.rs:75-78`, `344-370`) and serves them from `/icon` on a blocking thread (`http_api.rs:1269-1271`).

On Linux there's no icon inside the executable. Icons belong to the app's `.desktop` file and the user's icon theme.

### Lookup

1. **Find the desktop entry**, in this order:
   1. `app_id` from the GNOME extension (phase 3), for example `org.gnome.Nautilus.desktop`.
   2. A Wayland `app_id` (wlroots backend) + `.desktop`.
   3. `StartupWMClass=` equal to the window's WM class (snap VS Code: `code_code`).
   4. A desktop file id equal to the WM class, case-insensitive.
   5. `Exec=` whose program name equals the exe name.
2. **Search these directories**, in order:
   - `$XDG_DATA_HOME/applications` (`~/.local/share/applications`)
   - each `$XDG_DATA_DIRS/applications` (default `/usr/local/share:/usr/share`)
   - `/var/lib/snapd/desktop/applications` (snaps)
   - `~/.local/share/flatpak/exports/share/applications` and `/var/lib/flatpak/exports/share/applications`
3. **Read `Icon=`.** It's either an absolute path, or a theme icon name.
4. **Resolve a name** in the current **icon** theme, from `gsettings get org.gnome.desktop.interface icon-theme` (not `GTK_THEME`, which is the widget theme). Search the theme in `$XDG_DATA_HOME/icons`, `~/.icons`, then each `$XDG_DATA_DIRS/icons`, and follow its `Inherits=` chain from `index.theme`, ending at `hicolor`, then `/usr/share/pixmaps`. Prefer a 32 or 48 px PNG; take `scalable` SVG when that's all there is.
5. **Render** to a 32 px PNG: `resvg` for SVG, the existing `image` crate for PNG and XPM-free formats. Encode as a data URL, as today.

Seen on this machine (from the research):
- VS Code (snap): `Icon=/snap/code/current/meta/gui/vscode.png`, `StartupWMClass=code_code`.
- Slack: `Icon=/usr/share/pixmaps/slack.png`.
- GNOME Terminal: `Icon=org.gnome.Terminal`, only as SVG under `hicolor/scalable`. Ptyxis (the default terminal on 26.04, `org.gnome.Ptyxis.desktop`) resolves to an SVG through the theme.
- The user's icon theme is `WhiteSur-dark`, installed in `~/.local/share/icons` with `Inherits=hicolor,breeze`, so the lookup must honour the user directory and the inheritance chain.

### Crates

`freedesktop-desktop-entry` (find and parse entries), `freedesktop-icons` (theme lookup), `resvg` (SVG → pixels), `image` (already used; PNG encode).

### Cache key

wlroots gives no PID, so there may be no process path. On Linux, key the icon cache by `app_id` or desktop file id when known, and by process path otherwise. Change the cache key type to cover both, without changing Windows behaviour.

### Tests

- Desktop-entry matching against a fake XDG tree in a temp dir (`tempfile`): app id hit, `StartupWMClass` hit, exe fallback, no match.
- Theme resolution with a fake theme dir: exact size, scalable fallback, `hicolor` fallback, pixmaps fallback.
- SVG rendering produces a 32×32 PNG.

## 2. App names across OSes

The same app has different names per OS:

| App | Windows | Linux (EWMH / extension) | macOS |
|---|---|---|---|
| VS Code | display name from the exe's FileDescription (probably `Visual Studio Code`, unverified), exe `Code.exe` | WM class `code_code` (snap) or `Code`; `.desktop` name `Visual Studio Code`; exe `code` | `Code`, bundle id `com.microsoft.VSCode` |
| Terminal | exe `WindowsTerminal.exe` | Ptyxis: `org.gnome.Ptyxis.desktop`, exe `ptyxis`; GNOME Terminal: `org.gnome.Terminal.desktop`, exe `gnome-terminal-server` | `Terminal`, bundle id `com.apple.Terminal` |

Rules:
- `app` shown to the user: the `.desktop` `Name=` on Linux when found, otherwise the WM class or app id; on macOS the localised app name; on Windows unchanged.
- Keep the raw identifiers for matching: the exe name, and `FocusInfo.app_id` (the `.desktop` id on Linux, the bundle id on macOS once phase 7 fills it). There is no separate bundle-id field.

## 3. Do Not Track

`dnt_matcher.rs` matches the user's list against the display name and strips only `.exe` (`dnt_matcher.rs:21`, `26-29`).

**Windows stays exactly as it is** ([decision D9](README.md#3-decisions)): on Windows the display name is the exe's FileDescription, so also matching exe names there would start hiding apps that aren't hidden today.

**On Linux and macOS only**, match any of:
- the display name;
- the exe name (with `.app` stripped on macOS);
- `FocusInfo.app_id`, with `.desktop` stripped on Linux (the bundle id on macOS).

Case-insensitive, as today. Update the settings UI text that only mentions `.exe` (`apps/web/components/dashboard/settings-panel.tsx:308`) to show an example for each OS.

Tests: a table of names per OS against list entries. The existing Windows cases must give exactly the same results as before, and a Windows exe name that isn't the display name must still **not** match.

## 4. The AI prompt

`apps/web/lib/clocks-prompt.ts:57` gives only Windows exe names as examples ("Code.exe", "msedge.exe"). Add Linux (`code`, `slack`, `ptyxis`, `firefox`) and macOS (`Code`, `Slack`, `Terminal`) examples, so the model treats them as confidently as `Code.exe`. Update the prompt tests if there are any.

## 5. Done when

1. Checks pass in both apps; each commit passes on its own.
2. Unit tests resolve icons for fake desktop entries and themes covering every case in §1.
3. On this machine, `curl` the `/icon` route for Files, Ptyxis, Settings, Firefox and VS Code (snap): each returns a PNG data URL (decode one and check it's a 32×32 PNG).
4. **(human only)** The web app shows those icons.
5. Do Not Track: unit tests show `code` hides VS Code on Linux, and every Windows case behaves as before.
6. The prompt includes Linux and macOS examples.
