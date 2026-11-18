# APVTS Parameter Reference

The BRAUN AS 42 implements **38 automatable parameters** managed via JUCE's `AudioProcessorValueTreeState` (APVTS). Every parameter is exposed to host DAWs (Ableton Live, Logic Pro, Cockos Reaper, FL Studio, Bitwig, Cubase) for sample-accurate automation, MIDI controller mapping, and preset state serialization.

> **Canonical Waveform Enum (`braun::WaveformType` in `Wavetables.h`):**  
> `0: Felt` · `1: Sine` · `2: Saw` · `3: Square` · `4: CS80` · `5: Triangle` · `6: Warm`

---

## Parameter Inventory Summary

| Section | Parameter Count | Core Functionality |
| :--- | :--- | :--- |
| **Felt Piano** | 6 | Physical hammer impact, spruce soundboard resonance, una corda damping, sympathetic bloom, core timbre |
| **Drone 1 (Tonic)** | 11 | Continuous oscillator pitch, West-Coast wavefolding, 24 dB ladder filter, sub-Hertz beating, detuning, LFO, sub-bass mode |
| **Drone 2 (Harmony)** | 10 | Companion oscillator pitch, wavefolding, ladder filter, beating, detuning, LFO, dual waveforms |
| **Tape Delay** | 5 | Cross-coupled polyrhythmic 3:2 delay times, normalized feedback, mix, wow/flutter, Butterworth tone |
| Shimmer Reverb | 5 | 8-line FDN tank mix, $RT_{60}$ decay time, air damping, +12 st pitch shift shimmer amount, infinite freeze latch |
| **Master** | 1 | Transparent master output gain driving soft-knee peak limiter |
| **Total** | **38** | **Complete APVTS Automatable Parameter Set** |

---

## 1. Felt Piano (6 Parameters)

The felt piano engine physically models Harold Budd's signature soft pedal acoustic piano across 24 polyphonic voices.

| Parameter ID | Display Name | Value Range | Default | Skew / Step | Units | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `felt_volume` | Felt Piano Volume | 0.00 – 1.00 | 0.80 | 0.01 | Linear | Output gain of felt piano voice engine |
| `felt_decay` | Felt Piano Decay | 0.20 – 3.50 | 1.00 | 0.01 | Seconds | Natural string decay time and dynamic release scale |
| `felt_tone` | Felt Piano Tone | 0.00 – 1.00 | 0.62 | 0.01 | Linear | 24 dB/oct una corda lowpass filter cutoff ceiling |
| `felt_hammer` | Felt Piano Hammer | 0.00 – 1.00 | 0.45 | 0.01 | Linear | Velocity-scaled physical hammer transient impact burst level |
| `felt_space` | Felt Sympathetic Resonance | 0.00 – 1.00 | 0.45 | 0.01 | Linear | 512-sample soundboard circulation & open-string coupling depth |
| `felt_waveform` | Felt Piano Waveform | 0 – 4 | 0 | 1 (Int) | Index | Core timbre (`0: Felt`, `1: Sine`, `2: Saw`, `3: Square`, `4: CS80`) |

---

## 2. Drone 1 (11 Parameters)

Drone 1 serves as the tonic foundation oscillator with stabilized sub-bass mode, 15 ms anti-click ON/OFF gating, and West-Coast wavefolding.

| Parameter ID | Display Name | Value Range | Default | Skew / Step | Units | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `drone1_volume` | Drone 1 Volume | 0.00 – 1.00 | 0.55 | 0.01 | Linear | Output gain of tonic microtonal drone bed |
| `drone1_pitch` | Drone 1 Pitch | 20.0 – 1000.0 | 65.41 | 0.01 | Hz | Base fundamental frequency (default: C2) |
| `drone1_fold` | Drone 1 Wavefold | 0.0 – 100.0 | 45.0 | 0.10 | % | West-Coast folding saturation drive & depth |
| `drone1_cutoff` | Drone 1 Cutoff | 50.0 – 8000.0 | 650.0 | Skew 0.35 | Hz | 4-pole 24 dB/octave resonant lowpass ladder filter cutoff |
| `drone1_resonance` | Drone 1 Resonance | 0.5 – 10.0 | 3.5 | 0.10 | Linear | Ladder filter resonant peak intensity |
| `drone1_beat` | Drone 1 Beating | 0.00 – 5.00 | 0.35 | 0.01 | Hz | Continuous sub-Hertz acoustic beating frequency offset |
| `drone1_detune` | Drone 1 Detune | -35.0 – +35.0 | +2.5 | 0.10 | Cents | Fine microtonal detune offset between Osc A and Osc B |
| `drone1_lfo` | Drone 1 LFO | 0.02 – 1.50 | 0.12 | 0.01 | Hz | Slow breathing filter cutoff modulation rate |
| `drone1_waveA` | Drone 1 Wave A | 0 – 6 | 2 (Saw) | 1 (Int) | Index | Primary waveform (`0: Felt`, `1: Sine`, `2: Saw`, `3: Square`, `4: CS80`, `5: Triangle`, `6: Warm`) |
| `drone1_waveB` | Drone 1 Wave B | 0 – 6 | 6 (Warm) | 1 (Int) | Index | Secondary detuned oscillator waveform (`WaveformType` `0–6`) |
| `drone1_isSubBass` | Drone 1 Sub Bass | 0.0 – 1.0 | 0.0 | 1.0 (Bool) | Toggle | Stabilized sub-bass mode with 15 Hz HPF, monofication & +4.6 dB trim |

---

## 3. Drone 2 (10 Parameters)

Drone 2 serves as the harmonic companion oscillator tuned relative to Drone 1.

| Parameter ID | Display Name | Value Range | Default | Skew / Step | Units | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `drone2_volume` | Drone 2 Volume | 0.00 – 1.00 | 0.55 | 0.01 | Linear | Output gain of harmonic microtonal drone bed |
| `drone2_pitch` | Drone 2 Pitch | 20.0 – 1000.0 | 98.00 | 0.01 | Hz | Companion frequency (default: G2, Perfect 5th above C2) |
| `drone2_fold` | Drone 2 Wavefold | 0.0 – 100.0 | 45.0 | 0.10 | % | West-Coast folding saturation drive & depth |
| `drone2_cutoff` | Drone 2 Cutoff | 50.0 – 8000.0 | 850.0 | Skew 0.35 | Hz | 4-pole 24 dB/octave resonant lowpass ladder filter cutoff |
| `drone2_resonance` | Drone 2 Resonance | 0.5 – 10.0 | 3.5 | 0.10 | Linear | Ladder filter resonant peak intensity |
| `drone2_beat` | Drone 2 Beating | 0.00 – 5.00 | 0.65 | 0.01 | Hz | Continuous sub-Hertz acoustic beating frequency offset |
| `drone2_detune` | Drone 2 Detune | -35.0 – +35.0 | -3.2 | 0.10 | Cents | Fine microtonal detune offset between Osc A and Osc B |
| `drone2_lfo` | Drone 2 LFO | 0.02 – 1.50 | 0.12 | 0.01 | Hz | Slow breathing filter cutoff modulation rate |
| `drone2_waveA` | Drone 2 Wave A | 0 – 6 | 3 (Square) | 1 (Int) | Index | Primary waveform (`0: Felt`, `1: Sine`, `2: Saw`, `3: Square`, `4: CS80`, `5: Triangle`, `6: Warm`) |
| `drone2_waveB` | Drone 2 Wave B | 0 – 6 | 5 (Triangle) | 1 (Int) | Index | Secondary detuned oscillator waveform (`WaveformType` `0–6`) |

---

## 4. Polyrhythmic Tape Delay (5 Parameters)

Cross-coupled delay lines in a 3:2 stereo ratio with analog tape saturation and Butterworth tone filtering.

| Parameter ID | Display Name | Value Range | Default | Skew / Step | Units | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `tape_time` | Tape Delay Time | 0.10 – 1.50 | 0.46 | 0.001 | Seconds | Master delay time with continuous slew rate smoothing |
| `tape_feedback` | Tape Delay Feedback | 0.00 – 0.90 | 0.55 | 0.01 | Linear | Normalized cross-coupled regeneration with saturation compensation |
| `tape_mix` | Tape Delay Mix | 0.00 – 1.00 | 0.40 | 0.01 | Linear | Wet/dry balance of polyrhythmic delay return bus |
| `tape_wow` | Tape Delay Wow | 0.00 – 1.00 | 0.45 | 0.01 | Linear | Modulated tape speed flutter and mechanical wow depth |
| `tape_tone` | Tape Delay Tone | 1000.0 – 10000.0 | 3600.0 | 1.0 | Hz | Butterworth head-loss high-cut filter frequency in delay loop |

---

## 5. Celestial Shimmer Reverb (5 Parameters)

High-diffusion 8-line Feedback Delay Network (FDN) with real-time +12 st pitch shifting and infinite freeze recirculation.

| Parameter ID | Display Name | Value Range | Default | Skew / Step | Units | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `shimmer_mix` | Shimmer Reverb Mix | 0.00 – 1.00 | 0.45 | 0.01 | Linear | Wet/dry balance of reverberation tank |
| `shimmer_decay` | Shimmer Reverb Decay | 0.5 – 20.0 | 8.5 | 0.10 | Seconds | Reverberation $RT_{60}$ decay time across 8 FDN delay lines |
| `shimmer_damping` | Shimmer Reverb Damping | 0.00 – 1.00 | 0.60 | 0.01 | Linear | Real-time air absorption and one-pole high-frequency decay shelf |
| `shimmer_amount` | Shimmer Reverb Amount | 0.00 – 1.00 | 0.45 | 0.01 | Linear | Send level into +12 st octave pitch shifter feedback loop |
| `shimmer_freeze` | Shimmer Reverb Freeze | False / True | False | 1.0 (Bool) | Toggle | Infinite recirculation latch with sub-bass highpass & energy limiting |

---

## 6. Master Section (1 Parameter)

Transparent master volume driving a soft-knee 0 dBFS peak limiter.

| Parameter ID | Display Name | Value Range | Default | Skew / Step | Units | Description |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `master_volume` | Master Volume | 0.00 – 1.00 | 0.80 | 0.01 | Linear | Global output level feeding transparent soft-knee master limiter |

---

## DAW Automation, Standalone State & Context Menu Parity

- **Parameter Normalization:** In VST3 and AU formats, hosts receive normalized float values in $[0.0, 1.0]$. The plugin translates these internally using JUCE's `NormalisableRange` formulas with calibrated logarithmic skews for filter frequencies (skew = 0.35).
- **Host Context Menu (`showNativeMenu`):** Right-clicking any rotary knob opens the native host DAW context menu in Reaper, Ableton Live, FL Studio, and Cubase, allowing instantaneous parameter lane arming, MIDI controller binding, and LFO modulation.
- **Wrapper-Aware Serialization:** All 38 parameters serialize losslessly into DAW project files via APVTS XML state chunks and export to user-readable `BRAUN_AS42_PATCH` JSON files. In Standalone desktop mode (`BRAUN_AS42.exe` / `.app`), cold launch restores all 38 continuous/waveform calibrations while disarming `drone1Active`, `drone2Active`, `shimmer_freeze`, and `isPoweredOn` so the application always opens silently.
