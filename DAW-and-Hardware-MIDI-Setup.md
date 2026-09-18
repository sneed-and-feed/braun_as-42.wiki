# DAW & Hardware MIDI Setup Guide

The BRAUN AS 42 integrates seamlessly with hardware MIDI keyboards, standard digital audio workstations (DAWs), and standalone performance setups.

---

## 1. Hardware MIDI Controller Setup

### Web Audio & Browser Mode
The web version of AS 42 includes native **Web MIDI API** integration:
1. Connect any USB or Bluetooth MIDI controller to your computer or tablet before or after opening the web app.
2. The instrument automatically requests MIDI permissions and listens to all incoming MIDI ports across all channels.
3. No configuration menus or driver mappings needed.

### Features Supported via Hardware MIDI
- **Note On / Note Off:** Full 128-note MIDI range dynamically mapped to the active modal scale.
- **Velocity Sensitivity:** Key velocity scales attack amplitude, una corda filter opening, and acoustic hammer transient impact brightness.
- **Pitch Bend:** $\pm 2$ semitone pitch wheel deflection with smooth continuous portamento interpolation.
- **Sustain Pedal (MIDI CC 64):** Lifting acoustic dampers holds ringing chimes, activates sympathetic string bloom, and sustains drones in `MIDI TRACK` mode.
- **Modulation Wheel (MIDI CC 1):** Dynamically scales tape delay wow/flutter depth or shimmer mix.

---

## 2. DAW Installation & Formats

### Windows (x64)
- **Precompiled Release Package:** Download `BRAUN_AS42-v1.3.9-Windows-x64.zip` from **[Releases](https://raw.githubusercontent.com/sneed-and-feed/sneed-and-feed.github.io/main/releases/BRAUN_AS42-v1.3.9-Windows-x64.zip)** (or [VST3 Only Package](https://raw.githubusercontent.com/sneed-and-feed/sneed-and-feed.github.io/main/releases/BRAUN_AS42-v1.3.9-VST3-Windows-x64.zip)).
- **VST3 Installation Directory:** Extract `BRAUN_AS42.vst3` into:
  ```text
  C:\Program Files\Common Files\VST3\
  ```
- **Standalone Application:** Run `BRAUN_AS42.exe` directly for low-latency ASIO or WASAPI audio monitoring.

### macOS (Universal Apple Silicon & Intel)
- **Precompiled Release Package:** Download `BRAUN_AS42-v1.3.6-macOS-Universal.zip` from **[GitHub Releases](https://github.com/sneed-and-feed/braun_as-42/releases/download/v1.3.6/BRAUN_AS42-v1.3.6-macOS-Universal.zip)**.
- **Audio Unit (AUv2):** Copy `BRAUN_AS42.component` into:
  ```bash
  ~/Library/Audio/Plug-Ins/Components/
  ```
- **VST3:** Copy `BRAUN_AS42.vst3` into:
  ```bash
  ~/Library/Audio/Plug-Ins/VST3/
  ```
- **Standalone Application:** Move `BRAUN_AS42.app` to `/Applications/`.

### Linux (Ubuntu, Debian, Fedora, Arch)
- **VST3:** Copy `BRAUN_AS42.vst3` into:
  ```bash
  ~/.vst3/
  ```
- **Standalone Binary:** Run `./BRAUN_AS42` directly with ALSA, JACK, or PipeWire.

---

## 3. Host Context Menu Parity (`showNativeMenu`)

Starting in v1.3.5 and stabilized in v1.3.6–v1.3.7, the AS 42 supports full **DAW Host Context Menu Parity**:
- **Right-Click Automation & Modulation:** Right-clicking any rotary knob in supported hosts (Cockos Reaper, Ableton Live, FL Studio, Cubase, Studio One, Bitwig) triggers `getHostContext()->getContextMenuForParameter(param)->showNativeMenu(localPos)`.
- **Native Host Controls:** Instantly configure DAW automation lanes, assign MIDI Learn, link to LFO/macro modulators, or view host parameter mappings.
- **Standalone Fallback:** In standalone mode or unsupported hosts, right-clicking presents a Dieter Rams styled menu offering 1-click Reset to Default, Minimum, Maximum, and direct exact numeric keyboard entry.

---

## 4. Complete APVTS Parameter Architecture (38 Parameters)

The AS 42 exposes **38 automatable APVTS parameters** to host DAWs for sample-accurate parameter automation, hardware controller mapping, and preset serialization.

### 4.1 Felt Piano Section (6 Parameters)

| Parameter ID | Parameter Name | Range | Default | Type | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `felt_volume` | Felt Piano Volume | 0.00 – 1.00 | 0.80 | Float | Output gain of felt piano voice engine |
| `felt_decay` | Felt Piano Decay | 0.20 – 3.50 s | 1.00 s | Float | Envelope decay duration and dynamic release scale |
| `felt_tone` | Felt Piano Tone | 0.00 – 1.00 | 0.62 | Float | 24dB cascaded una corda lowpass filter cutoff ceiling |
| `felt_hammer` | Felt Piano Hammer | 0.00 – 1.00 | 0.45 | Float | Velocity-scaled physical hammer transient impact burst level |
| `felt_space` | Felt Sympathetic Resonance | 0.00 – 1.00 | 0.45 | Float | 512-sample soundboard circulation & open-string coupling depth |
| `felt_waveform` | Felt Piano Waveform | 0 – 4 | 0 (Felt) | Choice | Core acoustic oscillator waveform mode (Felt, Sine, Saw, Sqr, Warm) |

### 4.2 Drone 1 Section (11 Parameters)

| Parameter ID | Parameter Name | Range | Default | Type | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `drone1_volume` | Drone 1 Volume | 0.00 – 1.00 | 0.55 | Float | Output level of tonic microtonal drone bed |
| `drone1_pitch` | Drone 1 Pitch | 20.0 – 400.0 Hz | 65.41 Hz (C2) | Float | Base oscillation frequency |
| `drone1_fold` | Drone 1 Wavefold | 0.0 – 100.0 % | 45.0 % | Float | West-Coast polynomial / transcendental folding saturation drive |
| `drone1_cutoff` | Drone 1 Cutoff | 50 – 8000 Hz | 650.0 Hz | Float | 4-pole 24 dB/octave lowpass ladder filter cutoff |
| `drone1_resonance` | Drone 1 Resonance | 0.5 – 10.0 | 3.5 | Float | Ladder filter resonant peak / self-oscillation intensity |
| `drone1_beat` | Drone 1 Beating | 0.00 – 5.00 Hz | 0.35 Hz | Float | Continuous sub-Hertz acoustic beating frequency offset |
| `drone1_detune` | Drone 1 Detune | -35.0 – +35.0 cents | +2.5 cents | Float | Fine microtonal detune offset between Osc A and Osc B |
| `drone1_lfo` | Drone 1 LFO | 0.02 – 1.50 Hz | 0.12 Hz | Float | Slow breathing filter and wavefold modulation rate |
| `drone1_waveA` | Drone 1 Wave A | 0 – 6 | 2 (Saw) | Choice | Primary oscillator core waveform |
| `drone1_waveB` | Drone 1 Wave B | 0 – 6 | 6 (Warm) | Choice | Secondary detuned oscillator core waveform |
| `drone1_isSubBass` | Drone 1 Sub Bass | 0.0 or 1.0 (Off / On) | 0.0 (Off) | Bool/Float | Stabilized sub-bass mode with 15 Hz HPF, monofication & +4.6 dB trim |

### 4.3 Drone 2 Section (10 Parameters)

| Parameter ID | Parameter Name | Range | Default | Type | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `drone2_volume` | Drone 2 Volume | 0.00 – 1.00 | 0.55 | Float | Output level of harmonic microtonal drone bed |
| `drone2_pitch` | Drone 2 Pitch | 20.0 – 400.0 Hz | 98.00 Hz (G2) | Float | Harmonic companion frequency (default: Perfect 5th above C2) |
| `drone2_fold` | Drone 2 Wavefold | 0.0 – 100.0 % | 45.0 % | Float | West-Coast polynomial / transcendental folding saturation drive |
| `drone2_cutoff` | Drone 2 Cutoff | 50 – 8000 Hz | 850.0 Hz | Float | 4-pole 24 dB/octave lowpass ladder filter cutoff |
| `drone2_resonance` | Drone 2 Resonance | 0.5 – 10.0 | 3.5 | Float | Ladder filter resonant peak / self-oscillation intensity |
| `drone2_beat` | Drone 2 Beating | 0.00 – 5.00 Hz | 0.65 Hz | Float | Continuous sub-Hertz acoustic beating frequency offset |
| `drone2_detune` | Drone 2 Detune | -35.0 – +35.0 cents | -3.2 cents | Float | Fine microtonal detune offset between Osc A and Osc B |
| `drone2_lfo` | Drone 2 LFO | 0.02 – 1.50 Hz | 0.12 Hz | Float | Slow breathing filter and wavefold modulation rate |
| `drone2_waveA` | Drone 2 Wave A | 0 – 6 | 3 (Square) | Choice | Primary oscillator core waveform |
| `drone2_waveB` | Drone 2 Wave B | 0 – 6 | 5 (Triangle) | Choice | Secondary detuned oscillator core waveform |

### 4.4 Polyrhythmic Tape Delay Section (5 Parameters)

| Parameter ID | Parameter Name | Range | Default | Type | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `tape_time` | Tape Delay Time | 0.10 – 1.50 s | 0.46 s | Float | Master delay line duration with continuous slew smoothing |
| `tape_feedback` | Tape Delay Feedback | 0.00 – 0.90 | 0.55 | Float | Normalized cross-coupled regeneration with saturation compensation |
| `tape_mix` | Tape Delay Mix | 0.00 – 1.00 | 0.40 | Float | Wet/dry balance of polyrhythmic delay return bus |
| `tape_wow` | Tape Delay Wow | 0.00 – 1.00 | 0.45 | Float | Pink noise-modulated tape flutter and mechanical wow depth |
| `tape_tone` | Tape Delay Tone | 1000 – 10000 Hz | 3600.0 Hz | Float | Butterworth head-loss high-cut filter frequency in delay feedback loop |

### 4.5 Celestial Shimmer Reverb Section (5 Parameters)

| Parameter ID | Parameter Name | Range | Default | Type | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `shimmer_mix` | Shimmer Reverb Mix | 0.00 – 1.00 | 0.45 | Float | Wet/dry balance of reverberation tank |
| `shimmer_decay` | Shimmer Reverb Decay | 0.5 – 20.0 s | 8.5 s | Float | Reverberation decay time across 8 FDN delay lines |
| `shimmer_damping` | Shimmer Reverb Damping | 0.00 – 1.00 | 0.60 | Float | Real-time air absorption and one-pole high-frequency decay shelf |
| `shimmer_amount` | Shimmer Reverb Amount | 0.00 – 1.00 | 0.45 | Float | Send level into +12st octave pitch shifter feedback loop |
| `shimmer_freeze` | Shimmer Reverb Freeze | False / True | False | Bool | Infinite recirculation latch with sub-bass highpass & energy limiting |

### 4.6 Master Section (1 Parameter)

| Parameter ID | Parameter Name | Range | Default | Type | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `master_volume` | Master Volume | 0.00 – 1.00 | 0.80 | Float | Global output level feeding transparent soft-knee master limiter |

---

## 5. Host Integration Notes

- **Ableton Live & FL Studio:** Insert `BRAUN AS 42` onto a MIDI / Instrument channel. Arm the track for MIDI recording. All 38 parameters appear in the device automation parameter chooser.
- **Apple Logic Pro & GarageBand:** Insert on a Software Instrument track under **AU Instruments → Braun → BRAUN AS-42 (Stereo)**.
- **Cockos Reaper:** Full sample-accurate parameter automation across all 38 APVTS parameters with right-click envelope arming via `showNativeMenu`.
- **Bitwig Studio & Cubase:** Supports VST3 parameter search, per-note expression routing, and remote controls mapping.
- **Hard Real-Time Guarantees:** Audio processing (`processBlock()`) executes with 0 memory allocations, 0 locks, and hardware denormal protection via `ScopedNoDenormals`.
