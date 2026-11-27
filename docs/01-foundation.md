# Phase 1: Foundation

**Goal:** stop the Linux build from recording wrong data, make the app say honestly what it can and can't detect, add the one cross-OS app identifier later phases need, and make the pill behave on Wayland. No new OS backends yet.

**Depends on:** [setup](00-setup.md). **Effort:** 1.5–2 days (capabilities, focus cleanup, the web banner and the display backend together).

---

## 1. Stop recording nameless focus rows

### Problem

On GNOME Wayland, `active_win_pos_rs::get_active_window()` returns `Ok` with an empty app name, empty title and PID 0 whenever a native Wayland app has focus. `ActiveWinProbe::current()` (`collector.rs:95-114`) turns that into `Some(FocusInfo { app: "", title: "", process_path: None })`, and the collector stores it as a real focus event. The timeline and the AI prompt then see time spent in an app with no name.

### Change

In `ActiveWinProbe::current()`, normalise the result with a small pure function:

```rust
/// Turns a raw probe result into FocusInfo, or None when it can't be
/// attributed to any app.
fn normalise_focus(app: &str, title: &str, path: &Path) -> Option<FocusInfo>
```

Rules:
1. `app` blank (empty or whitespace) **and** `path` empty → `None` (no focus).
2. `app` blank but `path` non-empty → `Some`, with `app` set to the path's file name (for example `code`). Never store an empty `app`.
3. Otherwise → `Some` with the values as given.

`None` already means "no focus" everywhere in the collector (`FocusTracker`, `collector.rs:61-71`), so nothing downstream changes.

### Windows

`active-win-pos-rs` on Windows always returns a non-empty app name (the file's FileDescription) and a process path for a real window, so rule 3 always applies and Windows results don't change. Say so in the commit message, and keep the rule platform-neutral rather than `cfg`-gated.

### Tests

- Blank app, empty path → `None`.
- Blank app, real path → `Some` with the file name as `app`.
- Whitespace-only app, empty path → `None`.
- A normal app → unchanged.

---

## 2. One app identifier across OSes

Add to `FocusInfo` (`collector.rs:9-13`):

```rust
/// Linux: the .desktop file id. macOS: the bundle id. Windows: None.
pub app_id: Option<String>,
```

In this phase it is always `None`; phase 3 fills it on Linux and phase 7 on macOS (see [README §2.2.1](README.md#221-one-app-identifier-across-oses)). Update every constructor, including the tests' fakes (`collector.rs:613`, `966-1191` and others), with `app_id: None`. Don't store it in the database yet.

---

## 3. Report what is actually detected

### Problem

- `meeting::supported()` is a compile-time constant. On Linux it is `true` (`meeting.rs:107`) even when `pactl` is missing, as on this machine. `/timeline` passes it on as `meeting_detection` (`http_api.rs:722`, `774`), the web app trusts it (`generate-clocks-button.tsx:63`), and a day with broken detection reads as "no calls". `meeting.rs:15-19` says this must never happen.
- There is no signal at all for focus, window titles or idle. When they don't work, the web app shows nothing or zeros.

### Design

Add `src/capabilities.rs`:

```rust
#[derive(Serialize, Clone, Debug, PartialEq)]
#[serde(tag = "status", rename_all = "snake_case")]
pub enum Capability {
    Ok { backend: String },
    Limited { backend: String, reason: String },
    Unavailable { reason: String },
}

#[derive(Serialize, Clone, Debug)]
pub struct Capabilities {
    pub focus: Capability,
    pub window_title: Capability,
    pub idle: Capability,
    pub calls: Capability,
}
```

How each one is decided **in this phase** (later phases replace these with their real backends):

| Capability | How it's decided now | Expected on this machine |
|---|---|---|
| `focus` | **From the environment, not from probe results**, so it can't flap when an XWayland app (or the pill itself) has focus. Linux with `WAYLAND_DISPLAY` set and not KDE (`XDG_CURRENT_DESKTOP` doesn't contain `KDE`) → `Limited { backend: "xwayland-ewmh", reason: "Only X11 apps are tracked on this desktop. Native Wayland apps need the Autoclock GNOME extension (coming soon)." }`. Linux without Wayland, Windows, macOS → `Ok` (`active-win-pos-rs`) | `limited` |
| `window_title` | Same as `focus` on Linux. macOS → `Limited` ("Titles need the Screen Recording or Accessibility permission"). Windows → `Ok` | `limited` |
| `idle` | Runtime: `Ok` once `seconds_idle()` has returned `Some` in the last 30 s; `Unavailable` after 15 consecutive `None` results (30 s at the 2 s tick) | `unavailable` ("Idle time isn't available: GNOME 50 removed the X11 screensaver extension") |
| `calls` | Linux: runtime check that the `pactl` binary exists on `PATH` and its last run succeeded. Windows: always `Ok` (`windows-consent-store`), unchanged. macOS: `Unavailable` ("Call detection isn't supported on macOS yet") | `unavailable` ("pactl isn't installed") |

Rules:
- The runtime history for `idle` and `calls` lives in `AppState`, so one failed call doesn't flip the flag and a working one recovers it.
- Reasons are short sentences a user can act on.
- `meeting::supported()` becomes a runtime function on Linux. On Windows its result must stay `true`.

### API

- `GET /status`: add `capabilities`.
- `GET /timeline` and the paged timeline: keep `meeting_detection: bool` for compatibility (`true` only when `capabilities.calls` is `ok`), and add `capabilities`.
- `GET /settings`: add `capabilities`.

Update `apps/web/lib/api.ts` (the `TimelineResponse` type around line 167 and the status and settings types) and the e2e fake daemon (`apps/web/e2e/fake-daemon.ts:51`).

### Web app

- A banner component in `components/dashboard/`, modelled on `safari-banner.tsx`, shown when any capability is `unavailable` or `limited`. It lists each one with its reason (limited ones in a softer style), and can be dismissed for the session.
- **Calls:** in `day-review.tsx`, the meetings section (around lines 161 and 342) shows meetings only when there are some. When `capabilities.calls` isn't `ok`, show a line "Call detection: unknown on this device" there instead of showing nothing.
- **Idle:** when `capabilities.idle` isn't `ok`, the timeline (`timeline.tsx`) shows a one-line note "Idle time unknown on this device" above the lane.
- `generate-clocks-button.tsx:63`: keep passing `detection`, now from `capabilities.calls`. Check whether the AI prompt needs to say "idle unknown" when `idle` isn't `ok`; add it if so.

### Tests

- Rust: the `idle`/`calls` history (flips after 15 failures, recovers after one success), the environment-based `focus` decision for each OS/session combination, the serialisation shape (`{"status":"limited","backend":…,"reason":…}`), and the routes returning `capabilities` (follow the existing `tower::ServiceExt::oneshot` route tests in `http_api.rs`).
- Web: unit tests for the banner's decisions; update `insights.test.ts` and the e2e fake for the new field.

---

## 4. The pill on Wayland

### Problem

Native Wayland doesn't let clients position their own windows or ask to stay above others. Under Wayland, `tao` (Tauri's window layer) silently ignores `set_position` and `set_always_on_top` (tauri#14913, and tested here with GTK). That breaks:
- docking at top centre and restoring the saved position (`lib.rs:44-59`, `311-345`);
- the "Reset pill position" tray item;
- placing the pairing window under the pill (`lib.rs:222-234`);
- `skipTaskbar`, so the pill shows in Alt-Tab and the dock.

Under XWayland all of these work (tested: position honoured, `_NET_WM_STATE_ABOVE` and `_NET_WM_STATE_SKIP_TASKBAR` set). Mutter keeps the pill just below the top bar (y = 32 here), which is fine.

### Change

Restrict **GTK in this process only** to the X11 backend, with `gdk::set_allowed_backends("x11")`. Don't set the `GDK_BACKEND` environment variable: child processes inherit it, so `tauri-plugin-opener` (xdg-open, which starts the browser) and anything else Autoclock launches would also be forced onto X11.

- Add `gdk = "0.18"` under `[target.'cfg(target_os = "linux")'.dependencies]` (0.18.2 is already in `Cargo.lock`). `gdk::set_allowed_backends` needs no initialised GTK, but must run **before** tao calls `gtk::init()`.
- Add a new `pub mod platform` in `lib.rs` with `prefer_xwayland()`, called at the very top of `run()` (or of `main()`), before the Tauri builder.
- `prefer_xwayland()` restricts the backend when **all** of these hold:
  1. `WAYLAND_DISPLAY` is set (Wayland session);
  2. `DISPLAY` is set (XWayland available);
  3. `GDK_BACKEND` is **not** set (the user's choice wins);
  4. `AUTOCLOCK_NATIVE_WAYLAND` is not `1` (opt-out).
- Put that decision in a pure function of the four values and test it.
- Store the choice in a `OnceLock` and log it **after** `init_logging()` has run in `run()`, so the line isn't lost.
- If XWayland turns out to be missing at runtime, GTK fails to open a display and the app exits with an error. That's intended: a loud failure beats a pill that silently doesn't work.

### Known costs (write them in the README in phase 6)

- With GNOME's `scale-monitor-framebuffer` setting on (as on this machine), X11 apps are blurry at **any** scale above 1, not only fractional ones, unless the experimental `xwayland-native-scaling` feature is enabled. This machine runs one monitor at scale 1.0, so this can't be seen here.
- The pill can't float above a full-screen window: Mutter doesn't put "above" windows over a focused full-screen one.
- The AppImage's GTK hook may set `GDK_BACKEND` itself (tauri#15781). Then rule 3 skips our change (fine), but the `AUTOCLOCK_NATIVE_WAYLAND` opt-out can't work in the AppImage. Note it.
- Multi-monitor and HiDPI docking maths can't be checked on this machine (one monitor at 1.0). Report them as unverified.

### Tests

- The decision function, for every combination of the four inputs.
- By hand: see "Done when".

---

## 5. Out of scope for this phase

New idle, focus, call or icon backends (phases 2–5); packaging (phase 6); macOS (phase 7).

## 6. Done when

On this machine:

1. `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings` and `cargo test` pass in `apps/desktop/src-tauri`; `bun run lint`, `bun run check`, `bun run test` and `bun run build` pass in `apps/web`. Each commit passes on its own.
2. `bun run tauri dev` starts the app, and the log says which display backend was chosen (`x11 via XWayland`).
3. The pill sits at the top centre. `xprop -name Autoclock _NET_WM_STATE` (or the pill's window id, see [setup §5](00-setup.md#window-position-and-stacking-phase-1)) lists `_NET_WM_STATE_ABOVE` and `_NET_WM_STATE_SKIP_TASKBAR`.
4. After switching between apps for a minute (open and focus a few windows with `xdg-open` or by launching them), this returns `0`:
   ```bash
   sqlite3 ~/.local/share/autoclock/events.sqlite "select count(*) from events where kind='focus' and trim(coalesce(app,''))=''"
   ```
5. This shows `capabilities` with `focus: limited`, `window_title: limited`, `idle: unavailable`, `calls: unavailable`, each with a reason:
   ```bash
   curl -s -H "Authorization: Bearer $(cat ~/.config/autoclock/token)" http://127.0.0.1:3456/status
   ```
6. The web app shows the banner listing those four, "Call detection: unknown on this device" in the day review, and the idle note on the timeline.
7. **(human only)** Drag the pill, restart the app: it comes back where you left it. Click other windows: it stays on top. It isn't in Alt-Tab.
8. No file under `cfg(target_os = "windows")` changed, and nothing outside the repo was touched.
