# Manual testing checklist

Run the relevant sections at the end of each phase, and all of them before a release. Write down the date, the OS and desktop, and the result of each line in the phase's final report. A line that wasn't run is reported as "not run", never as passing.

Setup and the helper commands are in [`00-setup.md`](00-setup.md).

---

## Linux: GNOME on Wayland (this machine)

Record first: `echo "$XDG_SESSION_TYPE $XDG_CURRENT_DESKTOP"`, `gnome-shell --version`.

### Start-up and the pill (phase 1)
- [ ] `bun run tauri dev` starts without errors; the log says which display backend was chosen (XWayland).
- [ ] The pill appears at the top centre, just under the top bar.
- [ ] Click another window: the pill stays on top.
- [ ] Drag the pill, quit, restart: it comes back where you left it.
- [ ] Tray → "Reset pill position": it moves back to the top centre.
- [ ] The pill doesn't appear in Alt-Tab or the dock.
- [ ] Pairing: the pairing window opens under the pill.
- [ ] With `AUTOCLOCK_NATIVE_WAYLAND=1`, the app runs as a native Wayland window (positioning won't work; that's expected).

### Honest reporting (phase 1)
- [ ] `/status` lists `capabilities` with a backend or a reason for each of focus, window title, idle and calls.
- [ ] The web app's banner lists exactly the capabilities that are unavailable.
- [ ] Unavailable call detection shows "unknown", not "0 calls".
- [ ] No focus rows with an empty app name in the raw data view.

### Idle and activity (phase 2)
- [ ] Leave the mouse and keyboard alone for 2+ minutes: an idle interval appears; it ends when you move the mouse.
- [ ] While typing, input-activity buckets appear.
- [ ] `capabilities.idle` = ok, `mutter-idle-monitor`.

### Focus and titles (phase 3)
- [ ] Extension not installed: the app says how to install it; XWayland apps (for example VS Code) are still tracked.
- [ ] `scripts/test-gnome-extension-headless.sh` passes (scriptable).
- [ ] **(human only)** Install with `scripts/install-gnome-extension.sh`, log out and in: `gnome-extensions info autoclock@jdboachie-at.github.io` says it's enabled and active.
- [ ] **(human only)** Switch between Files, Ptyxis, GNOME Terminal, Settings, Firefox and VS Code: each shows with the right name and window title.
- [ ] **(human only)** Lock and unlock the screen: tracking resumes within about 10 s and the banner doesn't flash.
- [ ] Change a window's title (for example open a different file in the editor): the new title is recorded.
- [ ] Disable the extension: the app falls back and the banner says why.
- [ ] `journalctl --user -o cat /usr/bin/gnome-shell` shows no errors from the extension.

### Calls (phase 4)
- [ ] `timeout 20 pw-record /dev/null`: counted as a call within a tick or two.
- [ ] `timeout 20 pw-record -P '{ stream.capture.sink=true }' /dev/null`: **not** a call.
- [ ] `timeout 10 ffmpeg -f v4l2 -i /dev/video0 -f null -`: counted as a call (camera, `/proc` scan).
- [ ] `timeout 10 gst-launch-1.0 pipewiresrc target-object=<camera node.name> ! fakesink`: counted as a call (camera, PipeWire).
- [ ] **(human only)** A browser test call with the mic, then the camera: both counted.
- [ ] During a call with no typing for 2+ minutes: not marked idle.
- [ ] `capabilities.calls` = ok, `pipewire`, with `pactl` still not installed.

### Icons and names (phase 5)
- [ ] `/icon` returns a 32×32 PNG for Files, Ptyxis, Settings, Firefox and VS Code (snap) (scriptable).
- [ ] **(human only)** The web app shows those icons, and Slack's if installed.
- [ ] Do Not Track: add `code`; VS Code is no longer tracked. Remove it; tracking resumes.

### Packaging (phase 6)
- [ ] `bun run tauri build --bundles deb appimage` succeeds.
- [ ] `sudo apt install ./Autoclock_*.deb`; the extension is installed system-wide; after enabling and one log-out, every window is tracked.
- [ ] Autostart on: log out and in; Autoclock starts.
- [ ] AppImage: move it after enabling autostart, start it once; autostart is repaired.
- [ ] Right-click the pill: the menu matches the tray.

### Waveform (phase 8, optional)
- [ ] During a call the waveform moves for your voice and the other side's.
- [ ] After the call, `pw-dump` shows no Autoclock streams.
- [ ] Note what GNOME's privacy indicator shows during the call.

---

## Linux: other desktops (not available on this machine)

Run in a VM when possible; otherwise report each line as "not run".

- [ ] **KDE Plasma (Wayland):** idle (`ext-idle-notify`), focus and titles (KWin), calls, icons, pill, tray.
- [ ] **Sway or Hyprland:** idle, focus via foreign-toplevel (if built), calls; the pill (no tray expected).
- [ ] **An X11 session** (Xfce or MATE): idle (XScreenSaver), focus (EWMH), calls, icons, pill, tray.
- [ ] **Stock GNOME without the AppIndicator extension** (Fedora): no tray; the pill's right-click menu works; the hint is shown once.

---

## macOS (needs a real Mac)

Record: macOS version, Intel or Apple silicon, signed or unsigned build.

### Pill
- [ ] The pill is transparent (no opaque rectangle).
- [ ] No Dock icon; the menu-bar icon follows light and dark mode.
- [ ] The pill follows you to other Spaces and shows over full-screen apps.

### Focus and titles
- [ ] Without Accessibility permission: app names are tracked, titles aren't, and the app explains why.
- [ ] Grant Accessibility from the web app's button: titles start appearing without a restart.
- [ ] `exe_name()` values are executable names (`Slack`), not bundle names (`Slack.app`).

### Idle
- [ ] Idle intervals appear after 2+ minutes without input.

### Calls
- [ ] FaceTime or a browser call with the mic: counted as a call, no permission prompt, no orange dot from Autoclock.
- [ ] Camera on: counted (green dot is the camera app's, not Autoclock's).
- [ ] A Bluetooth headset mic: note whether it's detected, and on which macOS version.

### Icons
- [ ] Icons show for Safari, Slack, VS Code and an app with an asset-catalog icon.
- [ ] Opening the dashboard with many apps at once shows the right icon for each (no mix-ups).

### Autostart
- [ ] Enable it, log out and in: Autoclock starts; note the "Background Items Added" notice.

---

## Windows (regression only; needs a Windows machine or CI)

Nothing here should change. If any line differs from before, it's a bug.

- [ ] CI `windows-latest` job passes.
- [ ] Focus, titles, idle, calls (mic and camera), waveform, icons, the always-on-top pill, tray, autostart all behave as on `1abf973`.
