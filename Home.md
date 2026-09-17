# BRAUN AS 42 · Ambient Generative Synthesizer

> *"Good design is as little design as possible."*  
> — Dieter Rams

Welcome to the official **BRAUN AS 42** documentation and knowledge base.

The AS 42 is an authentic Dieter Rams functionalist digital-analog ambient instrument and microtonal drone synthesizer. Inspired by **Harold Budd**, **Brian Eno**, and the **Elta Solar 42n**, the instrument merges physically-modeled felt piano acoustics, dual-oscillator microtonal drones, Poisson point-process generative clouds, and vintage tape delay with celestial shimmer reverb.

It runs 100% client-side via the **[Live Web Audio Showcase](https://sneed-and-feed.github.io/)** (Safari, Chrome, Edge, Firefox, iOS, and Android) and ships as native **Audio Unit (AUv2)**, **VST3**, and **Standalone** desktop applications for macOS, Windows, and Linux.

---

## Quick Navigation

| Document | Description |
|---|---|
| **[Performance & Playing Guide](Performance-and-Playing-Guide)** | How to play chimes, trigger Harold Budd chord clusters, shape microtonal drones, and engage generative rain. |
| **[DAW & Hardware MIDI Setup](DAW-and-Hardware-MIDI-Setup)** | Connecting USB/Bluetooth MIDI controllers, mapping sustain pedals, and DAW setup in Ableton, Logic, Reaper, and FL Studio. |
| **[Compiling from Source](Compiling-from-Source)** | Multi-platform CMake build guide for Linux (WebKitGTK), macOS (Universal AU/VST3), and Windows (WebView2). |
| **[Synthesis Engine & Acoustics](Synthesis-Engine-and-Acoustics)** | Deep dive into felt piano physical modeling, ~135 Hz spruce soundboard resonance, analog ladder filters, and tape saturation. |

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

### 1. Serene Harmonic Chime Strip
Single-row computer keyboard keys (`A` through `'`) or touch/mouse glissandi map to 11 harmonic modal scale degrees across octaves 3–5. Because every note is dynamically quantized to the active modal scale, **there are zero discordant notes**—every combination produces resonant, consonant ambient melody.

### 2. Harold Budd Chord Clusters & 4-Way Strum Switch
Keys `1` through `=` voice 12 curated harmonic chord clusters (including *Pavilion Sus*, *Plateaux Maj9*, *Ethereal 11th*, and *Lydian Cascade*). The 4-position `STRUM` hardware switch (`SLOW` 120ms, `MED` 50ms, `FAST` 20ms, `INSTANT` 0ms) shapes voice articulation over ambient beds.

### 3. Twin Microtonal Drones & Dieter Rams Quick-Snap Tuning
Two continuous drone oscillators providing hypnotic foundation beds. Dedicated Quick-Snap buttons (`SUB BASS`, `DEEP TONIC`, `PERFECT 5TH`, `BEATING UNISON`) lock into resonant harmonic intervals instantly without pitch hunting. With `MIDI TRACK` engaged, drones track piano chord roots automatically with smooth 40ms portamento.

### 4. Brian Eno Generative Rain & Spacebar Freeze
The Harold Budd Poisson point-process engine drops gentle ambient notes with continuously varying intervals, filtered through vintage tape delay with tape wow/flutter and lush octave-up shimmer reverb. Tapping `SPACEBAR` locks the reverb into **Infinite Freeze**, suspending the ambient cloud while you improvise over top.

---

## Sibling Relationship to BRAUN RB-26

The AS 42 is the direct package-deal sibling to the **[BRAUN RB-26 Master Studio Reverberator](https://github.com/sneed-and-feed/braun_rb-26)** ([Releases](https://github.com/sneed-and-feed/braun_rb-26/releases)). Both instruments share identical Dieter Rams industrial design standards, DIN 1451 Mittelschrift typography, and real-time C++20 DSP engines.
