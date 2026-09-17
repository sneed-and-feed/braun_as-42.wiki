# DAW & Hardware MIDI Setup Guide

The BRAUN AS 42 seamlessly connects to external hardware MIDI keyboards, DAWs, and standalone audio environments.

---

## 1. Hardware MIDI Controller Setup

### Web Audio & Browser Mode
The web version of AS 42 includes native **Web MIDI API** integration:
1. Connect any USB or Bluetooth MIDI controller to your computer, Mac, or iPad before or after opening the web app.
2. The instrument automatically requests MIDI permissions and listens to all incoming MIDI ports on all channels.
3. No configuration menus or driver mappings needed.

### Features Supported via Hardware MIDI
- **Note On / Note Off**: Full 128-note MIDI range dynamically mapped to the active modal scale.
- **Velocity Sensitivity**: Key velocity scales both attack amplitude and acoustic hammer noise brightness.
- **Pitch Bend**: $\pm 2$ semitone pitch wheel deflection with smooth continuous interpolation.
- **Sustain Pedal (MIDI CC 64)**: Pressing the sustain pedal holds all ringing chimes and drones in an authentic acoustic damper-lift state.
- **Modulation Wheel (MIDI CC 1)**: Modulates tape delay wow/flutter depth or shimmer mix.

---

## 2. DAW Installation & Formats

### Windows (x64)
- **Precompiled Package**: Download `BRAUN_AS42-vX.X.X-Windows-x64.zip` from **[GitHub Releases](https://github.com/sneed-and-feed/braun_as-42/releases)**.
- **VST3 Path**: Copy `BRAUN_AS42.vst3` into:
  ```
  C:\Program Files\Common Files\VST3\
  ```
- **Standalone App**: Run `BRAUN_AS42.exe` directly for low-latency ASIO/WASAPI monitoring.

### macOS (Universal Apple Silicon & Intel)
- Build from source via CMake to produce native universal binaries.
- **Audio Unit (AUv2)**: Copy `BRAUN_AS42.component` into:
  ```bash
  ~/Library/Audio/Plug-Ins/Components/
  ```
- **VST3**: Copy `BRAUN_AS42.vst3` into:
  ```bash
  ~/Library/Audio/Plug-Ins/VST3/
  ```
- **Standalone App**: Run `BRAUN_AS42.app` with CoreAudio.

### Linux (Ubuntu, Debian, Fedora, Arch)
- **VST3**: Copy `BRAUN_AS42.vst3` into:
  ```bash
  ~/.vst3/
  ```
- **Standalone Binary**: Run `./BRAUN_AS42` directly with ALSA, JACK, or PipeWire.

---

## 3. Host Integration Notes

- **Ableton Live & FL Studio**: Load `BRAUN AS 42` on a MIDI/Instrument track. Route your MIDI controller to the track input.
- **Apple Logic Pro**: Insert on an Instrument track under **AU Instruments → Braun → BRAUN AS-42 (Stereo)**.
- **Cockos Reaper & Bitwig Studio**: Full sample-accurate parameter automation across all 22 APVTS parameters.
