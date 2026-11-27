# Phase 8 (optional): The live call waveform on Linux

**Goal:** during a call, the pill's waveform moves with real audio levels on Linux, as it does on Windows.

**Depends on:** phase 4 (it must exclude its own streams). **Effort:** 2–3 days. Optional: skip it if the privacy cost below isn't worth it.

---

## 1. Background

On Windows, `call_audio.rs:32-101` reads `IAudioMeterInformation::GetPeakValue` on the default mic and speakers. That reads the device's meter without opening a stream, so Windows doesn't list Autoclock as using the mic (`call_audio.rs:6-7`). Other OSes leave the waveform flat (`call_audio.rs:103-112`).

Linux has no equivalent. Reading a level means opening a capture stream.

## 2. Design

Only while `in_meeting()` is true:
- open a low-rate (for example 8 kHz mono) PipeWire capture stream on the **default source** (the user's voice);
- open one on the **default sink's monitor** (`stream.capture.sink = true`, the other people);
- compute only the peak of each buffer (what `pavucontrol`'s meters do with `PA_STREAM_PEAK_DETECT`); never store, send or log samples;
- close both streams as soon as the call ends.

Mark both streams with a property Autoclock owns (for example `application.name = "Autoclock meter"`) and its PID, so phase 4's detection excludes them. Otherwise Autoclock would detect its own meter as a call and never stop.

Feed the peaks into the same state `call_audio` updates on Windows, so the pill's frontend doesn't change.

Crate: `pipewire` (already added in phase 4), or `libpulse-binding`.

## 3. Privacy cost

- These are real capture streams. GNOME's privacy indicator will probably show the microphone as in use, and may list Autoclock, during calls. **Test before shipping.** Metering only the speaker side might avoid the indicator, but that hasn't been verified.
- The README's privacy text says no stream is opened. On Linux that would no longer be true; update it to say exactly what's opened, when, and that samples are never kept.

## 4. Tests

- Unit: peak computation over sample buffers; the open/close state machine driven by `in_meeting()` changes; the exclusion property is set.
- By hand: join a test call; the waveform moves when you speak and when the other side speaks; it goes flat and the streams close when the call ends (`pw-dump` shows them gone); phase 4 still reports the call correctly (not stuck "in a call" because of the meter).

## 5. Done when

1. The waveform moves during a call on this machine, and the meter streams disappear when the call ends.
2. Call detection ignores the meter streams.
3. The GNOME privacy indicator behaviour is recorded in the README.
4. Checks pass; each commit passes on its own; Windows and macOS unchanged.
