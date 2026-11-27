# Autoclock: Linux and macOS support plan

A phased plan for making the Autoclock desktop time tracker work properly on Linux and macOS, with Windows kept exactly as it is.

The plan covers idle detection, the active window and its title (including a GNOME Shell extension for Wayland), microphone and camera detection for calls, app icons and names, packaging (`.deb`, AppImage, autostart, tray fallback) and macOS permissions. Each phase has its own document with the design, the files to change and the checks that prove it works.

Start with [`docs/README.md`](docs/README.md) for the overview, the decisions and the order of the phases. [`docs/00-setup.md`](docs/00-setup.md) lists the build dependencies and the commands for checking things by hand, and [`docs/testing-checklist.md`](docs/testing-checklist.md) has the manual checks for each platform.

Verified against Ubuntu 26.04 with GNOME Shell 50 on Wayland.
