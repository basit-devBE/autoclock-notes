# Linux and macOS support: the plan

This folder is the working plan for making the Autoclock desktop app work properly on Linux and macOS. Windows is the reference: it works today and must keep working exactly as it does.

It was built from two independent research reports written against `1abf973` (both called `docs/cross-platform-plan.md`), and the key claims were re-checked on the development machine on 2026-11-12.

| File | What it covers |
|---|---|
| [`README.md`](README.md) | This overview: where things stand, the target design, the decisions, the phases and the rules every phase follows |
| [`00-setup.md`](00-setup.md) | Build dependencies, running the app on Linux, and the commands used to check things by hand |
| [`01-foundation.md`](01-foundation.md) | Phase 1: stop recording bad data, report what can't be detected, keep the pill on top |
| [`02-linux-idle.md`](02-linux-idle.md) | Phase 2: idle time and input activity on Linux |
| [`03-linux-focus.md`](03-linux-focus.md) | Phase 3: the active window and its title on Linux, including the GNOME Shell extension |
| [`04-linux-calls.md`](04-linux-calls.md) | Phase 4: microphone and camera detection on Linux |
| [`05-linux-icons-and-names.md`](05-linux-icons-and-names.md) | Phase 5: app icons, app names, Do Not Track and the AI prompt on Linux and macOS |
| [`06-linux-packaging.md`](06-linux-packaging.md) | Phase 6: `.deb`, AppImage, autostart, tray fallback, CI and the README |
| [`07-macos.md`](07-macos.md) | Phase 7: everything on macOS |
| [`08-linux-waveform.md`](08-linux-waveform.md) | Phase 8 (optional): the live call waveform on Linux |
| [`testing-checklist.md`](testing-checklist.md) | Manual checks per platform, run at the end of each phase |

---

## 1. Where things stand

### The development machine

- Ubuntu 26.04.1 LTS, GNOME Shell 50.1, **Wayland only**. GNOME 50 removed the X11 session, so `/usr/share/xsessions` does not exist. Ubuntu users can no longer log in to X11 at all.
- XWayland is available (`DISPLAY=:0`), so X11 apps still run inside the Wayland session.
- PipeWire 1.6 with `pipewire-pulse`. `pactl` (from `pulseaudio-utils`) is **not** installed, but `pw-dump` is.
- Tray icons work, because Ubuntu enables `ubuntu-appindicators@ubuntu.com`. Stock GNOME (for example Fedora) has no tray without an extension.
- There is no Mac and no Windows machine. macOS and Windows code can only be reviewed, unit-tested on Linux, and compiled in CI.

### What the app does on this machine today (`1abf973`)

| Area | Code today | Result on Ubuntu 26.04 / GNOME 50 Wayland |
|---|---|---|
| Active window and title | `ActiveWinProbe` (`collector.rs:95-114`) via `active-win-pos-rs` 0.10 | Returns `Ok` with an **empty** app name, title and PID for every native Wayland app. The collector stores that as a real focus event, so the log fills with nameless rows. XWayland apps (for example VS Code) are still seen |
| Idle time | `UserIdleProbe` (`collector.rs:132-138`) via `user-idle` 0.6 | Always errors: XWayland on GNOME 50 lacks the `MIT-SCREEN-SAVER` extension. The user is **never idle**, and no input-activity buckets are written |
| Microphone | `meeting.rs:103-122` runs `pactl list short source-outputs` | `pactl` is missing, so it's always `false`, while `meeting::supported()` still says `true`. The web app and the AI prompt are told "no calls" when the truth is "unknown" |
| Camera | Linux returns `false` (`meeting.rs:118-121`) | Never detected |
| Call waveform | Windows only (`call_audio.rs:32-101`) | Flat line |
| App icons | Windows (`icon.rs:21-138`) and macOS (`icon.rs:142-216`) only | No icons |
| The pill | `alwaysOnTop`, `skipTaskbar`, saved position (`tauri.conf.json:21-24`, `lib.rs:311-345`) | Native Wayland ignores window positioning and "keep above", so the pill can't be placed, docked or kept on top, and it shows in Alt-Tab |
| Tray | `TrayIconBuilder` (`lib.rs:386-511`) | Works on Ubuntu; absent on stock GNOME |
| Autostart | `tauri-plugin-autostart` | Works, with small bugs (unquoted `Exec=`, never re-checked) |
| Data paths | `directories` crate (`paths.rs:20`) | Fine: `~/.local/share/autoclock`, `~/.config/autoclock` |

### What macOS does today

Never run, but from reading the code:
- Active app works, but window titles come back empty without the Screen Recording permission, and `process_path` is the `.app` bundle rather than the executable.
- Idle works (`user-idle` reads `HIDIdleTime`).
- Call detection is switched off (`meeting.rs:126-137`, `SUPPORTED = false`).
- Icons have two bugs: the bundle lookup starts one level too high, and every request shares one `/tmp` file.
- The pill draws an opaque rectangle (no `macOSPrivateApi`), shows a Dock icon, and doesn't follow the user into other Spaces or full-screen apps.

### What already helps

The code already isolates each OS dependency:
- `FocusProbe` (`collector.rs:28`), `IdleProbe` (`collector.rs:121`) and `MeetingProbe` (`collector.rs:142`) are traits with fakes in the tests.
- `meeting.rs`, `call_audio.rs`, `icon.rs` and `pill_topmost.rs` already split per OS with `#[cfg]` modules.

So most of the work is new implementations behind existing seams, not restructuring.

---

## 2. The target design

### 2.1 Probe chains

Each capability gets a small **chain of backends**, tried in order at startup:

```
FocusProbe   Linux:  GNOME extension (D-Bus) → KWin (kdotool) → X11 / XWayland (EWMH)
             macOS:  NSWorkspace (app) + Accessibility (title)
             Windows: unchanged (active-win-pos-rs)

IdleProbe    Linux:  Mutter IdleMonitor (D-Bus) → ext-idle-notify-v1 (Wayland) → XScreenSaver (x11rb)
             macOS:  unchanged (user-idle, HIDIdleTime)
             Windows: unchanged (user-idle)

MeetingProbe Linux:  PipeWire registry (mic + camera nodes) + /proc fd scan (camera)
             macOS:  CoreAudio (mic) + CoreMediaIO (camera)
             Windows: unchanged (registry consent store)
```

The first backend that answers wins. While a **lower-priority** backend is in use, the chain re-probes the higher ones every 5–10 s (or watches D-Bus `NameOwnerChanged` / `ExtensionStateChanged`), so it returns to the best backend quickly after a screen lock or a GNOME Shell restart. A backend failing for less than 2 minutes is reported as "no data right now" (`None`), not as a capability change, so the banner doesn't flap.

### 2.2 Capability status

Every probe reports whether it actually works, at runtime, not at compile time:

```rust
#[serde(tag = "status", rename_all = "snake_case")]
pub enum Capability {
    Ok { backend: String },                      // e.g. "mutter-idle-monitor"
    Limited { backend: String, reason: String }, // works for some windows only, e.g. "only X11 apps are tracked"
    Unavailable { reason: String },              // e.g. "pactl not installed and PipeWire not reachable"
}

pub struct Capabilities {
    pub focus: Capability,        // which app is in front
    pub window_title: Capability, // its title (macOS needs a permission; GNOME needs the extension)
    pub idle: Capability,
    pub calls: Capability,
}
```

`/status`, `/timeline` and `/settings` expose it. The web app shows "unknown" and a short reason instead of zeros whenever something is unavailable, and a softer note when it is limited. This replaces today's `meeting_detection: bool`, which is a compile-time constant; the API keeps that field for compatibility until the web app has moved over.

### 2.2.1 One app identifier across OSes

`FocusInfo` gets one new field in phase 1, used by every later phase:

```rust
/// A stable, OS-level identity for the app, used for icons and matching.
/// Linux: the .desktop file id (e.g. "org.gnome.Nautilus.desktop").
/// macOS: the bundle id (e.g. "com.tinyspeck.slackmacgap").
/// Windows: None (the exe name already does this job).
pub app_id: Option<String>,
```

Phase 3 fills it on Linux, phase 7 on macOS. There is no separate `bundle_id` field.

### 2.3 What must never happen

- A focus row with an empty app name. No focus is `None`, not an empty app.
- "No calls" reported when call detection doesn't work. It must be "unknown".
- Any change in behaviour on Windows.
- Any new permission prompt that isn't explained to the user first.

---

## 3. Decisions

These are the defaults the phases are written against. Change them here first if you disagree; the affected phase lists what changes.

| # | Question | Decision | Why |
|---|---|---|---|
| D1 | How do we get the active window on GNOME Wayland? | **Ship our own GNOME Shell extension** (about 60 lines of GJS) and also read the third-party "Focused Window D-Bus" extension if it is already installed | GNOME blocks every other route (tested). Our own extension avoids depending on someone else's release cycle and exposes exactly what we need, including the `.desktop` app id for icons. One research run proved this approach works in a headless GNOME Shell 50 |
| D2 | Native Wayland or XWayland for the pill? | **XWayland by default** in Wayland sessions, with `AUTOCLOCK_NATIVE_WAYLAND=1` to opt out | Native Wayland can't position the pill or keep it on top (tested, and confirmed in tauri#14913). XWayland can (tested) |
| D3 | macOS window titles | **Accessibility permission**, with an explained prompt. Without it, track app names only | Screen Recording also works but asking a time tracker to "record your screen" reads much worse |
| D4 | Live call waveform | **macOS: none**, use a gentle fixed animation during calls. **Linux: optional, last phase** | Real levels need a mic permission on macOS and real capture streams on Linux. Not worth it for an animation in a privacy-focused tracker |
| D5 | macOS signing and notarisation | **Out of scope** for the coding phases; documented as a release prerequisite | Needs an Apple Developer account (about $99 a year). Without it, the Accessibility grant is lost on every update |
| D6 | Main Linux package | **`.deb` for Ubuntu**, AppImage for everything else | A `.deb` can depend on PipeWire and install the GNOME extension system-wide; the updater only handles AppImage |
| D7 | Linux crate choices | `zbus` (D-Bus), `pipewire` with a `libpulse-binding` fallback (audio), `x11rb` (X11), `wayland-client` + `wayland-protocols` (Wayland), `freedesktop-desktop-entry` + `freedesktop-icons` + `resvg` (icons), `gdk` (already in `Cargo.lock` as 0.18.2) for choosing the display backend | Pure Rust where possible; `zbus` and `gdk` are already in `Cargo.lock` |
| D8 | Names for the GNOME extension and its D-Bus API | UUID **`autoclock@jdboachie-at.github.io`**. Object path **`/io/github/jdboachie_at/Autoclock/FocusedWindow`**. Interface **`io.github.jdboachie_at.Autoclock.FocusedWindow1`** | Based on the repo owner `jdboachie-at`, a domain the project controls through GitHub Pages. D-Bus names can't contain hyphens, hence `jdboachie_at`. The UUID can't change later without every user re-enabling the extension. Every file uses exactly these names |
| D9 | Do Not Track on Windows | **Unchanged.** Windows keeps matching the display name with `.exe` stripped. Exe, app-id and bundle-id matching is added **on Linux and macOS only** | Rule 2: Windows behaviour must not change |

---

## 4. The phases

Each phase ships on its own, and leaves the app better than before. Linux comes first because it can be tested on this machine.

| # | Phase | Main outcome | Rough effort |
|---|---|---|---|
| 0 | [Setup](00-setup.md) | The app builds and runs on this machine | 30 min (manual) |
| 1 | [Foundation](01-foundation.md) | No more bad data; the app says what it can't detect; the pill stays on top | 1.5–2 d |
| 2 | [Linux idle](02-linux-idle.md) | Idle time and the activity meter work on GNOME, KDE, wlroots and X11 | 1.5–2 d |
| 3 | [Linux focus](03-linux-focus.md) | The right app and title for every window on GNOME Wayland | 3–4 d |
| 4 | [Linux calls](04-linux-calls.md) | Calls detected from the mic and camera, without `pactl` | 2–3 d |
| 5 | [Icons and names](05-linux-icons-and-names.md) | Icons on Linux; names that match across OSes | 2–2.5 d |
| 6 | [Packaging](06-linux-packaging.md) | A `.deb` that installs and runs; autostart, tray fallback, README | 1–1.5 d |
| 7 | [macOS](07-macos.md) | macOS code for the pill, focus, calls and icons, tested as far as Linux allows | 4–6 d (+ a real Mac to finish) |
| 8 | [Linux waveform](08-linux-waveform.md) (optional) | A real waveform during calls on Linux | 2–3 d |

Dependencies:
- Phase 1 comes first (it adds `Capability` and `FocusInfo.app_id`).
- Phases 2 and 4 can be done in any order after 1.
- Phase 3 comes before 5, because Linux icons and matching use the `app_id` the extension provides.
- Phase 6 needs 2–5: it packages the extension (3), drops `libxss-dev` (2), and adds the PipeWire and Pulse build dependencies (4).
- Phase 7 only needs 1. Its macOS matching in phase 5 terms (bundle ids) works once phase 7 fills `app_id` on macOS; until then phase 5's macOS matching is code with unit tests only.
- Phase 8 needs 4.

---

## 5. Rules for every phase

Every phase follows these:

1. **Work in your own checkout only.** Commit on your current branch. Never edit, commit or log anything outside the repository.
2. **Windows must not change.** Don't edit code under `cfg(target_os = "windows")` unless a phase says so. If shared code changes, show why Windows behaviour is the same.
3. **Linux first, verified on this machine.** Every Linux claim in a final report must say whether it was run here, unit-tested, or only reasoned about. Checks marked **(human only)** need a log-out, `sudo`, or a person at the keyboard: an agent runs the scripted equivalent next to them and reports the human check as "not run".
4. **macOS is unit-tested logic plus review.** Keep platform glue thin; put the decisions (parsing, matching, state) in plain functions that run on Linux in `cargo test`.
5. **Tests:** every new decision function gets unit tests. The collector's OS calls stay untested by design (`apps/desktop/README.md`, "Test conventions"); cover them with the manual checks in [`testing-checklist.md`](testing-checklist.md).
6. **Checks before every commit** (run them locally: CI's `daemon-tests.yml` only runs `cargo test --lib`, with no fmt or clippy, until phase 6 adds them): `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` and `cargo test` in `apps/desktop/src-tauri`; `bun run lint`, `bun run check`, `bun run test` and `bun run build` in `apps/web` when the web app changes. Each commit must pass on its own.
7. **No new permission prompt without an explanation** shown to the user first.
8. **Small commits**, conventional messages (`feat(desktop): …`, `fix(web): …`), no AI or co-author lines, no pushing.
9. **Final report** for each phase: what changed and why, what was run with its output, what was checked by hand on this machine and what was seen, and what couldn't be verified.
