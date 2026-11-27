# Phase 2: Idle time and input activity on Linux

**Goal:** the user is marked idle, and the input-activity meter works, on every common Linux desktop, starting with GNOME Wayland.

**Depends on:** phase 1 (capabilities). **Effort:** 1.5–2 days.

---

## 1. Background

`UserIdleProbe` (`collector.rs:132-138`) calls `user_idle::UserIdle::get_time()`. On Linux, `user-idle` 0.6 uses the X11 `MIT-SCREEN-SAVER` extension (`user-idle-0.6.0/src/x11_impl.rs`). Two problems:

1. **GNOME 50 removed it from XWayland**, so on this machine every call errors: `extension "MIT-SCREEN-SAVER" missing on display ":0"`. The collector skips the idle block (`collector.rs:534`) and writes no activity buckets (`collector.rs:550-554`).
2. With no X server at all, `user-idle` calls `XOpenDisplay(NULL)` without checking the result, and dereferences a null display (`x11_impl.rs:16-18`).

`user-idle`'s optional `dbus` backend doesn't help. It reads `org.gnome.ScreenSaver.GetActiveTime`, which is how long the screensaver has been on, not how long the user has been idle. It returns 0 here.

The idle value feeds two things through the `IdleProbe` trait (`collector.rs:121-130`):
- `seconds_idle()`: idle detection, wrapped by `MeetingAwareIdleProbe` (`collector.rs:159-180`) so calls count as active;
- `seconds_since_input()`: the per-tick input-activity meter (`collector.rs:379-425`).

So a new backend only has to implement `IdleProbe`; everything else keeps working.

## 2. Backends, in order

| # | Backend | Desktops | How | Crate |
|---|---|---|---|---|
| 1 | **Mutter IdleMonitor** | GNOME (Wayland and X11), Ubuntu, Fedora Workstation | D-Bus: bus `org.gnome.Mutter.IdleMonitor`, object `/org/gnome/Mutter/IdleMonitor/Core`, method `org.gnome.Mutter.IdleMonitor.GetIdletime` → `t` (milliseconds) | `zbus` (blocking API) |
| 2 | **ext-idle-notify-v1** | KDE Plasma 6, Sway, Hyprland, river, other wlroots compositors | Wayland protocol, event-based (`idled` / `resumed`) | `wayland-client` 0.31 + `wayland-protocols` with the `staging` feature |
| 3 | **XScreenSaver** | X11 sessions (Xfce, MATE, Cinnamon, KDE X11) | `XScreenSaverQueryInfo` → `idle` in ms | `x11rb` with the `screensaver` feature |

Pick at startup:
- If the session bus has an owner for `org.gnome.Mutter.IdleMonitor`, use 1.
- Else if `WAYLAND_DISPLAY` is set and the compositor advertises `ext_idle_notifier_v1`, use 2.
- Else if an X server is reachable and offers `MIT-SCREEN-SAVER`, use 3.
- Else: no backend. Report `idle: Unavailable { reason }` and return `None`.

Follow the chain rules in [README §2.1](README.md#21-probe-chains): while on a lower backend, re-probe the higher ones every 5–10 s; a failure shorter than 2 minutes returns `None` without changing `capabilities.idle`.

On Linux, remove `user-idle` entirely. Keep it on macOS and Windows: `[target.'cfg(not(target_os = "linux"))'.dependencies]`.

## 3. Backend details

### 3.1 Mutter IdleMonitor (GNOME)

- Tested on this machine with `gdbus` (see [setup](00-setup.md#idle-time-phase-2)): the value rises with wall-clock time while there's no input. No permission is needed.
- Mutter is the compositor, so it sees input to both Wayland and XWayland apps.
- Call `GetIdletime` from the existing 2 s tick with one blocking session connection, created once and reused. In zbus 5 the timeout is set on the connection: build it with `zbus::blocking::connection::Builder::session()?.method_timeout(Duration::from_millis(500)).build()?`, so a stuck bus can't stall the collector.
- Map: `seconds_idle = ms / 1000`.
- `AddIdleWatch` and `AddUserActiveWatch` exist for an event-based version later; polling is enough now.

### 3.2 ext-idle-notify-v1 (KDE, wlroots)

The protocol has no "how long since input" query. It only says "idle for at least T" (`idled`) and "input happened" (`resumed`). So:

- Bind `ext_idle_notifier_v1` at **version 2 or later** and use `get_input_idle_notification`. Version 1's `get_idle_notification` honours idle inhibitors, so watching a video (which inhibits idle) would never count as idle, unlike on Windows. If the compositor only offers version 1, use `get_idle_notification` and report `capabilities.idle` as `Limited` ("idle is paused while apps such as video players block it").
- Bind `wl_seat`, and register one notification with a short timeout (1000 ms).
- Run the Wayland event queue on a dedicated thread.
- Keep `last_input: Instant`, set on `resumed`. While idle (after `idled`), `seconds_idle = now - (idled_at - 1 s)`; while active, `0`.
- That gives `seconds_since_input` accurate to about a second, which is what the activity meter needs.
- Also note: KDE implements `org.freedesktop.ScreenSaver.GetSessionIdleTime`, which could be used directly as a simpler KDE-only path. It returns `NotSupported` on GNOME (tested).

### 3.3 XScreenSaver (X11)

- `x11rb::connect(None)`; on failure, this backend is unavailable (no null deref).
- Query the extension; if it's missing (as on GNOME 50's XWayland), unavailable.
- `screensaver::query_info(root)` → `ms_since_user_input`.
- Dropping `user-idle` on Linux also lets CI drop `libxss-dev` (`.github/workflows/daemon-tests.yml`, `release.yml`).

## 4. Structure

```
src/idle/mod.rs        IdleBackend trait, chooser, re-check logic, capability reporting
src/idle/mutter.rs     cfg(linux)
src/idle/wayland.rs    cfg(linux)
src/idle/x11.rs        cfg(linux)
```

- `LinuxIdleProbe` implements `IdleProbe` by delegating to the chosen backend.
- In `lib.rs:292`, use `LinuxIdleProbe` on Linux and `UserIdleProbe` elsewhere, still wrapped in `MeetingAwareIdleProbe`.
- Feed the result into phase 1's `capabilities.idle` with the backend name (`mutter-idle-monitor`, `ext-idle-notify`, `xscreensaver`).

## 5. Tests

Unit-testable without an OS:
- The chooser: given which backends report available, picks the right one; falls back after repeated failures; re-checks on the interval.
- The ext-idle-notify state machine: a sequence of `idled` / `resumed` events and clock ticks → expected `seconds_idle` and `seconds_since_input`.
- Millisecond → second conversion and the timeout path (a backend that returns an error → `None`, not 0).

On this machine (scriptable):
- With the app running, compare the app's view with GNOME's: `curl … /status` shows `is_idle` matching `gdbus … GetIdletime` (above 120 s → idle).
- `sqlite3 ~/.local/share/autoclock/events.sqlite "select count(*) from activity"` grows while the app runs.

By hand **(human only)**:
- Leave the mouse and keyboard alone for more than 2 minutes (`IDLE_THRESHOLD_SECS = 120`): the timeline shows an idle interval. Touch the mouse: it ends.
- The activity meter shows input buckets while typing.
- During a call (phase 4 later; for now, `pw-record` doesn't count), idle is still suppressed by `MeetingAwareIdleProbe`.
- `capabilities.idle` reads `ok` with backend `mutter-idle-monitor`.

## 6. Risks

- A GNOME-based desktop that renames the Mutter service (some forks) will fall through to the next backend; that's fine.
- KDE and wlroots paths can't be tested here. Mark them unverified, or test in a VM.

## 7. Done when

1. Checks pass (`fmt`, `clippy -D warnings`, `test`) and every commit passes on its own.
2. On this machine, idle intervals and activity buckets appear in the web app, matching what you actually did.
3. `capabilities.idle` is `ok` (`mutter-idle-monitor`), and the banner no longer lists idle.
4. `user-idle` is gone from Linux builds, and CI no longer installs `libxss-dev`.
5. Windows and macOS code paths unchanged.
