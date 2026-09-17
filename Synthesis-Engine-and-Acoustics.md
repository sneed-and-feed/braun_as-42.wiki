# Synthesis Engine & Acoustic Architecture

The BRAUN AS 42 marries physical modeling of acoustic instruments with classic subtractive and microtonal analog synthesis.

---

## 1. Harold Budd Felt Piano Physical Modeling

Unlike standard sample players, the AS 42 synthesizes the felt piano in real-time from first acoustic principles:
- **Acoustic Hammer Impact Burst**: Decoupled from the main envelope, a 0.5 ms velocity-scaled impact burst stimulates the soundboard peaking formant filter directly, delivering tactile physical thud at high hammer settings.
- **Wooden Soundboard Modal Resonance**: A 2-pole peaking filter tuned to the acoustic resonant frequency of a grand piano spruce soundboard (~135 Hz, $Q = 1.2$).
- **Una Corda Damping**: Models the shifting of piano hammers to strike only one or two strings, attenuating high-frequency harmonics for velvety, warm timbres.
- **Sympathetic Resonance Bloom**: A 512-sample circular feedback loop with a 250 ms acoustic ring counter creates natural acoustic bloom after notes are released instead of abrupt cutoff.
- **Dynamic Release Scaling**: Release times scale dynamically with the decay dial:
  $$t_{\text{rel}} = 0.10\text{s} + 0.32\text{s} \times (\text{relScale})^{1.35}$$
  spanning from 0.14s tight staccato to 1.84s singing sustain.

---

## 2. Microtonal Drones & Wavefolding

- **Twin Analog Oscillators**: Band-limited sawtooth, square, and triangle waves generated via anti-aliased Fourier series lookup tables.
- **Wavefolder Transfer Curve**: A smooth polynomial wavefolder introduces rich metallic odd and even harmonics without digital aliasing.
- **Ladder Filter**: 4-pole 24 dB/octave lowpass filter with warm self-oscillating resonance.
- **Microtonal Detuning**: Sub-Hertz frequency offsets ($\pm 0.1\text{ Hz}$ to $\pm 0.5\text{ Hz}$) generate natural acoustic beating that never sounds static or repetitive.

---

## 3. Tape Delay & Shimmer Reverb

- **Polyrhythmic Tape Delay**:
  - Independent delay lines with vintage wow and flutter modulation driven by pink noise LFOs.
  - Soft-saturation feedback loops prevent runaway distortion and add warm magnetic tape compression.
- **Celestial Shimmer Reverb**:
  - 8-line feedback delay network with +12st octave pitch shifting inside the recirculation loop.
  - Produces an expansive, blooming halo behind melodic chimes.
  - **Spacebar Freeze**: Latches the feedback loop gain to 1.0, suspending the reverberant cloud indefinitely without clipping.
