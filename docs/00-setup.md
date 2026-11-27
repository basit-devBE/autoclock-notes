# 00. Setup: building and running on Linux

Do this once on the development machine before phase 1. Installing system packages needs `sudo`, so a person has to run these commands.

## 1. System packages

Tauri 2's Linux prerequisites, plus what the later phases need:

```bash
sudo apt update
sudo apt install build-essential curl wget file pkg-config \
  libwebkit2gtk-4.1-dev libxdo-dev libssl-dev \
  libayatana-appindicator3-dev librsvg2-dev \
  libpipewire-0.3-dev libpulse-dev libdbus-1-dev libxss-dev libclang-dev \
  sqlite3
```

| Package | Needed for |
|---|---|
| `libwebkit2gtk-4.1-dev`, `libxdo-dev`, `libssl-dev`, `librsvg2-dev` | Tauri itself |
| `libayatana-appindicator3-dev` | The tray icon |
| `libxss-dev` | `user-idle` (still used until phase 2 removes it on Linux) |
| `libdbus-1-dev` | `active-win-pos-rs`'s KDE path (until phase 3); not needed by `zbus` |
| `libpipewire-0.3-dev`, `libclang-dev` | The `pipewire` crate (phase 4); it generates bindings with `bindgen`, which needs libclang |
| `libpulse-dev` | The `libpulse-binding` fallback (phase 4), for systems whose audio runs on PulseAudio (for example Ubuntu 22.04) |
| `sqlite3` | Checking the event database by hand in the "done when" lists |

Already on this machine and used by the phase 4 checks: `pw-record`, `pw-dump`, `ffmpeg`, `gst-launch-1.0`.

Check:

```bash
pkg-config --modversion webkit2gtk-4.1 gtk+-3.0 libpipewire-0.3 dbus-1 ayatana-appindicator3-0.1
```

Every line should print a version.

## 2. Bun

The repo uses Bun for both apps (`bun.lock` at the root).

```bash
curl -fsSL https://bun.sh/install | bash
exec $SHELL -l
bun --version
```

## 3. Rust

`rustup` with the stable toolchain (Cargo 1.97 is installed). Add `clippy` and `rustfmt` if missing:

```bash
rustup component add clippy rustfmt
```

## 4. Build and run

From the repo root:

```bash
bun install
```

Desktop app (debug build, opens the pill):

```bash
cd apps/desktop
bun run tauri dev
```

Web app (separate terminal):

```bash
bun --cwd apps/web dev
```

A debug daemon accepts the dev web app's origin. Quit any installed Autoclock first so port 3456 is free.

Where the app keeps its data on Linux (handy for checks):

| What | Path |
|---|---|
| Events database | `~/.local/share/autoclock/events.sqlite` (table `events`: `id, ts, kind, app, title`, plus later columns) |
| API token | `~/.config/autoclock/token` |
| Logs | `~/.local/share/autoclock/` |

Calling the local API (every route except pairing needs the token):

```bash
curl -s -H "Authorization: Bearer $(cat ~/.config/autoclock/token)" http://127.0.0.1:3456/status
```

Daemon tests only:

```bash
cd apps/desktop/src-tauri
cargo test
cargo clippy --all-targets -- -D warnings
```

## 5. Checking things by hand

These commands show what the OS reports, independently of Autoclock. Use them to confirm a phase works, or to tell an Autoclock bug from an OS limitation.

### Session

```bash
echo "$XDG_SESSION_TYPE $XDG_CURRENT_DESKTOP $WAYLAND_DISPLAY $DISPLAY"
gnome-shell --version
```

Expected here: `wayland ubuntu:GNOME wayland-0 :0`, `GNOME Shell 50.1`.

### Idle time (phase 2)

```bash
gdbus call --session --dest org.gnome.Mutter.IdleMonitor \
  --object-path /org/gnome/Mutter/IdleMonitor/Core \
  --method org.gnome.Mutter.IdleMonitor.GetIdletime
```

Prints `(uint64 N,)` in milliseconds. Run it twice without touching anything: it should grow. Move the mouse and run it again: it should be small.

### Focused window (phase 3)

Without an extension, GNOME refuses both of these. That is expected, and it is why phase 3 ships one:

```bash
gdbus call --session --dest org.gnome.Shell --object-path /org/gnome/Shell \
  --method org.gnome.Shell.Eval 'global.display.focus_window.get_title()'
# → (false, '')
gdbus call --session --dest org.gnome.Shell --object-path /org/gnome/Shell/Introspect \
  --method org.gnome.Shell.Introspect.GetWindows
# → AccessDenied
```

Which apps run under XWayland (only those are visible to X11 tools):

```bash
xprop -root _NET_CLIENT_LIST
```

### Microphone and camera (phase 4)

PipeWire capture streams and cameras. Match `media.class` exactly: this machine also has a `Stream/Input/Audio/Internal` node (Bluetooth), which is not an app capturing the mic.

```bash
pw-dump | python3 -c 'import json,sys
for o in json.load(sys.stdin):
    p=(o.get("info") or {}).get("props") or {}
    c=p.get("media.class","")
    if c in ("Stream/Input/Audio","Video/Source"):
        print(o["id"], c, (o.get("info") or {}).get("state"), p.get("application.name"), p.get("node.name"), p.get("stream.capture.sink"))'
```

Test captures for each case (nothing is kept; the camera ones switch the camera light on for 10 s):

```bash
timeout 20 pw-record /dev/null                                     # mic: must count as a call
timeout 20 pw-record -P '{ stream.capture.sink=true }' /dev/null   # speaker capture: must NOT count
timeout 10 ffmpeg -f v4l2 -i /dev/video0 -f null -                 # camera opened directly (/proc scan)
timeout 10 gst-launch-1.0 pipewiresrc target-object=<camera node.name from pw-dump> ! fakesink   # camera through PipeWire
```

Processes holding the camera open:

```bash
find /proc/[0-9]*/fd -lname '/dev/video*' 2>/dev/null
```

### Window position and stacking (phase 1)

Only works for X11/XWayland windows:

```bash
xprop -name Autoclock _NET_WM_STATE   # should list _NET_WM_STATE_ABOVE and _NET_WM_STATE_SKIP_TASKBAR
```

If the pill's window has a different title, find it with `xprop -root _NET_CLIENT_LIST` and `xprop -id <id> WM_NAME`. Skip-taskbar is what keeps it out of Alt-Tab and the dock.

### GNOME extensions (phase 3)

The extension's names are fixed by [decision D8](README.md#3-decisions): UUID `autoclock@jdboachie-at.github.io`, object `/io/github/jdboachie_at/Autoclock/FocusedWindow`, interface `io.github.jdboachie_at.Autoclock.FocusedWindow1`.

```bash
gnome-extensions list --enabled
gnome-extensions info autoclock@jdboachie-at.github.io
gsettings get org.gnome.shell enabled-extensions
gsettings get org.gnome.shell disable-user-extensions   # must be false, or no user extension loads
journalctl --user -f -o cat /usr/bin/gnome-shell        # extension errors show up here
gdbus call --session --dest org.gnome.Shell \
  --object-path /io/github/jdboachie_at/Autoclock/FocusedWindow \
  --method io.github.jdboachie_at.Autoclock.FocusedWindow1.Get
```

GNOME Shell only scans extension folders at login. A freshly installed extension is invisible to `org.gnome.Shell.Extensions` (its info is empty) until the next log-in, so it can't be enabled through that API; enabling it means adding the UUID to the `enabled-extensions` setting (what `gnome-extensions enable` does), then logging out and in.

## 6. Testing a GNOME Shell extension without logging out

On Wayland, GNOME Shell only loads a newly installed extension after you log out and back in. For development, run a second GNOME Shell in a window. GNOME 50's `gnome-shell` has a `--devkit` flag for this, but it needs the `mutter-devkit` viewer, which is **not installed here** (`which mutter-devkit`). It is probably in the `mutter-dev-bin` package (`apt-cache` lists it; contents unverified):

```bash
dbus-run-session gnome-shell --devkit --wayland
```

Install the extension into `~/.local/share/gnome-shell/extensions/autoclock@jdboachie-at.github.io/` first; the nested shell picks it up on start. Apps launched with that nested shell's `WAYLAND_DISPLAY` appear inside it. If `--devkit` isn't available, use the headless shell below, or log out and back in.

For automated checks, a headless shell works without touching your real session. Everything has to run **inside one** `dbus-run-session`, because the shell, its settings and the test client must share that private bus. Phase 3 turns this into `scripts/test-gnome-extension-headless.sh`:

```bash
UUID=autoclock@jdboachie-at.github.io
T=$(mktemp -d)
mkdir -p "$T/data/gnome-shell/extensions/$UUID" "$T/config" "$T/runtime"
cp apps/desktop/gnome-extension/$UUID/* "$T/data/gnome-shell/extensions/$UUID/"
chmod 700 "$T/runtime"

XDG_DATA_HOME="$T/data" XDG_CONFIG_HOME="$T/config" XDG_RUNTIME_DIR="$T/runtime" \
dbus-run-session -- bash -c '
  gsettings set org.gnome.shell enabled-extensions "[\"'"$UUID"'\"]"
  gnome-shell --headless --virtual-monitor 1280x800 --wayland-display=wayland-test &
  sleep 5
  WAYLAND_DISPLAY=wayland-test gnome-text-editor &
  sleep 3
  gdbus call --session --dest org.gnome.Shell \
    --object-path /io/github/jdboachie_at/Autoclock/FocusedWindow \
    --method io.github.jdboachie_at.Autoclock.FocusedWindow1.Get
  kill %1 %2
'
rm -rf "$T"
```

The `gdbus` call should print the text editor's title, `app_id` and PID. Adjust the sleeps if the shell is slow to start.

## 7. Things this machine can't check

- macOS: no Mac. Use unit tests on Linux and the `macos-latest` CI job (once the branch is pushed to a fork).
- Windows: no Windows machine. The `windows-latest` CI job covers it.
- KDE Plasma, Sway or Hyprland, and X11 sessions: not installed. Note them as unverified, or test in a VM.
