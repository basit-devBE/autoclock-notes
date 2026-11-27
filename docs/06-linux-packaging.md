# Phase 6: Packaging, autostart, tray fallback, CI and the README

**Goal:** a Linux user can install Autoclock, it starts at login, it's usable even without a tray, and the README tells the truth about each platform.

**Depends on:** phases 1–5 (it packages the GNOME extension). **Effort:** 1–1.5 days.

---

## 1. Packages

`tauri.conf.json:43` sets `bundle.targets: "all"`, which builds `.deb`, `.rpm` and AppImage on Linux.

| Package | Role | Notes |
|---|---|---|
| **`.deb`** | Main package for Ubuntu and Debian | Depends on `libpipewire-0.3-0`. Installs the GNOME extension to `/usr/share/gnome-shell/extensions/autoclock@jdboachie-at.github.io/`. The Tauri updater can't update it; users update through new `.deb`s |
| **AppImage** | Everything else | Updater works. Needs `libfuse2` (`libfuse2t64` on Ubuntu 24.04+). Can't install the extension system-wide, so the app offers the per-user install from phase 3 |
| `.rpm` | Optional | Same as `.deb` for Fedora; untested here |

Tasks:
- Add the extension and the PipeWire dependency in `tauri.conf.json`. In `bundle.linux.deb.files`, **keys are destinations in the package and values are sources** relative to `src-tauri` (`tauri-utils` `DebConfig.files: HashMap<PathBuf, PathBuf>`):
  ```json
  "bundle": {
    "linux": {
      "deb": {
        "depends": ["libpipewire-0.3-0"],
        "files": {
          "/usr/share/gnome-shell/extensions/autoclock@jdboachie-at.github.io":
            "../gnome-extension/autoclock@jdboachie-at.github.io"
        }
      }
    }
  }
  ```
  On Ubuntu 24.04+ the library package is `libpipewire-0.3-0t64`, which declares `Provides: libpipewire-0.3-0`, so this one name works on both.
- Check what the AppImage's GTK hook does with `GDK_BACKEND` (tauri#15781 says it may force `x11`). If it does, the pill still works, but the `AUTOCLOCK_NATIVE_WAYLAND` opt-out from phase 1 can't work in the AppImage; say so in the README.
- Keep building Linux releases on `ubuntu-22.04` in `release.yml` for glibc compatibility.

## 2. Autostart

`tauri-plugin-autostart` writes `~/.config/autostart/Autoclock.desktop` through `auto-launch` 0.5 (`auto-launch-0.5.0/src/linux.rs:31-53`), using `$APPIMAGE` for AppImages (`tauri-plugin-autostart-2.5.1/src/lib.rs:215-222`).

Fix:
- `Exec=` isn't quoted (`linux.rs:38`), so a path with spaces breaks. Write our own autostart entry on Linux with a quoted `Exec=`, or patch around it.
- Moving the AppImage after enabling autostart breaks the entry. On startup, if autostart is enabled and the entry points somewhere else, rewrite it.
- `settings.autostart_enabled` is written once (`lib.rs:538`) and never reconciled with `autolaunch().is_enabled()`. Reconcile on startup, on all OSes. On Windows this must keep today's behaviour when the two agree.

## 3. Tray fallback

The tray (`lib.rs:386-511`) is the only place for show/hide, pairing, token rotation, updates and quit. On Linux:
- Tauri uses `libayatana-appindicator`, which shows a menu but doesn't deliver click events.
- **Stock GNOME (for example Fedora) shows no tray at all** without the "AppIndicator and KStatusNotifierItem Support" extension. Ubuntu enables its own.

Add a **right-click menu on the pill** with the same items, so the app is fully usable without a tray. Keep the tray as is. Detect a missing tray where possible (no `org.kde.StatusNotifierWatcher` on the session bus) and show a one-time hint pointing to the right-click menu.

## 4. CI

`.github/workflows/daemon-tests.yml` runs `ubuntu-22.04` and `windows-latest`, and only runs `cargo test --lib` (no fmt, no clippy):
- Add `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings` steps.
- Add `macos-latest` (if phase 7 hasn't already), so macOS `cfg` code at least compiles and its tests run.
- Linux job: install `libpipewire-0.3-dev`, `libpulse-dev`, `libclang-dev` and `libdbus-1-dev` as the new crates need; drop `libxss-dev` (phase 2 removed `user-idle` on Linux).
- Check the GNOME extension's JavaScript parses with `node --input-type=module --check < extension.js` (confirmed to handle `gi://` and `resource://` imports). Don't use `gjs -c`: it runs a code string, it doesn't check syntax.
- `release.yml` already builds `universal-apple-darwin`, so any macOS crate added in phase 7 must build for both Intel and Apple silicon.

## 5. README

Replace "X11 sessions are tested; Wayland is unsupported" (line 26 of the **root** `README.md`) with a support matrix:

| | Windows | Linux GNOME (Wayland) | Linux KDE / wlroots | Linux X11 | macOS |
|---|---|---|---|---|---|
| Active app | ✅ | ✅ with the Autoclock extension | ✅ (untested) | ✅ | ✅ |
| Window titles | ✅ | ✅ with the extension | ✅ (untested) | ✅ | ✅ with Accessibility permission |
| Idle | ✅ | ✅ | ✅ (untested) | ✅ | ✅ |
| Calls (mic) | ✅ | ✅ (PipeWire) | ✅ (PipeWire) | ✅ (PipeWire) | ✅ |
| Calls (camera) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Call waveform | ✅ | phase 8 | phase 8 | phase 8 | animation only |
| Icons | ✅ | ✅ | ✅ | ✅ | ✅ |
| Pill on top | ✅ | ✅ (runs under XWayland) | ✅ | ✅ | ✅ |

Fill each cell with what was actually verified, not what's planned. Add a note that GNOME 44 and older (for example Ubuntu 22.04's GNOME 42) can't run the extension, so they track X11 apps only, and that Ubuntu 22.04 detects calls through PulseAudio. Also:
- Install steps for `.deb` and AppImage, including the GNOME extension step and the one log-out it needs.
- The XWayland note (opt out with `AUTOCLOCK_NATIVE_WAYLAND=1`) and its costs (blurry fractional scaling, not above full-screen windows).
- macOS: the Accessibility permission and why; the unsigned-build warning (grants reset on every update until builds are signed, see [decision D5](README.md#3-decisions)).

## 6. Done when

1. `bun run tauri build --bundles deb appimage` builds both on this machine.
2. The package contains the extension and the dependency:
   ```bash
   dpkg-deb -c apps/desktop/src-tauri/target/release/bundle/deb/*.deb | grep 'gnome-shell/extensions/autoclock@jdboachie-at.github.io/metadata.json'
   dpkg-deb -f apps/desktop/src-tauri/target/release/bundle/deb/*.deb Depends   # includes libpipewire-0.3-0
   ```
3. Autostart (scriptable): enabling it writes `~/.config/autostart/Autoclock.desktop` with a quoted `Exec=`; after moving the AppImage and starting it once, the entry points at the new path.
4. The pill's right-click menu has the same items as the tray (check the menu definition and, **(human only)**, by clicking).
5. The README support matrix matches what was verified.
6. **(human only)** `sudo apt install ./Autoclock_*.deb`; after enabling the extension and one log-out, the installed app tracks every window; with autostart on, Autoclock starts at log-in.
7. Checks pass; each commit passes on its own; Windows unchanged.
