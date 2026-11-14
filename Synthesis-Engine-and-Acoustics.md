# Synthesis Engine & Acoustic Architecture

The BRAUN AS 42 (v1.5.0) marries physical modeling of acoustic instruments with classic subtractive synthesis, microtonal drone acoustics, vintage magnetic tape modeling, and celestial feedback reverberation.

---

## 1. Harold Budd Felt Piano Physical Modeling

Rather than relying on static, memory-heavy multisamples, the AS 42 synthesizes the felt piano in real time from first acoustic principles across 24 polyphonic voices.

```text
[MIDI / Chime Trigger]
      │
      ├──> [Hammer Impact Generator] ──(transient burst)──> [Spruce Soundboard Formant (~135 Hz / ~560 Hz)]
      │                                                            │
      └──> [Acoustic String Oscillator]                            ▼
                 │                                        [Sympathetic Bloom Loop (512 samples)]
                 ▼                                                 │
           [24dB Una Corda Biquad Cascade] ────────────────────────┴──> [Voice Output]
```

### Acoustic Hammer Transient Burst
The physical impact of a felt-covered wooden piano hammer is modeled through a velocity-scaled Brownian/modal transient burst. Crucially, this transient signal is decoupled from the main string amplitude envelope and injected directly into the soundboard peaking formant filter. This architecture bypasses envelope attenuation, delivering +11.3 dB of tactile physical thud (*felt hammer knock*) at higher hammer settings without harsh high-frequency clicks.

### Wooden Soundboard Modal Resonance
The upright/grand piano spruce soundboard is synthesized via a multi-pole modal resonator network:
- **Low Soundboard Modal Thump:** A 2-pole peaking resonator tuned to ~135 Hz with $Q \approx 1.2$, reproducing the low-frequency acoustic thump of the soundboard when energized by hammer strikes.
- **Soundboard Bridge Mode:** A secondary resonance peak tuned to ~560 Hz modeling vibrational transfer at the soundboard bridge.
- **Register-Dependent Body Formants:** In the middle registers (octaves 3–4), the soundboard formant dynamically scales with note pitch according to:

$$f_{\text{formant}} = 480 + (\text{midi} - 48) \times 5.5\text{ Hz}$$

This tracking ranges from 480 Hz to 610 Hz, imparting wooden warmth to melodic phrases.

### Una Corda Damping & Filter Dynamics
To emulate Harold Budd's signature soft pedal (*una corda*) sound, the string signal passes through a cascaded dual-biquad 24 dB/octave lowpass filter network. Upon hammer strike, the filter envelope opens rapidly before exponentially decaying toward a darkened fundamental frequency. Filter cutoff and envelope depth are governed by `felt_tone` and smoothly opened up to `1.0` via MIDI CC 1 (Modulation Wheel).

### Sympathetic Resonance Bloom
When acoustic piano dampers lift, non-struck strings resonate sympathetically with the vibrating soundboard. The AS 42 implements a 512-sample circular feedback loop (~10.6 ms at 48 kHz) with soft-knee saturation and a 250 ms acoustic ring counter (flushing delay and resonator states cleanly once the tail finishes). When chords are struck or held with the sustain pedal (MIDI CC 64), energy accumulates across harmonically coupled modes, producing natural acoustic bloom rather than sterile linear decay.

### Dynamic Release Scaling
To match the acoustic behavior of felt-damped piano strings, voice release times scale dynamically with the decay dial:

$$t_{\text{rel}} = 0.10\text{ s} + 0.32\text{ s} \times (\text{relScale})^{1.35}$$

This dynamic curve spans from 0.14 s tight staccato articulation up to 1.84 s singing sustain.

### Register-Dependent Acoustic Character & Multi-Steal Hygiene
The piano voice engine adjusts its acoustic characteristics across three keyboard zones:
- **Bass (Octaves 1–2):** Enhanced sub-weight, heavy hammer thud (110–220 Hz impact), and extended string ringing tails.
- **Mid (Octaves 3–4):** Rich wooden soundboard formant (~480–610 Hz) and singing sustain.
- **Treble (Octaves 5–6):** Snappy attack, crystalline bell harmonics, and fast acoustic decay.
- **Micro-Dispersion & Clean Voice Stealing:** Voices apply golden-ratio micro-detuning dispersion across $\pm 1.4\text{ cents}$ to prevent synthetic comb filtering, lock `mStealFreq` throughout 5 ms voice-steal fades, and reset per-voice biquads at zero gain before exciting a new note.

---

## 2. Microtonal Drones & West-Coast Wavefolding

The twin continuous drone oscillators provide an analog foundation inspired by the Elta Solar 42n and vintage modular systems.

```text
[Oscillator A] ──┐
                 ├──> [Continuous Beater] ──> [West-Coast Wavefolder] ──> [24dB Ladder LPF] ──> [15ms Active Gate] ──> Out
[Oscillator B] ──┘      (0.00 - 5.00 Hz)        (C1 Band-Limited)           (LFO Breathing)       (Sub-Bass Stage)
```

### Twin Beatable Oscillators
Each drone voice (Drone 1 and Drone 2) incorporates two independent oscillators (Osc A and Osc B) driven by Lanczos-windowed band-limited Fourier wavetables (`WaveformType` `0–6`):
- `0 · Felt`: Warm fundamental + overtone blend.
- `1 · Sine`: Pure fundamental tone.
- `2 · Saw`: Bright analog sawtooth with full harmonic series.
- `3 · Square`: Hollow odd harmonics (bypasses wavefolder directly to ladder filter to preserve fundamental weight).
- `4 · CS-80`: Rich vintage synth brass wave.
- `5 · Triangle`: Soft inverse-square odd harmonics.
- `6 · Warm`: Saturated composite analog wave with subtle even harmonics.

### Sub-Hertz Beating, Detuning & 15 ms De-Click Gate
Each drone features a continuous beating offset dial (`0.00` to `5.00 Hz`) and fine microtonal detuning across $\pm 35.0\text{ cents}$. Toggling a drone voice ON or OFF engages a 15 ms `OnePoleSmoother` gate (`mActiveGateSmoother`) with pre-aligned inactive parameter smoothers, guaranteeing click-free, swoop-free transitions.

### West-Coast Wavefolding Transfer Function
Before entering the filter stage, non-square drone oscillator signals pass through a multi-stage West-Coast wavefolder:

$$y = \tanh\bigl(\sin(0.5\pi D x) - F \sin(1.5\pi D x)\bigr)$$

where $x$ is the input sample, $D$ represents the fold drive factor, and $F$ controls the folding depth. In client-side Web Audio, the transfer curve runs with **4x polyphase oversampling**; in native C++20, it runs at **1x native sample rate** using the exact triple-angle identity $\sin(3\theta) = \sin\theta(3 - 4\sin^2\theta)$ for $C^1$ smoothness with zero oversampling latency.

### 4-Pole 24 dB/Octave Ladder Filter
Both drone voices feature a resonant lowpass ladder filter (`50 – 8000 Hz`, resonance `0.5 – 10.0`). A slow LFO from $0.02\text{ Hz}$ to $1.50\text{ Hz}$ introduces subtle, breath-like cutoff drift, preventing drone beds from sounding static.

### Sub-Bass DSP Stabilization
When Drone 1 is switched to `SUB BASS` mode, a 6-pillar stabilization pipeline engages:
1. **Oscillator Phase Locking:** Locks Osc B phase to Osc A at the zero-gain crossover trough.
2. **Stereo Monofication:** Forces pan to dead center (`0.0`), ensuring mono phase coherence across subwoofers.
3. **15 Hz DC-Blocking Highpass:** Eliminates subsonic DC offsets and rumble.
4. **Butterworth Damping:** Fixes filter $Q = 0.7071$ to prevent resonant peaking in the sub-bass crossover zone.
5. **140 Hz Lowpass Ceiling:** Keeps sub-bass energy tightly concentrated below the midrange.
6. **Monotonic Soft-Knee Saturation & 25 ms Hann Crossfade Dip:** Adds +4.6 dB gain trim with click-free mode transitions.

### Dynamic Pitch Tracking (`MIDI TRACK`)
When `MIDI TRACK` is enabled, Drone 1 tracks piano chord root notes across $32.7\text{ Hz}\text{ to }130.8\text{ Hz}$ with smooth 40 ms portamento slewing, while Drone 2 tracks harmonic intervals. When all keys and sustain pedals are released, a 200 ms anti-pop exponential release envelope cleanly silences the drones until the next note strike.

---

## 3. Polyrhythmic Tape Delay

The delay section emulates vintage magnetic reel-to-reel tape machines with polyrhythmic time ratios, mechanical tape modulation, and magnetic saturation.

```text
Input ──(-8.4dB Pad)──> [Summing Junction] ──> [Tape Saturation Waveshaper] ──> [Butterworth Filters] ──> [Delay Lines (3:2)]
                             ▲                                                                                   │
                             └───────────────── [Normalized Feedback Loop] ◄─────────────────────────────────────┘
```

### Normalized Feedback Loop Gain
In classic delay lines with waveshapers, the small-signal slope of the saturation curve ($k \approx 1.5173$ at zero) causes feedback gain to multiply. The AS 42 normalizes feedback loop gain:

$$\text{directFb} = \frac{\text{feedback} \times 0.70}{k_{\text{shaper}}}, \quad \text{crossFb} = \frac{\text{feedback} \times 0.30}{k_{\text{shaper}}}$$

This guarantees that circulating loop gain strictly tracks the user's dial setting ($\le 0.90$ APVTS / $\le 0.92$ internal ceiling), stopping runaway feedback while allowing warm magnetic saturation during dense polyphonic playing.

### Calibrated Input Headroom Pad & Butterworth Damping
- **Headroom Pad:** Summed delay line input is padded by $-8.4\text{ dB}$ (`inputPad: 0.38`) so dense chords and twin drones never rail-clip the waveshaper.
- **High-Cut (Tape Tone):** `1000 – 10000 Hz` Butterworth lowpass ($Q = 0.7071$, default `3600 Hz`) emulating high-frequency tape head loss.
- **Low-Cut (DC Blocker):** `75 Hz` Butterworth highpass ($Q = 0.7071$) eliminating subsonic buildup across echoes.
- **Mechanical Wow & Flutter:** Modulated read heads include a hard safety floor (`>= 15 ms`), preventing Doppler singularities.

---

## 4. Celestial Shimmer Reverb & Calibrated Freeze Recirculation

The reverberator combines a high-diffusion 8-line Feedback Delay Network (FDN), dual true-stereo pitch shifters, golden-ratio tail modulation, and a dedicated freeze recirculation matrix.

```text
In ──> [Early Taps] ──> [Allpass Diffusers] ──> [8-Line FDN Tank (FWHT)] ──> [Air Damping LPF] ──> [Wet Mix] ──> Out
                                                       ▲                            │
                                                       │        ┌─── [+12st Pitch Shifter] ◄───┘
                                                       │        ▼
                                                       └── [Bandpass 1.6kHz & Soft Limiter]
```

### High-Diffusion 8-Line FDN Tank
- **Dynamic Prime-Spaced Delay Lines:** 8 prime-spaced delay lines scaled dynamically to the host sample rate (`mFdnCapacity` power-of-two sizing up to 384 kHz+).
- **Unitary Fast Walsh-Hadamard Transform (FWHT):** Applies an 8-point unitary diffusion matrix:

```math
\mathbf{y} = \frac{1}{\sqrt{8}} \mathbf H_8 \mathbf{x}
```

- **Reformed Hadamard Downmix:** Output summation uses complementary orthogonal weighting ($k_{\text{opp}} = \sqrt{2} - 1 \approx 0.4142$) to preserve mono compatibility (modal notch below $4.8\text{ dB}$) while retaining $> 63\%$ stereo decorrelation.
- **True-Stereo Octave-Up Shimmer Loop:** Dual 1600 Hz bandpass filters ($Q = 0.85$) feed independent Hann-windowed 4-point Hermite pitch shifters (+12 semitones), soft-limited to `0.70` and recirculated into the FDN tank.

### Calibrated Freeze Recirculation Architecture (v1.5.0)
Pressing `SPACEBAR` or toggling `shimmer_freeze` latches the reverb into infinite sustain:

```text
inL ──(freezeInGain)──> [+] ──> [387ms Delay L] ──> [75Hz HPF] ──> [3200Hz LPF] ──> [Soft Limiter] ──┬──> (Wet Mix L)
                         ▲                                                                           │
                         │                                              ┌────────────────────────────┘
                         │                                              │ (freezeFb)
                         └──────────────────────────────────────────────┼────────────────────────────┐
                                                                        │                            │
inR ──(freezeInGain)──> [+] ──> [491ms Delay R] ──> [75Hz HPF] ──> [3200Hz LPF] ──> [Soft Limiter] ──┴──> (Wet Mix R)
```

1. **Continuous Rolling Recording:** Delay lines (`387 ms` Left, `491 ms` Right) continuously record rolling audio while freeze is disengaged (`freezeInGain = 1.0f`).
2. **Dedicated 75 Hz Sub-Bass Roll-Off & 3200 Hz Damping:** Dual Butterworth filters prevent low-frequency accumulation and harsh treble buildup across infinite recirculation passes.
3. **C1 Soft Limiter:** Smooth saturation bounds maximum recirculating amplitude to $\le 0.88$.
4. **Contractive Recirculation & Smooth Unfreeze:** `freezeFb` targets `0.988` with ducked input `freezeInGain = 0.08` and `freezeWet = 0.85`; releasing freeze slews smoothly back to silence within 200 ms with zero clicks.

---

## 5. Real-Time Safety & DSP Invariants

- **0 Dynamic Memory Allocations:** Audio processing (`processBlock()`) allocates strictly 0 bytes of heap memory during playback.
- **0 Locks & Mutexes:** The audio thread executes lock-free; UI MIDI and oscilloscope telemetry stream via lock-free SPSC queues.
- **Denormal Protection:** RAII `ScopedNoDenormals` guards enforce Flush-To-Zero (FTZ) and Denormals-Are-Zero (DAZ) across x86/x64 SSE/AVX and ARM64 NEON architectures.
- **Sample Rate Independence:** Delay lengths, FDN power-of-two capacities, filter coefficients, and smoothing time constants adapt dynamically from 44.1 kHz through 384.0 kHz.
