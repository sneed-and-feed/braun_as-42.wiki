# Synthesis Engine & Acoustic Architecture

The BRAUN AS 42 marries physical modeling of acoustic instruments with classic subtractive synthesis, microtonal drone acoustics, vintage magnetic tape modeling, and celestial feedback reverberation.

---

## 1. Harold Budd Felt Piano Physical Modeling

Rather than relying on static, memory-heavy multisamples, the AS 42 synthesizes the felt piano in real time from first acoustic principles.

```text
[MIDI / Chime Trigger]
      │
      ├──> [Hammer Impact Generator] ──(0.5ms burst)──> [Spruce Soundboard Formant (~135 Hz / ~560 Hz)]
      │                                                        │
      └──> [Acoustic String Oscillator]                        ▼
                 │                                    [Sympathetic Bloom Loop (512 samples)]
                 ▼                                             │
           [24dB Una Corda Biquad Cascade] ────────────────────┴──> [Voice Output]
```

### Acoustic Hammer Transient Burst
The physical impact of a felt-covered wooden piano hammer is modeled through a specialized 0.5 ms velocity-scaled transient burst. Crucially, this transient signal is decoupled from the main string amplitude envelope and injected directly into the soundboard peaking formant filter. This architecture bypasses envelope attenuation, delivering +11.3 dB of tactile physical thud (*felt hammer knock*) at higher hammer settings without harsh high-frequency clicks.

### Wooden Soundboard Modal Resonance
The grand piano spruce soundboard is synthesized via a multi-pole modal resonator network:
- **Low Soundboard Modal Thump:** A 2-pole peaking resonator tuned to ~135 Hz ($Q \approx 1.2$) reproducing the low-frequency acoustic thump of the soundboard when energized by hammer strikes.
- **Soundboard Bridge Mode:** A secondary resonance peak tuned to ~560 Hz modeling vibrational transfer at the soundboard bridge.
- **Register-Dependent Body Formants:** In the middle registers (octaves 3–4), the soundboard formant dynamically scales with note pitch according to:

```math
f_{\text{formant}} = 480 + (\text{midi} - 48) \times 5.5\text{ Hz}
```

This tracking ranges from 480 Hz to 610 Hz, imparting wooden warmth to melodic phrases.

### Una Corda Damping & Filter Dynamics
To emulate Harold Budd's signature soft pedal (*una corda*) sound, the string signal passes through a cascaded dual-biquad 24 dB/octave lowpass filter network. Upon hammer strike, the filter envelope opens rapidly (1–5 ms attack) before exponentially decaying toward a darkened fundamental frequency. The cutoff frequency and envelope depth are governed by the `felt_tone` parameter.

### Sympathetic Resonance Bloom
When acoustic piano dampers lift, non-struck strings resonate sympathetically with the vibrating soundboard. The AS 42 implements a 512-sample circular feedback loop (~10.6 ms at 48 kHz) with soft-knee saturation and a 250 ms acoustic ring counter. When chords are struck or held with the sustain pedal (MIDI CC 64), energy accumulates across harmonically coupled modes, producing natural acoustic bloom rather than sterile linear decay.

### Dynamic Release Scaling
To match the acoustic behavior of felt-damped piano strings, voice release times scale dynamically with the decay dial:

```math
t_{\text{rel}} = 0.10\,\text{s} + 0.32\,\text{s} \times (\text{relScale})^{1.35}
```

This dynamic curve spans from 0.14s tight staccato articulation up to 1.84s singing sustain.

### Register-Dependent Acoustic Character
The piano voice engine adjusts its acoustic characteristics across three keyboard zones:
- **Bass (Octaves 1–2):** Enhanced sub-weight, heavy hammer thud (110–220 Hz impact), and extended string ringing tails (6–10 seconds).
- **Mid (Octaves 3–4):** Rich wooden soundboard formant (~480–610 Hz) and singing sustain.
- **Treble (Octaves 5–6):** Snappy attack, crystalline bell harmonics, and fast acoustic decay.
- **Micro-Dispersion:** Voices apply subtle golden-ratio micro-detuning dispersion ($\pm 1.4\text{ cents}$) across polyphonic clusters, preventing synthetic comb filtering and phase cancellation.

---

## 2. Microtonal Drones & West-Coast Wavefolding

The twin continuous drone oscillators provide an analog foundation inspired by the Elta Solar 42n and vintage modular systems.

```text
[Oscillator A] ──┐
                 ├──> [Continuous Beater] ──> [West-Coast Wavefolder] ──> [24dB Ladder LPF] ──> [Sub-Bass Stage] ──> Out
[Oscillator B] ──┘      (0.00 - 5.00 Hz)        (4x Oversampled)            (LFO Breathing)       (15Hz HPF / 140Hz LPF)
```

### Twin Beatable Oscillators
Each drone voice (Drone 1 and Drone 2) incorporates two independent oscillators (Osc A and Osc B) driven by band-limited Fourier series lookup tables. Waveform selections include:
- `Sine`: Pure fundamental tone.
- `Triangle`: Soft odd harmonics.
- `Saw`: Bright analog sawtooth with full harmonic series.
- `Square`: Hollow odd harmonics.
- `Pulse`: Narrow pulse with reedy character.
- `Warm Analog`: Saturated composite wave modeled on vintage transistor oscillators.

### Sub-Hertz Beating & Microtonal Detuning
Each drone features a dedicated continuous beating offset dial (0.00 to 5.00 Hz) and fine microtonal detuning ($\pm 35\text{ cents}$). By offsetting Osc B relative to Osc A by fractions of a Hertz, slow, organic acoustic beating and phase pulsations emerge without static periodicity.

### West-Coast Wavefolding Transfer Function
Before entering the filter stage, the composite drone oscillator signal passes through a multi-stage West-Coast wavefolder:

```math
y = \tanh\bigl(\sin(0.5\pi D x) - F \sin(1.5\pi D x)\bigr)
```

where $x$ is the input sample, $D$ represents the fold drive factor, and $F$ controls the folding depth. As drive increases, waveform peaks fold inward, introducing complex metallic odd and even harmonics. The transfer function is evaluated with 4x polyphase oversampling to eliminate digital foldover aliasing.

### 4-Pole 24 dB/Octave Ladder Filter
Both drone voices feature a resonant lowpass ladder filter capable of self-oscillation. A dedicated slow LFO ($0.02\text{ Hz} - 1.50\text{ Hz}$) introduces subtle, breath-like cutoff drift, preventing drone beds from ever sounding static.

### Sub-Bass DSP Stabilization (v1.3.4)
When Drone 1 is switched to `SUB BASS` mode, a 6-pillar stabilization pipeline engages:
1. **15 Hz DC-Blocking Highpass:** Eliminates subsonic DC offsets and rumble.
2. **Stereo Monofication:** Forces pan to absolute center ($0.0$), ensuring mono phase coherence across subwoofers.
3. **140 Hz Lowpass Ceiling:** Keeps sub-bass energy tightly concentrated below the midrange.
4. **Butterworth Damping ($Q = 0.7071$):** Prevents resonant peaking in the sub-bass crossover zone.
5. **Monotonic Soft-Knee Saturation:** Adds +4.6 dB gain trim with clean clipping protection.
6. **25 ms Hann Crossfade Dip:** Eliminates clicks and pops when switching sub-bass mode on and off.

### Dynamic Pitch Tracking (`MIDI TRACK`)
When `MIDI TRACK` is enabled, Drone 1 tracks piano chord root notes ($32.7\text{ Hz} - 130.8\text{ Hz}$) with smooth 40 ms portamento slewing, while Drone 2 tracks harmonic intervals (Unison, Sus 4th, Perfect 5th, Octave, Major 9th). When all keys and sustain pedals are released, a 200 ms anti-pop exponential release envelope cleanly silences the drones until the next note strike.

---

## 3. Polyrhythmic Tape Delay

The delay section emulates vintage magnetic reel-to-reel tape machines with polyrhythmic time ratios, mechanical tape modulation, and magnetic saturation.

```text
Input ──(-8.4dB Pad)──> [Summing Junction] ──> [Tape Saturation Waveshaper] ──> [Butterworth Filters] ──> [Delay Lines (3:2)]
                             ▲                                                                                   │
                             └───────────────── [Normalized Feedback Loop] ◄─────────────────────────────────────┘
```

### Normalized Feedback Loop Gain
In classic delay lines with waveshapers, the slope of the saturation curve ($k \approx 1.5173$ at $x = 0$) causes feedback gain to multiply, triggering runaway oscillation even at moderate settings. The AS 42 normalizes feedback loop gain:

```math
\text{directFb} = \frac{\text{feedback} \times 0.70}{k_{\text{shaper}}}, \quad \text{crossFb} = \frac{\text{feedback} \times 0.30}{k_{\text{shaper}}}
```

This guarantees that circulating loop gain strictly tracks the user's dial setting ($\le 0.92$), stopping runaway feedback while allowing full magnetic saturation during dense polyphonic playing.

### Calibrated Input Headroom Pad
Summed delay line input is padded with $-8.4\text{ dB}$ of headroom (`inputPad: 0.38`). Even when maximum-velocity 6-voice chords and twin drones strike the delay line simultaneously at 90% feedback, total circulating energy entering the waveshapers remains bounded below 1.0, eliminating hard-clipping and filter ringing.

### Butterworth Biquad Damping
Feedback equalization uses two Butterworth biquads clamped to $Q = 0.7071$ ($1/\sqrt{2}$):
- **High-Cut (Tape Tone):** 1000 Hz – 10000 Hz lowpass (default 3600 Hz) emulating high-frequency tape head loss.
- **Low-Cut (DC Blocker):** 75 Hz highpass eliminating subsonic low-end buildup across successive delay cycles.

### Mechanical Wow & Flutter
Tape speed fluctuations are modeled via pink-noise-driven low-frequency oscillators. Modulation depth includes an absolute safety floor (`Math.max(0.015, ...)`), ensuring the delay buffer read pointer never approaches zero or negative values, completely preventing Doppler singularities and pitch clicks.

### Dedicated Delay Return Bus
Delay returns pass through a dedicated bus with a fast-acting peak compressor (-6 dBFS threshold, 4:1 ratio) and a 4x oversampled soft-knee limiter (`makeLimiterCurve(2048, 0.78)`), protecting the master bus and shimmer tank from transient overdriving.

---

## 4. Celestial Shimmer Reverb & Calibrated Freeze Recirculation

The reverberator is a high-diffusion 8-line Feedback Delay Network (FDN) combined with a real-time pitch-shifting feedback loop and a dedicated freeze recirculation matrix.

```text
In ──> [Early Taps] ──> [Allpass Diffusers] ──> [8-Line FDN Tank (FWHT)] ──> [Air Damping LPF] ──> [Wet Mix] ──> Out
                                                       ▲                            │
                                                       │        ┌─── [+12st Pitch Shifter] ◄───┘
                                                       │        ▼
                                                       └── [Bandpass 1.6kHz & Soft Limiter]
```

### High-Diffusion 8-Line FDN Tank
- **Prime-Spaced Delay Lines:** 8 prime-spaced delay lines scaled to sample rate, maximizing modal density and preventing flutter echoes.
- **Unitary Fast Walsh-Hadamard Transform (FWHT):** The delay network uses an 8-point FWHT for unitary, energy-preserving all-to-all feedback diffusion:

```math
\mathbf{y} = \frac{1}{\sqrt{8}} \mathbf{H}_8 \mathbf{x}
```

- **Reformed Hadamard Downmix:** Output summation uses complementary orthogonal weighting ($k_{\text{opp}} = \sqrt{2} - 1 \approx 0.4142$) to preserve mono compatibility (modal notch $< 4.8\text{ dB}$) while retaining $> 63\%$ stereo decorrelation.
- **Air Damping Filter:** Real-time one-pole lowpass filter shelf on the reverberant tail with an absorption floor of 0.14, ensuring high-frequency comb modes dissolve naturally even at minimum damping settings.

### Octave-Up Pitch-Shifting Shimmer Loop
A portion of the reverberant tail is tapped, filtered through a 1600 Hz bandpass filter ($Q = 0.85$), and routed into a real-time dual-delay pitch shifter configured for +12 semitones (2.0x frequency multiplier). The pitch-shifted signal is soft-limited to 0.70 and recirculated back into the FDN tank, generating an ethereal, blossoming halo behind melodic chimes.

### Calibrated Freeze Recirculation Architecture (v1.3.8 & v1.3.9)
Pressing the spacebar or toggling `shimmer_freeze` latches the reverb into infinite sustain. The freeze engine operates through a specialized stereo delay recirculation loop:

```text
inL ──(freezeInGain)──> [+] ──> [387ms Delay L] ──> [75Hz HPF] ──> [3200Hz LPF] ──> [Soft Limiter] ──┬──> (Wet Mix L)
                         ▲                                                                           │
                         │                                              ┌────────────────────────────┘
                         │                                              │ (freezeFb)
                         └──────────────────────────────────────────────┼────────────────────────────┐
                                                                        │                            │
inR ──(freezeInGain)──> [+] ──> [491ms Delay R] ──> [75Hz HPF] ──> [3200Hz LPF] ──> [Soft Limiter] ──┴──> (Wet Mix R)
```

1. **Continuous Rolling Recording:** Delay lines (387 ms Left, 491 ms Right) continuously record rolling audio while freeze is off (`freezeInGain = 1.0f`). When freeze engages, the buffer contains the exact acoustic tail without latency or delay.
2. **Dedicated 75 Hz Sub-Bass Roll-Off:** Dual 2-pole Butterworth 75 Hz highpass filters (`freezeHpFilterL/R`) on input and cross-coupled loops prevent low-frequency accumulation and trapped energy buildup when freezing sub-bass drones.
3. **3200 Hz High-Frequency Damping:** Dual lowpass filters (`freezeFilterL/R`) roll off harsh treble buildup across recirculation passes.
4. **C1 Soft Limiter ($\le 0.88$):** A smooth saturation curve bounds maximum recirculating energy below 0 dBFS.
5. **Contractive Recirculation Target:** `freezeFb` targets 0.988 with ducked input `freezeInGain = 0.08` and `freezeWet = 0.85`, delivering an endlessly sustained ambient pad without clipping.
6. **Smooth Clickless Unfreeze:** Releasing freeze slews parameters smoothly without audible clicks or sudden cutoffs:
   - `freezeFb -> 0.0f` (~0.05s)
   - `freezeWet -> 0.0f` (~0.08s)
   - `freezeInGain -> 1.0f` (~0.08s)
   The frozen cloud naturally decays to silence within 200 ms.
7. **Panic & Voice Release Hook:** `AudioEngine.releaseAllNotes()` and `panic()` instantly flush the freeze buffers.

---

## 5. Real-Time Safety & DSP Invariants

The AS 42 DSP engine satisfies hard real-time execution guarantees across both native C++ (JUCE 8) and Web Audio API:
- **0 Dynamic Memory Allocations:** Audio processing (`processBlock()`) allocates strictly 0 bytes of heap memory during playback.
- **0 Locks & Mutexes:** The audio thread executes lock-free; UI telemetry streams via single-producer single-consumer (SPSC) FIFO queues.
- **Denormal Protection:** RAII `ScopedNoDenormals` guards enforce Flush-To-Zero (FTZ) and Denormals-Are-Zero (DAZ) across SSE and ARM NEON architectures.
- **Sample Rate Independence:** Delay lengths, filter coefficients, and pitch-shifting windows adapt dynamically across standard sample rates (44.1 kHz, 48.0 kHz, 88.2 kHz, 96.0 kHz, 176.4 kHz, and 192.0 kHz).
