# BRAUN AS 42 · Ambient Generative Synthesizer

> *"Good design is as little design as possible."*  
> — Dieter Rams

Welcome to the official **BRAUN AS 42** documentation and knowledge base.

The AS 42 is an authentic Dieter Rams functionalist digital-analog ambient instrument and microtonal drone synthesizer. Inspired by **Harold Budd**, **Brian Eno**, and the **Elta Solar 42n**, the instrument merges physically-modeled felt piano acoustics, dual-oscillator microtonal drones, Poisson point-process generative clouds, and vintage tape delay with celestial shimmer reverb.

The instrument runs 100% client-side via the **[Live Web Audio Showcase](https://sneed-and-feed.github.io/)** (Safari, Chrome, Edge, Firefox, iOS, and Android) and ships as native **Audio Unit (AUv2)**, **VST3**, and **Standalone** desktop applications for macOS, Windows, and Linux.

---

## Precompiled Releases & Distribution (Current: v1.3.9)

| Platform | Format | Release Package | Status |
| :--- | :--- | :--- | :--- |
| **Web Browser** | Web Audio & Web MIDI | [🌐 Live Web Showcase](https://sneed-and-feed.github.io/) | Zero-install, 100% client-side |
| **Windows x64** | VST3 & Standalone (.exe) | [💾 BRAUN_AS42-v1.3.9-Windows-x64.zip](https://raw.githubusercontent.com/sneed-and-feed/sneed-and-feed.github.io/main/releases/BRAUN_AS42-v1.3.9-Windows-x64.zip) | Precompiled v1.3.9 Release |
| **Windows x64** | VST3 Plugin Only | [💾 BRAUN_AS42-v1.3.9-VST3-Windows-x64.zip](https://raw.githubusercontent.com/sneed-and-feed/sneed-and-feed.github.io/main/releases/BRAUN_AS42-v1.3.9-VST3-Windows-x64.zip) | Standalone VST3 bundle |
| **macOS Universal** | AUv2, VST3, Standalone | [💾 BRAUN_AS42-v1.3.6-macOS-Universal.zip](https://github.com/sneed-and-feed/braun_as-42/releases/download/v1.3.6/BRAUN_AS42-v1.3.6-macOS-Universal.zip) | Apple Silicon (M1–M4) & Intel x86_64 |
| **Linux** | VST3 & Standalone | [CMake Build Guide](Compiling-from-Source) | WebKitGTK & ALSA/JACK/PipeWire |

---

## Quick Navigation

| Document | Description |
| :--- | :--- |
| **[Performance & Playing Guide](Performance-and-Playing-Guide)** | How to play chimes, trigger Harold Budd chord clusters, shape microtonal drones, engage generative rain, and latch freeze. |
| **[DAW & Hardware MIDI Setup](DAW-and-Hardware-MIDI-Setup)** | Connecting USB/Bluetooth MIDI controllers, mapping sustain pedals, host context menu parity, and DAW setup across all 38 APVTS parameters. |
| **[APVTS Parameter Reference](APVTS-Parameter-Reference)** | Comprehensive reference table of all 38 automatable APVTS parameters across Felt Piano, Drones, Tape Delay, Shimmer, and Master. |
| **[Synthesis Engine & Acoustics](Synthesis-Engine-and-Acoustics)** | Deep dive into felt piano physical modeling, spruce soundboard modal filter (~135 Hz), drone wavefolding, and freeze recirculation. |
| **[Compiling from Source](Compiling-from-Source)** | Multi-platform CMake build guide for Windows (WebView2), macOS (Universal AU/VST3), Linux (WebKitGTK), and the 529-test verification suite. |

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
    • Drone 1 (Tonic/Sub)    • Polynomial Drive                  │ Wow & Flutter    │ +12st Shimmer     │ Transparent 0dBFS
    • Drone 2 (Harmony)      • Sub-Hertz Beating (0-5 Hz)        │ 75Hz HPF/3.6kHz  │ Freeze Recirc.    │
    • Quick-Snap Tuning      • Monofied Sub-Bass Ceilings        └──────────────────┴───────────────────┘
```

### 1. Serene Harmonic Chime Strip
Single-row computer keyboard keys (`A` through `'`) or touch/mouse glissandi map to 11 harmonic modal scale degrees across octaves 3–5 (with `Z, X, C, V` voicing deep bass chimes). Because every note is dynamically quantized to the active modal scale, **there are zero discordant notes**—every combination produces resonant, consonant ambient melody.

### 2. Harold Budd Chord Clusters & 4-Way Strum Switch
Keys `1` through `=` voice 12 curated harmonic chord clusters (including *Pavilion Sus*, *Plateaux Maj9*, *Ethereal 11th*, and *Lydian Cascade*). The 4-position `STRUM` hardware switch (`SLOW` 120ms, `MED` 50ms, `FAST` 20ms, `INSTANT` 0ms) shapes voice articulation over ambient beds.

### 3. Twin Microtonal Drones & Dieter Rams Quick-Snap Tuning
Two continuous drone oscillators provide an organic, hypnotic foundation. Dedicated Quick-Snap buttons (`SUB BASS`, `DEEP TONIC`, `PERFECT 5TH`, `BEATING UNISON`) lock into resonant harmonic intervals instantly without pitch hunting. With `MIDI TRACK` engaged, drones track piano chord roots automatically with smooth 40ms portamento and 200ms anti-pop exponential release gating.

### 4. Brian Eno Generative Rain & Spacebar Freeze
The Harold Budd Poisson point-process engine drops gentle ambient notes with continuously varying intervals, filtered through vintage tape delay with tape wow/flutter and lush octave-up shimmer reverb. Tapping `SPACEBAR` locks the reverb into **Infinite Freeze**, suspending the ambient cloud while you improvise solo chime melodies over top.

---

## Release Milestones & Architecture Evolution (v1.3.4 – v1.3.9)

### v1.3.9: Freeze Recirculation Engine Restoration & Release Binaries
- **Buffer Recirculation Restoration:** Eliminated a fatal delay buffer zeroing bug (`std::fill` on index 0 wrap in `ShimmerReverbDsp.h`) that wiped the circular freeze memory every ~0.387s / 0.491s, restoring rich, unbroken ambient sustain in Standalone and VST3 formats.
- **Continuous Rolling Recording:** Ensured freeze delay lines continuously record incoming audio with unity gain (`freezeInGain = 1.0f`) while disengaged, eliminating latency upon latching.
- **Calibrated Freeze Sustain:** Configured `freezeFb` target to 0.988 with `freezeWet = 0.85` and ducked input `freezeInGain = 0.08` for endless ambient pad sustain bounded below 0 dBFS.
- **Natural Clickless Unfreeze:** Slew-smoothed unfreeze transition (`freezeFb -> 0.0f` ~0.05s, `freezeWet -> 0.0f` ~0.08s, `freezeInGain -> 1.0f` ~0.08s) decaying cleanly to silence within 200 ms.
- **UI Toggle Synchronization:** Synchronized freeze status text and toggle state across both Web UI and C++ DSP.

### v1.3.8: Sub-Bass Freeze Trapped Energy Resolution
- **Sub-Bass Roll-off:** Integrated dedicated 75 Hz 2-pole Butterworth highpass filtering on freeze input and cross-coupled recirculation lines, preventing trapped standing waves when freezing deep sub-bass drones (C1 ~32.7 Hz / C2 ~65.4 Hz).
- **Soft Limiting:** Added a smooth C1 soft limiter bounding maximum recirculating energy to $\le 0.88$.
- **Panic Integration:** Linked freeze quenching directly to `releaseAllNotes()` and `panic()`.

### v1.3.7: Rotary Knob Protection & Windows Native Transition
- **Knob Drag NaN Guard:** Restored `startAngle = -140` in UI knob constructor, preventing angle range NaN evaluation and restoring smooth arc rendering and drag mechanics across all parameters.
- **Non-Destructive Native Mode Transition:** Retained `webComponent` in the component hierarchy with collapsed bounds and hidden visibility, eliminating destructive Win32 window manipulations and preventing host window corruption.
- **Master Verification Suite:** Unified 523 tests across Node.js and CTest DSP suites.

### v1.3.6: Native UI Occlusion Fix & DAW Host Context Menu Parity
- **HWND Occlusion Elimination:** Corrected window detachment ordering and style flags, eliminating black-screen glitches when toggling between Web and Native UI modes.
- **Host Context Menu (`showNativeMenu`):** Right-clicking rotary controls queries the host DAW via `getHostContext()->getContextMenuForParameter()`, presenting native automation lane creation, MIDI learn, and modulation assign menus in Reaper, Ableton Live, FL Studio, and Cubase.

### v1.3.5: WebView2 Component Lifecycle & Automation Parity
- **Hierarchy Management:** Replaced raw Win32 HWND manipulation with clean JUCE component hierarchy calls.
- **Bidirectional Automation:** Integrated native DAW parameter context menus alongside Dieter Rams exact numeric entry.

### v1.3.4: Sub-Bass Stabilization & Voice-Stealing Architecture
- **Sub-Bass Stabilization:** 6-pillar pipeline featuring 15 Hz DC highpass, stereo monofication, Butterworth damping ($Q = 0.7071$), 140 Hz lowpass ceiling, and monotonic soft-knee saturation with +4.6 dB gain trim.
- **Predictable Voice Stealing:** 4-tier hierarchical allocation lifecycle (`Inactive` -> `Released` -> `Pedal-Latched` -> `Physically Held`) with `OldestNoteFirst` policy.
- **Compiler Optimizations:** Strict compiler parity with `/O2 /fp:precise /arch:AVX2` on MSVC and `-O3` on Clang/GCC.
- **Preset Preservation:** "RESET ALL" preserves the currently active preset patch coordinates instead of forcing factory default.

---

## Sibling Relationship to BRAUN RB-26

The AS 42 is the direct package-deal sibling to the **[BRAUN RB-26 Master Studio Reverberator](https://github.com/sneed-and-feed/braun_rb-26)** ([Releases](https://github.com/sneed-and-feed/braun_rb-26/releases)). Both instruments share Dieter Rams industrial design principles, DIN 1451 Mittelschrift typography, and real-time C++20 DSP engines.

The recently updated **BRAUN RB-26 (v1.4.4)** introduces the dedicated **Pitch Booster** knob, calibrated freeze decay release, quench unfreeze pitch loop, and synchronized UI toggle state. Together, the AS 42 synthesizer and RB-26 reverberator form a complete functionalist ambient workstation.
