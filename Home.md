# BRAUN AS 42 · Ambient Generative Synthesizer

> *"Good design is as little design as possible."*  
> — Dieter Rams

Welcome to the official **BRAUN AS 42** documentation and knowledge base.

The AS 42 is a Dieter Rams functionalist digital-analog ambient instrument and microtonal drone synthesizer. Inspired by **Harold Budd**, **Brian Eno**, and the **Elta Solar 42n**, the instrument merges physically-modeled 24-voice felt piano acoustics, dual-oscillator microtonal drones, Poisson point-process generative clouds, and vintage tape delay with celestial shimmer reverb.

The instrument runs 100% client-side via the **[Live Web Audio Showcase](https://sneed-and-feed.github.io/)** (Safari, Chrome, Edge, Firefox, iOS, and Android) and ships as native **Audio Unit (AUv2)**, **VST3**, and **Standalone** desktop applications for macOS, Windows, and Linux.

---

## Precompiled Releases & Distribution (Current: v1.5.1)

| Platform | Format | Release Package | Status |
| :--- | :--- | :--- | :--- |
| **Web Browser** | Web Audio & Web MIDI | [🌐 Live Web Showcase](https://sneed-and-feed.github.io/) | Zero-install, 100% client-side |
| **Windows x64** | VST3 & Standalone (.exe) | [💾 BRAUN_AS42-v1.5.1-Windows-x64.zip](https://github.com/sneed-and-feed/braun_as-42/releases/download/v1.5.1/BRAUN_AS42-v1.5.1-Windows-x64.zip) | Precompiled v1.5.1 Release |
| **Windows x64** | VST3 Plugin Only | [💾 BRAUN_AS42-v1.5.1-VST3-Windows-x64.zip](https://github.com/sneed-and-feed/braun_as-42/releases/download/v1.5.1/BRAUN_AS42-v1.5.1-VST3-Windows-x64.zip) | Standalone VST3 bundle |
| **macOS Universal** | AUv2, VST3, Standalone | [💾 BRAUN_AS42-v1.5.1-macOS-Universal.zip](https://github.com/sneed-and-feed/braun_as-42/releases/download/v1.5.1/BRAUN_AS42-v1.5.1-macOS-Universal.zip) | Apple Silicon (M1–M4) & Intel x86_64 |
| **Linux** | VST3 & Standalone | [CMake Build Guide](Compiling-from-Source) | Native JUCE GUI & ALSA/JACK/PipeWire |

---

## Quick Navigation

| Document | Description |
| :--- | :--- |
| **[Performance & Playing Guide](Performance-and-Playing-Guide)** | How to play chimes, trigger 12 Harold Budd / Vangelis chord clusters, shape microtonal drones, engage generative rain, and latch freeze. |
| **[DAW & Hardware MIDI Setup](DAW-and-Hardware-MIDI-Setup)** | Connecting USB/Bluetooth MIDI controllers, mapping sustain pedals, host context menu parity, and DAW setup across all 38 APVTS parameters. |
| **[APVTS Parameter Reference](APVTS-Parameter-Reference)** | Comprehensive reference table of all 38 automatable APVTS parameters across Felt Piano, Drones, Tape Delay, Shimmer, and Master. |
| **[Synthesis Engine & Acoustics](Synthesis-Engine-and-Acoustics)** | Deep dive into felt piano physical modeling, spruce soundboard modal filter (~135 Hz), drone wavefolding, and freeze recirculation. |
| **[Compiling from Source](Compiling-from-Source)** | Multi-platform CMake build guide for Windows (WebView2), macOS (Universal AU/VST3), Linux, and the 600-test verification suite. |

---

## The 4-Deck Performance Architecture

```text
+-----------------------------------------------------------------------------------------+
|  [POWER ON] (Top-right orange switch initializes audio engine & Web Audio context)      |
|                                                                                         |
|  1. CHIMES & KEYS     2. CHORD CLUSTERS       3. TWIN DRONES        4. TAPE & SHIMMER   |
|  Keys [A] to [']      Keys [1] to [=]         [DRONE 1] [DRONE 2]   [TAPE MIX]          |
|  or click & glissando (12 Harold Budd chords) [MIDI TRACK] on/off   [SHIMMER MIX]       |
|  11 modal scale notes Strum: SLOW/FAST/BLOCK  Quick-Snap buttons    [SPACEBAR] = FREEZE |
+-----------------------------------------------------------------------------------------+
```

### Complete Audio Signal Flow Architecture

```text
  [Key/Chime Strips] ────> [Felt Piano Physical Model] ───┐
                             │ • Hammer Transient Burst   │
                             │ • Spruce Soundboard ~135Hz │
                             │ • 24dB Una Corda Damping   │
                             │ • Sympathetic Bloom        │
                                                          ├──> [Tape Delay] ──> [Shimmer Reverb] ──> [Master Limiter] ──> Out
  [Twin Drone Oscillators] > [Ladder Filter & Wavefolder] ┘      │ 3:2 Ratio        │ 8-Line FDN Tank   │ Soft-Knee
    • Drone 1 (Tonic/Sub)    • Transcendental Fold               │ Wow & Flutter    │ +12st Shimmer     │ Transparent 0dBFS
    • Drone 2 (Harmony)      • Sub-Hertz Beating (0-5 Hz)        │ 75Hz HPF/3.6kHz  │ Freeze Recirc.    │
    • Quick-Snap Tuning      • 15ms De-Click Active Gate         └──────────────────┴───────────────────┘
```

### 1. Serene Harmonic Chime Strip
Single-row computer keyboard keys (`A` through `'`) or touch/mouse glissandi map to 11 harmonic modal scale degrees across octaves 3–5 (with `Z, X, C, V` voicing deep bass chimes). Because every note is dynamically quantized to the active modal scale, **there are zero discordant notes**—every combination produces resonant, consonant ambient melody.

### 2. Harold Budd Chord Clusters & 4-Way Strum Switch
Keys `1` through `=` voice 12 curated harmonic chord clusters (including *Pavilion Suspended*, *Plateaux Major 9*, *Ethereal 11th*, *Lydian Cascade*, *Blade Runner*, and *Tears in Rain*). The 4-position `STRUM` hardware switch (`SLOW` 120 ms, `MED` 50 ms, `FAST` 20 ms, `INSTANT` 0 ms) shapes voice articulation over ambient beds.

### 3. Twin Microtonal Drones & Dieter Rams Quick-Snap Tuning
Two continuous drone oscillators provide an organic, hypnotic foundation. Dedicated Quick-Snap buttons (`SUB BASS`, `DEEP TONIC`, `PERFECT 5TH`, `BEATING UNISON`) lock into resonant harmonic intervals instantly without pitch hunting. With `MIDI TRACK` engaged, drones track piano chord roots automatically with smooth 40 ms portamento and 200 ms anti-pop exponential release gating.

### 4. Brian Eno Generative Rain & Spacebar Freeze
The Harold Budd Poisson point-process engine drops gentle ambient notes with continuously varying intervals, filtered through vintage tape delay with tape wow/flutter and lush octave-up shimmer reverb. Tapping `SPACEBAR` locks the reverb into **Infinite Freeze**, suspending the ambient cloud while you improvise solo chime melodies over top.

---

## Release Milestones & Architecture Evolution (v1.3.4 – v1.5.1)

### v1.5.1: Minimize/Reopen State Persistence, Click-Free Power-Off With Drones & Race-Free Tail Guard
- **Minimize/Reopen & `UIExtendedState` Persistence:** Enabled `withKeepPageLoadedWhenBrowserIsHidden()` so minimizing/hiding the Standalone or VST3 window never unloads WebView2 to `about:blank`, guarded cold-DOM `applyPreset('DEFAULT', { emitToNative: false })`, persisted all 16 non-APVTS extended UI settings across editor reopen & DAW sessions, and wired `masterDrive` (`TAPE DRIVE`) to C++ `MasterLimiterDsp.tapeWarmth`.
- **Click-Free 45 ms Hermite Power-Off With Active Drones:** Removed steady-state `drone1Active` / `drone2Active` power re-waking in `processBlock()`, added a 45 ms $C^1$ Hermite power-off ramp and 15 ms power-on ramp with deferred `dspEngine.reset()` at silence, held a 50 ms VST3/AU tail until fade completion, and certified **600 core automated tests** (522 JS + 78 C++ across 4 suites).

### v1.5.0: Standalone Silent Cold-Boot Guard, Click-Free Drone Gate & Ultra-SR FDN Scaling
- **Standalone Silent Cold-Boot Guard:** Resolved Windows/Desktop Standalone auto-sounding bug where closing `BRAUN_AS42.exe` with active drones or freeze caused `StandalonePluginHolder` state reload to trigger Power Auto-Wake on the next cold launch. Standalone cold boot now preserves all 38 user parameter calibrations while strictly disarming Drone 1, Drone 2, Shimmer Freeze, and Standby power; VST3/AU DAW sessions continue to recall active drones and power faithfully.
- **15 ms Click-Free Drone Gate & Multi-Steal Hygiene:** Added `OnePoleSmoother` active-gate ramping on Drone 1/2 ON/OFF transitions, pre-aligned inactive drone smoothers, preserved `mStealFreq` across mid-steal re-triggers in `FeltPianoVoice`, cleared per-voice biquads at zero-gain steal troughs, and eliminated the CC 1 mod-wheel discontinuity.
- **Ultra-High Sample Rate FDN & Lifecycle Hardening:** Dynamically scaled power-of-two FDN capacity for 192 kHz / 384 kHz+ hosts, added dynamic `getTailLengthSeconds()`, hardened `WebResourceManager` against path traversal, and certified **592 core automated tests** (519 JS + 73 C++ across 4 suites).

### v1.4.0 – v1.4.3: RB-26 Shimmer Modernization, Transcendental Caching & Native Presets
- **RB-26 Shimmer Reverb Modernization:** Golden-ratio `TailModulator`, dual true-stereo Hann-windowed pitch shifters with 4-point Hermite interpolation, and transient bloom ducking keeping attack pitch drift below $3.1\text{ cents}$.
- **Real-Time CPU Optimizations & Native Programs:** Eliminated >330,000 per-second redundant transcendental calls across Shimmer Freeze and Solar Drone voices, added balanced mono bus downmixing, and implemented all 4 native JUCE factory programs with bidirectional discrete WebView2 sync.

### v1.3.8 – v1.3.9: Calibrated Freeze Recirculation & Sub-Bass Protection
- **Continuous Freeze Recording & Smooth Unfreeze:** Restored continuous rolling freeze buffers (`387 ms` L / `491 ms` R) with `freezeFb = 0.988`, 75 Hz sub-bass roll-off, C1 soft limiting bounded by $\le 0.88$, and 200 ms click-free unfreeze release.

### v1.3.4 – v1.3.7: Sub-Bass Stabilization, Predictable Voice Stealing & Host Context Menus
- **6-Pillar Sub-Bass Stabilization:** 15 Hz DC highpass, stereo monofication, Butterworth damping ($Q = 0.7071$), 140 Hz lowpass ceiling, soft-knee saturation (+4.6 dB trim), and 25 ms Hann crossfade dips.
- **DAW Host Context Menu Parity (`showNativeMenu`) & Dual Native/Web GUI:** Full right-click host automation lane and MIDI-learn menus alongside non-destructive WebView2 / Native JUCE mode switching.

---

## Legal Homage & Sibling Workstation

> **Legal Homage Notice:** Not affiliated with Braun GmbH. Dieter Rams inspired design homage. Published by Sneed's Feed & Seed Ltd.

The AS 42 is the companion instrument to the **[BRAUN RB-26 Master Studio Reverberator](https://github.com/sneed-and-feed/braun_rb-26)**, forming a cohesive functionalist ambient synthesis and spatialization workstation.
