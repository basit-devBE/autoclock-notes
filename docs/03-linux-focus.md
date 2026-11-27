# Phase 3: The active window and its title on Linux

**Goal:** Autoclock knows which app is in front and its window title on every common Linux desktop, including native Wayland apps on GNOME.

**Depends on:** phase 1. **Effort:** 3–4 days. This is the hardest Linux phase.

Names used throughout come from [decision D8](README.md#3-decisions):

| Thing | Value |
|---|---|
| Extension UUID | `autoclock@jdboachie-at.github.io` |
| D-Bus object path | `/io/github/jdboachie_at/Autoclock/FocusedWindow` |
| D-Bus interface | `io.github.jdboachie_at.Autoclock.FocusedWindow1` |

---

## 1. Background

### What the code does

`ActiveWinProbe` (`collector.rs:95-114`) calls `active_win_pos_rs::get_active_window()`. On Linux, `active-win-pos-rs` 0.10.1 first tries KWin through `kdotool` when `WAYLAND_DISPLAY` is set (`src/linux/wayland.rs:14-37`), and falls back to the X11 `_NET_ACTIVE_WINDOW` property through XCB (`src/linux/platform_api.rs`, `get_active_window`).

On GNOME Wayland there's no KWin, so it uses the X11 path, which only sees XWayland windows. When a native Wayland app has focus, XWayland's `_NET_ACTIVE_WINDOW` points at a placeholder window (`0x400003` here) with no name, class or PID, so the crate returns `Ok` with empty fields. Phase 1 turns that into `None`.

### Why GNOME needs an extension

Every other route was tested on this machine and is closed:

| Route | Result |
|---|---|
| A Wayland protocol for listing windows (`wlr-foreign-toplevel`, `ext-foreign-toplevel-list`) | Mutter doesn't offer any |
| `org.gnome.Shell.Eval` | Disabled since GNOME 41 → `(false, '')` |
| `org.gnome.Shell.Introspect.GetWindows` | Restricted to allowed callers → `AccessDenied` |
| XWayland EWMH | X11 apps only |
| AT-SPI (accessibility bus) | Lists windows, but marked two windows from different apps `ACTIVE` at once; also exposes far more of the UI than we want |

Inside GNOME Shell, an extension can read `global.display.focus_window` directly and publish it on D-Bus. That is the route ActivityWatch's `awatcher` uses on GNOME. One research run built a small test extension and confirmed it returns the focused **native Wayland** window's title, class and PID in a headless GNOME Shell 50.

---

## 2. Backends, in order

| # | Backend | Desktops | Gives | How |
|---|---|---|---|---|
| 1 | **Autoclock GNOME extension** | GNOME 45–50 (Wayland and X11) | app id (`.desktop`), app name, title, WM class, PID | D-Bus call to our extension |
| 2 | **Focused Window D-Bus** (third-party) | GNOME, if the user already has it | title, WM class, PID | D-Bus call to `focused-window-dbus@flexagoon.com` |
| 3 | **KWin** | KDE Plasma (Wayland) | title, app, PID | `kdotool`, as `active-win-pos-rs` does today |
| 4 | **wlroots foreign-toplevel** | Sway, Hyprland, river | `app_id`, title (no PID) | `zwlr_foreign_toplevel_manager_v1` via `wayland-client` + `wayland-protocols-wlr`. Lower priority: can be left for later |
| 5 | **EWMH** | X11 sessions, and XWayland apps anywhere | WM class, title, PID | `_NET_ACTIVE_WINDOW`, `_NET_WM_NAME`, `WM_CLASS`, `_NET_WM_PID` via `x11rb` (or keep `active-win-pos-rs` for this path) |

The chooser follows the chain rules in [README §2.1](README.md#21-probe-chains). Capabilities:
- Backend 1–4 working → `focus` and `window_title` `ok`, with the backend name.
- Only EWMH in a Wayland session → `focus` and `window_title` `limited` ("Only X11 apps are tracked. Enable the Autoclock GNOME extension to track every window.").
- Nothing works → `unavailable`.

### Screen lock

GNOME disables extensions without `"session-modes": ["user", "unlock-dialog"]` when the screen locks, so our D-Bus object disappears while locked. **Don't** add `unlock-dialog` (the extension has no reason to run on the lock screen). Instead:
- while the extension is missing for under 2 minutes, report no focus (`None`) and keep the capability as it was;
- re-probe it every 5–10 s while falling back, or watch `org.gnome.Shell.Extensions`' `ExtensionStateChanged` signal, so tracking resumes within seconds of unlocking.

## 3. The GNOME extension

### 3.1 Layout

```
apps/desktop/gnome-extension/autoclock@jdboachie-at.github.io/
  metadata.json
  extension.js
```

`metadata.json`:

```json
{
  "uuid": "autoclock@jdboachie-at.github.io",
  "name": "Autoclock",
  "description": "Lets the Autoclock time tracker see which window has focus. Shares only the focused window's title, app and process id, on request, with apps in your own session.",
  "shell-version": ["45", "46", "47", "48", "49", "50"],
  "url": "https://github.com/jdboachie-at/autoclock"
}
```

GNOME 45+ extensions are ES modules (`import`/`export default class … extends Extension`). GNOME 44 and older aren't supported: Ubuntu 22.04 (GNOME 42) falls back to EWMH and reports `limited`. Note that in the README.

### 3.2 D-Bus interface

Exported by the extension on the session bus. It lives on GNOME Shell's own connection, so clients call destination `org.gnome.Shell`.

```xml
<node>
  <interface name="io.github.jdboachie_at.Autoclock.FocusedWindow1">
    <!-- The focused app window, or an empty dict when none (or a skipped window) has focus. -->
    <method name="Get">
      <arg type="a{sv}" direction="out" name="window"/>
    </method>
    <!-- Emitted when focus or the focused window's title changes. Carries no data:
         listeners call Get, so titles are never broadcast on the bus. -->
    <signal name="Changed"/>
    <property name="Version" type="u" access="read"/>
  </interface>
</node>
```

Keys in the dict (all optional; a missing key means unknown):

| Key | Type | Source in GNOME Shell |
|---|---|---|
| `title` | `s` | `window.get_title()` |
| `wm_class` | `s` | `window.get_wm_class()` |
| `wm_class_instance` | `s` | `window.get_wm_class_instance()` |
| `app_id` | `s` | `Shell.WindowTracker.get_default().get_window_app(window).get_id()`, for example `org.gnome.Nautilus.desktop`. **Omit when the app `is_window_backed()`**: those have made-up ids like `window:12` |
| `app_name` | `s` | the same app's `get_name()`, for example `Files`; omit when window-backed |
| `pid` | `u` | `Math.max(0, window.get_pid())`; `get_pid()` can return -1 |
| `sandboxed_app_id` | `s` | `window.get_sandboxed_app_id()` (Flatpak or snap id) |

Rules for `extension.js`:
- Export the object in `enable()`. In `disable()`, unexport it and disconnect every signal. GNOME's extension review rejects leaks.
- Listen to `global.display`'s `notify::focus-window` and to the focused window's `notify::title`; emit `Changed` (no payload).
- Count only real app windows: `window.get_window_type()` is `Meta.WindowType.NORMAL`, `DIALOG` or `MODAL_DIALOG`, and `window.skip_taskbar` is false. For any other window (shell popups, menus), `Get` returns `{}`.
- Expose nothing else: no window list, no input, no screenshots.
- Keep it to about 60–100 lines, so it's easy to review.

### 3.3 Privacy

- `Get` answers any unsandboxed process of the same user on the session bus, the same exposure X11 has always had. Sandboxed apps (Flatpak, strict snaps) can't reach it without a permission. Write this in the README.
- `Changed` carries no data, so `dbus-monitor` never sees titles go past.

### 3.4 The Rust side

`src/focus/gnome.rs` (`cfg(target_os = "linux")`):
- A `zbus` blocking proxy to `org.gnome.Shell` at the D8 path and interface, on a connection built with a 500 ms `method_timeout`.
- `current()` calls `Get` and maps the dict to `FocusInfo`:
  - `app` = `app_name` if present, else `wm_class`; if both are missing, use the phase 1 rules (exe file name, or `None`);
  - `title` = `title`;
  - `process_path` = `readlink /proc/<pid>/exe` when `pid > 0` (works for the user's own processes, snaps included);
  - `app_id` = `app_id` (the field added in phase 1).
- An empty dict → `None`.
- Optional follow-up: subscribe to `Changed` and call `Get` immediately for instant updates. Polling every 2 s is enough for this phase.

### 3.5 Install, enable and state detection

GNOME Shell scans extension folders **only at login**. A freshly installed extension is invisible to `org.gnome.Shell.Extensions`: `GetExtensionInfo(uuid)` returns an empty dict and `EnableExtension(uuid)` returns false. So the state has to be worked out from several sources:

| State | How to detect | What the app says |
|---|---|---|
| User extensions disabled | `org.gnome.Shell.Extensions` property `UserExtensionsEnabled` is false (`gsettings get org.gnome.shell disable-user-extensions` is true) | "GNOME extensions are turned off. Turn them on in the Extensions app to track every window." |
| Not installed | No folder at `~/.local/share/gnome-shell/extensions/<uuid>` or `/usr/share/gnome-shell/extensions/<uuid>` | "To track every window on GNOME, install the Autoclock extension." with a button |
| Installed, not enabled | Folder exists, UUID not in the `org.gnome.shell enabled-extensions` setting | "Enable the Autoclock GNOME extension." with a button |
| Enabled, waiting for log-in | UUID enabled in settings, but `GetExtensionInfo` is empty or its state isn't active | "Log out and back in once to finish enabling the Autoclock extension." |
| Running | `Get` answers | nothing |

Enabling = add the UUID to `org.gnome.shell enabled-extensions` and remove it from `disabled-extensions` through GSettings (what `gnome-extensions enable` does). Only call `EnableExtension(uuid)` when `GetExtensionInfo` returns a non-empty dict (the extension is already known to the running shell).

Installing:
- **Packaged builds (phase 6):** the `.deb` installs it to `/usr/share/gnome-shell/extensions/<uuid>/`. The app then enables it and asks for one log-out.
- **Development and AppImage:** `scripts/install-gnome-extension.sh` (at the repo root, next to `setup.sh`) copies the folder to `~/.local/share/gnome-shell/extensions/<uuid>/`, enables it through GSettings, and prints the log-out reminder.
- Never install or enable the extension without the user clicking a button.
- Optional, later: if the extension is ever published on extensions.gnome.org, `InstallRemoteExtension(uuid)` installs and loads it without a log-out (after the shell's own confirmation dialog).

### 3.6 The third-party extension (backend 2)

Some users already run "Focused Window D-Bus" (`focused-window-dbus@flexagoon.com`, extensions.gnome.org #5592) for ActivityWatch. If it's present and ours isn't, read it. **Before coding against it, read its source** to confirm the exact object path, interface and method signature; one research report quoted the path from memory and wasn't sure.

## 4. Other Linux details

- **App names differ by source.** EWMH gives the second `WM_CLASS` string (snap VS Code: `code_code`), Wayland gives an app id, the extension gives the `.desktop` name. Prefer the `.desktop` name for `app`, keep the raw id in `app_id`. Phase 5 does the full normalisation.
- **Terminals:** Ubuntu 26.04's default terminal is **Ptyxis** (`org.gnome.Ptyxis.desktop`); GNOME Terminal (`org.gnome.Terminal.desktop`, exe `gnome-terminal-server`) is also installed here. Test both.
- **Exe names** from `/proc/<pid>/exe`: `/snap/code/276/usr/share/code/code` → `code`, `/usr/libexec/gnome-terminal-server` → `gnome-terminal-server`.
- **Flatpak** apps report a path inside their sandbox; use `sandboxed_app_id` as the identity.
- **Interpreted apps** report `python3` or `java` as the exe; the `.desktop` app id is the better identity there too.

## 5. Structure

```
apps/desktop/gnome-extension/autoclock@jdboachie-at.github.io/{metadata.json,extension.js}
apps/desktop/src-tauri/src/focus/mod.rs        FocusBackend trait, chooser, capability reporting
apps/desktop/src-tauri/src/focus/gnome.rs      our extension (backend 1)
apps/desktop/src-tauri/src/focus/gnome_state.rs extension state detection (§3.5)
apps/desktop/src-tauri/src/focus/flexagoon.rs  third-party extension (backend 2)
apps/desktop/src-tauri/src/focus/kwin.rs       KDE (backend 3), or keep active-win-pos-rs for it
apps/desktop/src-tauri/src/focus/ewmh.rs       X11 (backend 5)
scripts/install-gnome-extension.sh             repo-root scripts/, next to setup.sh
scripts/test-gnome-extension-headless.sh       repo-root scripts/
```

`lib.rs:291` picks `LinuxFocusProbe` on Linux and keeps `ActiveWinProbe` on Windows and macOS (macOS changes in phase 7).

## 6. Tests

Unit (no OS):
- `a{sv}` dict → `FocusInfo`, including missing keys, an empty dict, empty title, `pid = 0`, Flatpak ids, a missing `app_id`.
- The chooser, fallback order, fast re-probe, and the under-2-minutes rule.
- Extension state → message, for each row of §3.5.

The extension itself, scripted (scriptable): `scripts/test-gnome-extension-headless.sh`, built from [setup §6](00-setup.md#6-testing-a-gnome-shell-extension-without-logging-out):
- starts a headless GNOME Shell with the extension enabled, opens `gnome-text-editor`, and checks `Get` returns its title, `app_id` (`org.gnome.TextEditor.desktop`) and a PID;
- then disables the extension (`gnome-extensions disable` inside the same session) and checks the object is gone.
- Also check the JavaScript parses: `node --input-type=module --check < extension.js` (this handles `gi://` imports).

## 7. Risks

- The extension must be updated for each GNOME major release (every 6 months). Keep `shell-version` current, and test on each new Ubuntu release.
- Publishing on extensions.gnome.org is optional, but it means a manual review with an unpredictable timeline.
- KDE and wlroots backends can't be tested here; mark them unverified.

## 8. Done when

1. Checks pass, and every commit passes on its own.
2. `scripts/test-gnome-extension-headless.sh` passes on this machine: `Get` returns the test window, and disabling removes the object.
3. With the extension **not** installed, `curl … /status` shows `focus: limited` with the "install the extension" reason, and the web banner shows the install button.
4. **(human only)** Install with `scripts/install-gnome-extension.sh`, log out and in. Switch between Files, Ptyxis, GNOME Terminal, Settings, Firefox and VS Code: each appears with the right name and title in the raw data view, with no empty rows. `capabilities.focus` and `capabilities.window_title` are `ok` (`gnome-extension`).
5. **(human only)** Lock and unlock the screen: tracking resumes within about 10 s, and the banner doesn't flash.
6. Windows and macOS unchanged.
