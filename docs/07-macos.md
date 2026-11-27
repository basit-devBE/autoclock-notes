# Phase 7: macOS

**Goal:** the macOS build has the same features as Windows wherever macOS allows, with clear permission handling. There is no Mac on the development machine, so this phase is written to be **tested as far as possible on Linux**, then finished on a real Mac.

**Depends on:** phase 1 (capabilities). Independent of phases 2–6. **Effort:** 4–6 days, plus time on a real Mac.

---

## 0. How to work without a Mac

- Keep the OS calls in thin `cfg(target_os = "macos")` modules. Put every decision (parsing, matching, permission state, fallbacks) in plain functions that compile and run on Linux, and test them there.
- Add `macos-latest` to `.github/workflows/daemon-tests.yml` so the macOS code compiles and its tests run in CI. CI only runs once the branch is pushed, which isn't allowed from this machine; note that in the final report.
- Every macOS claim in a report must say "unit-tested on Linux", "compiled in CI" or "untested".
- Write a manual checklist for the real Mac in [`testing-checklist.md`](testing-checklist.md).

## 1. The pill

| Problem | Fix |
|---|---|
| The pill draws an opaque rectangle: transparent webview windows need Tauri's private API, which isn't enabled (`Cargo.toml:21`, `tauri.conf.json`) | Add the `macos-private-api` feature to the `tauri` dependency and `"app": { "macOSPrivateApi": true }` |
| `skipTaskbar` doesn't remove the Dock icon | `app.set_activation_policy(ActivationPolicy::Accessory)` on macOS, so Autoclock is a menu-bar app |
| The pill doesn't follow the user to other Spaces or over full-screen apps | `set_visible_on_all_workspaces(true)`, then **OR** `NSWindowCollectionBehaviorFullScreenAuxiliary` into the window's existing `collectionBehavior` (don't overwrite it) through `ns_window()` + `objc2-app-kit`. All `NSWindow` calls must run on the main thread: use `app.run_on_main_thread` |
| The 2-second raise loop (`pill_topmost.rs:51-54`) | Harmless; keep it |

## 2. Active app and window title

### Today

`active-win-pos-rs` on macOS (`src/mac/platform_api.rs:47-133`):
- gets the app from `NSWorkspace.frontmostApplication` (fine, no permission);
- gets the title from `CGWindowListCopyWindowInfo` → `kCGWindowName`, which macOS 10.15+ withholds without **Screen Recording** permission, without prompting. So titles are silently empty;
- returns `process_path` as the `.app` **bundle**, not the executable, which breaks icons and makes `exe_name()` return `Slack.app`.

### New `MacFocusProbe`

- **App:** `NSWorkspace.sharedWorkspace.frontmostApplication` via `objc2-app-kit`: localised name, bundle id, PID, bundle URL, executable URL.
- **Title:** the Accessibility API: `AXUIElementCreateApplication(pid)` → `kAXFocusedWindowAttribute` → `kAXTitleAttribute`, via `objc2-application-services` or `accessibility-sys` ([decision D3](README.md#3-decisions)).
- **Permission:** check with `AXIsProcessTrusted()`. Never call `AXIsProcessTrustedWithOptions` with the prompt option until the user has seen our explanation and clicked "Grant access" in the web app.
- **Without the permission:** track app names only; `capabilities.window_title` = unavailable, "Grant Accessibility access in System Settings → Privacy & Security → Accessibility to record window titles".
- `FocusInfo`: `app` = localised name, `process_path` = the **executable** inside the bundle (`executableURL`), `app_id` = the bundle id (the field added in phase 1; there is no separate `bundle_id`).

### Onboarding

A small permission panel in the web app (settings), shown on macOS when titles are unavailable:
- what we read (the focused window's title), what we don't (keystrokes, screen contents);
- a button that triggers the system prompt and opens the right System Settings pane (`x-apple.systempreferences:com.apple.preference.security?Privacy_Accessibility`);
- re-check every few seconds while the panel is open, and update when granted.

### Signing

macOS ties the Accessibility grant to the code signature. Unsigned or ad-hoc-signed builds lose it on every update ([decision D5](README.md#3-decisions)). Note it in the README and in the onboarding panel.

## 3. Idle

`user-idle`'s macOS backend reads `HIDIdleTime` from `IOHIDSystem` (`user-idle-0.6.0/src/macos_impl.rs`); no permission. Keep it. Report `capabilities.idle` = ok (`iokit`).

## 4. Calls

### Microphone

- **Preferred, where available:** `kAudioHardwarePropertyProcessObjectList` with `kAudioProcessPropertyIsRunningInput`, which says which processes are capturing input. It ignores playback, names the processes (so we can exclude Autoclock and things like dictation), and needs no permission. **Check which macOS version introduced these properties** in Apple's `AudioHardware.h` before relying on them (reports say 14.2 or 14.4); gate them on that version.
- **Fallback:** for every audio device (`kAudioHardwarePropertyDevices`), read `kAudioDevicePropertyDeviceIsRunningSomewhere`. That property is **device-wide**, so a USB headset (one device with input and output) reads as running while only music plays, which would be a false call. Count only devices that have input streams and **no** output streams, and list "combined input/output devices on older macOS" as a known limit.
- No permission and no orange dot either way: no audio is read.
- Known gap: some Bluetooth mics read as inactive through the device-level property. Process objects cover that where available.
- Crates: `objc2-core-audio` / `coreaudio-sys`, or a few lines of raw FFI.

### Camera

- CoreMediaIO: for every device from `kCMIOHardwarePropertyDevices`, read `kCMIODevicePropertyDeviceIsRunningSomewhere` with `CMIOObjectGetPropertyData`. Same signal as the green menu-bar dot; no permission.
- Raw FFI (no maintained crate is known). **Poll** on the tick; don't use property listeners, which are buggy on macOS 12.

### Wiring

Replace the "unsupported" module in `meeting.rs:126-137` with a macOS one; `SUPPORTED`/`supported()` true when the CoreAudio query works. Unit-test the decision functions (device list + flags → in call, own-PID exclusion) on Linux with plain data.

## 5. Icons

Two bugs in today's code (`icon.rs:142-216`):
1. It's given the bundle path (`/Applications/Slack.app`), but `find_app_bundle` starts from its **parent** (`icon.rs:170-178`), so it never finds the `.app`.
2. Every request writes the same temp file `/tmp/autoclock_icon_{pid}.png` (`icon.rs:156`), while `/icon` runs on `spawn_blocking` (`http_api.rs:1269-1271`), so two requests at once overwrite each other.

After §2, `process_path` is the **executable**, and that's what `icon_data_url` receives (through the app → path map in `http_api.rs`). So:
1. Walk up from the executable to the enclosing `.app`. The existing `find_app_bundle` does this correctly once it's given an executable rather than a bundle.
2. Call `NSWorkspace.sharedWorkspace.iconForFile(bundlePath)` → `NSImage` → `NSBitmapImageRep` → PNG, via `objc2-app-kit`.

That removes `sips` and the shared temp file, and handles asset-catalog icons (`CFBundleIconName`) that the `.icns` walk misses. `/icon` runs on `spawn_blocking`; wrap the AppKit calls in an autorelease pool there, and if `iconForFile` turns out to need the main thread, hop to it with `run_on_main_thread`.

## 6. Waveform

[Decision D4](README.md#3-decisions): no real levels on macOS (they need the Microphone permission and show the orange dot). Show a gentle fixed animation while in a call. Leave `call_audio.rs`'s non-Windows module flat, and do the animation in the pill's frontend when `in_meeting` is true and levels are unavailable.

## 7. Tray and autostart

- Tray: use a template image (`icon_as_template(true)`) so the menu-bar icon follows light and dark mode. This needs a **new monochrome tray asset** (black on transparent); the current coloured icon won't work as a template.
- Autostart: keep the LaunchAgent mode. macOS 13+ shows a "Background Items Added" notice; mention it in the README.

## 8. CI

Add `macos-latest` to `daemon-tests.yml`. If building the full Tauri app is too slow there, at least `cargo test` and `cargo clippy` the daemon crate. `release.yml` builds `universal-apple-darwin`, so every new macOS crate must build for both `x86_64-apple-darwin` and `aarch64-apple-darwin`.

## 9. Done when

1. Checks pass on Linux; every commit passes on its own.
2. Every macOS decision function has unit tests that run on Linux.
3. `daemon-tests.yml` includes `macos-latest` (it will run once the branch is pushed).
4. The macOS section of [`testing-checklist.md`](testing-checklist.md) is written, ready for a real Mac.
5. The final report lists, for each macOS item, whether it was unit-tested, compiled, or untested.
6. Windows and Linux unchanged by this phase.
