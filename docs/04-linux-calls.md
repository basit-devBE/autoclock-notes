# Phase 4: Microphone and camera detection on Linux

**Goal:** Autoclock knows when the user is in a call on Linux, from the microphone or the camera, without needing `pactl`, and without mistaking screen recordings or itself for a call.

**Depends on:** phase 1. **Effort:** 2–3 days.

---

## 1. Background

Call detection keeps a session active during calls, where the user listens and talks without touching the keyboard (`meeting.rs:1-7`, and `MeetingAwareIdleProbe` in `collector.rs:159-180`). Calls also go to the AI prompt as "detected call times".

Linux today (`meeting.rs:103-122`):
- **Mic:** runs `pactl list short source-outputs` every tick and counts any line as "in a call".
- **Camera:** always `false`.

Problems:
1. `pactl` isn't installed by default on Ubuntu 26.04 (only `pipewire-pulse` is). Detection silently returns `false`.
2. Every recording stream counts, including captures of the **speaker output**: screen recorders, OBS desktop audio, visualisers. On PipeWire these are also `Stream/Input/Audio`, told apart only by `stream.capture.sink = true` (tested).
3. A process spawn every 2 seconds.
4. No camera.

Windows reads the consent store, which records when any app started and stopped using the mic or camera (`meeting.rs:26-81`). Linux has no equivalent store, so we read the live state instead.

## 2. Microphone: the PipeWire registry

### Rule

The user is using the mic when **any** PipeWire node matches all of:
- `media.class` is **exactly** `Stream/Input/Audio` (not a prefix match: this machine also has a `Stream/Input/Audio/Internal` node from Bluetooth, which isn't an app);
- the node's state is `running`;
- `stream.capture.sink` is not `true` (it isn't capturing the speakers);
- it isn't Autoclock's own stream: `application.process.id` ≠ our PID (matters once phase 8 opens meter streams).

A sturdier version, if the simple rule gives false positives: count a capture stream only when a PipeWire **link** connects it to a node whose `media.class` is `Audio/Source` (a real microphone). That also excludes captures of the speaker monitor without relying on `stream.capture.sink`.

### Crates

- **`pipewire`** (pipewire-rs): connect to the daemon, add a registry listener, and track nodes and their state changes. Event-driven, so no polling and no subprocess. Links `libpipewire-0.3.so.0` (present on Ubuntu) and needs `libpipewire-0.3-dev` + `libclang-dev` to build (see [setup](00-setup.md)).
- **Fallback: `libpulse-binding`**, introspecting source outputs through `pipewire-pulse`, or plain PulseAudio on older systems. Same rule using Pulse's properties. Needs `libpulse-dev` to build (in [setup §1](00-setup.md#1-system-packages) and, in phase 6, CI).
- Don't keep `pactl`.

### Choosing PipeWire or Pulse

**Ubuntu 22.04 runs PulseAudio for audio.** PipeWire still runs there, but only for video. A PipeWire connection succeeds, yet there are no audio nodes, so "PipeWire connected" doesn't mean mic detection works.

- Use PipeWire for audio only when its registry has at least one `Audio/Source` or `Audio/Sink` node.
- Otherwise use the Pulse backend for the mic. PipeWire can still be used for the camera.
- `capabilities.calls` names the backend actually used for audio (`pipewire` or `pulse`).

### Threading

The PipeWire main loop runs on its own thread. It keeps a shared `MicState { active_streams: HashSet<u32> }` updated from registry events. `mic_in_use()` just reads it. If the connection drops (PipeWire restarted), reconnect with a backoff and report `capabilities.calls` unavailable meanwhile.

### Testing the rule

The decision is a pure function over node properties:

```rust
fn is_mic_capture(props: &NodeProps, state: NodeState, own_pid: u32) -> bool
```

Unit-test it with property sets copied from real `pw-dump` output on this machine: a `pw-record` capture (true), a speaker-monitor capture with `stream.capture.sink = true` (false), a suspended stream (false), and our own PID (false).

## 3. Camera: two signals

Apps reach the camera in two ways, so check both:

| Signal | Covers | How |
|---|---|---|
| **PipeWire `Video/Source` node `running`** | Apps using PipeWire or the camera portal: newer Firefox, Flatpak apps | Same registry listener as the mic. The camera here is a `Video/Source` node, `suspended` while unused (tested). Whether it reads `running` while in use wasn't tested (it would have switched the camera on); confirm during this phase |
| **A process holding `/dev/video*` open** | Apps opening the device directly: Chrome by default, Zoom | Scan `/proc/<pid>/fd/*` symlinks for targets starting with `/dev/video`. Only the user's own processes are readable, which is all we need. Tested: finds a process holding `/dev/video0`. Cost about 70–90 ms per full scan in Python; cheaper in Rust |

Details:
- Run the `/proc` scan every 3rd tick (about 6 s), not every tick.
- **Debounce:** count the camera only after two scans in a row, because apps briefly open devices to list them.
- Ignore our own PID.
- Crate: plain `std::fs::read_dir`, or `procfs`.

`camera_in_use()` = PipeWire `Video/Source` running **or** debounced `/proc` match.

## 4. What changes in `meeting.rs`

- Replace the Linux `platform` module (`meeting.rs:103-122`) with one built on the new PipeWire state and the `/proc` scanner.
- `supported()` returns whether the PipeWire (or Pulse) backend is connected, and feeds `capabilities.calls` with the backend name (`pipewire`, `pulse`).
- Keep the public API (`in_call()`, `supported()`) so `CallDeviceProbe` and the rest don't change.
- Leave the Windows module untouched.

## 5. Known limits (write them in the README)

- A muted participant looks the same as an unmuted one: apps keep the stream open either way. That's what we want.
- Some browsers keep the mic open briefly after a call ends; Windows has the same issue.
- Any app holding the mic counts (for example voice notes or dictation), not only calls. GNOME Settings' sound panel probably counts too while its input level meter is showing (unverified).
- Inside Flatpak or a strict snap, neither PipeWire nor `/proc` would be reachable. One more reason to ship a `.deb` and AppImage (phase 6).

## 6. Tests

Unit:
- `is_mic_capture` with the property sets above.
- The camera debounce (one hit → no; two in a row → yes; a gap → resets).
- The `/proc` parser with a fake directory tree (`tempfile`), including unreadable entries.

On this machine (scriptable; each command from [setup §5](00-setup.md#microphone-and-camera-phase-4), checking `in_meeting` with `curl … /status` while it runs):

| Command | Expected `in_meeting` |
|---|---|
| `timeout 20 pw-record /dev/null` | `true` within one or two ticks |
| `timeout 20 pw-record -P '{ stream.capture.sink=true }' /dev/null` | `false` (speaker capture) |
| `timeout 10 ffmpeg -f v4l2 -i /dev/video0 -f null -` | `true` after two scans (camera opened directly) |
| `timeout 10 gst-launch-1.0 pipewiresrc target-object=<camera node.name> ! fakesink` | `true` (camera through PipeWire). Also confirm here, for the first time, that the camera node's state becomes `running` |
| nothing running | `false` |

Plus: `capabilities.calls` is `ok` (`pipewire`) even though `pactl` is still not installed.

**(human only):** join a real browser test call (for example a Google Meet test page) with the mic, then the camera: both detected.

## 7. Done when

1. Checks pass; each commit passes on its own.
2. Every row of the table above gives the expected result on this machine.
3. `pactl` is no longer called anywhere.
4. Windows unchanged; macOS still reports calls as unsupported (phase 7 changes that).
