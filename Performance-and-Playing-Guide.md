# Performance & Playing Guide

Whether performing live in a web browser, recording in a host DAW (Logic Pro, Ableton Live, Reaper, FL Studio, Bitwig), or creating generative sound installations, the AS 42 provides expressive, immediate touch and keyboard mechanics.

---

## 1. Powering On

> [!NOTE]
> The instrument initializes in **Standby** mode (`power = false`) by default to protect studio monitors and prevent startup thumps. Click the orange **POWER** rocker switch in the top-right toolbar or press **`P`** to awaken the audio engine.

---

## 2. Keyboard & Touch Controls

### Computer Keyboard Layout

```text
[1] [2] [3] [4] [5] [6] [7] [8] [9] [0] [-] [=]  --> 12 Harold Budd Chord Clusters
  [Q] [W] [E] [R] [T] [Y] [U] [I] [O] [P]        --> Controls & Navigation (P = Power)
    [A] [S] [D] [F] [G] [H] [J] [K] [L] [;] [']  --> 11 Modal Scale Chimes (Octaves 3-5)
      [Z] [X] [C] [V]                            --> Deep Bass Chimes (Octaves 1-2)
```

- **`A` through `'`**: Triggers the 11 single-row harmonic chime keys. Each key is dynamically quantized to the active modal scale (e.g., *Harold Budd Felt Pentatonic*, *Lydian Ambient*, *Dorian Mystic*). Zero discordant or out-of-key notes are possible.
- **`Z`, `X`, `C`, `V`**: Low-register sub-bass chimes for grounded chord roots.
- **`1` through `=`**: Instantly voices 12 curated harmonic chord clusters:
  1. `PAVILION SUS`: Open suspended 1 - 5 - 9 - 10 voicing.
  2. `PLATEAUX MAJ9`: Intimate felt piano major 9th spread.
  3. `DEEP DRONE FIFTH`: Broad spatial fifths and octaves.
  4. `ETHEREAL 11TH`: Brian Eno celestial shimmer voicing (1 - 5 - 7 - 9 - 11 - 15ma).
  5. `BLADE RUNNER`: Resonant analog brass swell.
  6. `TEARS IN RAIN`: Melancholic modal suspension.
  7. `LYDIAN CASCADE`: Sparkling #11 cluster.
  8. `MINIMALIST 6TH`: Contemplative post-minimalist spacing.
  9. `SHADOW VOICING`: Dark modal root and minor ninth.
  10. `DORIAN HORIZON`: Modal meditation.
  11. `OCTAVE CHIME`: Pure crystalline harmonic reinforcement.
  12. `CELESTIAL TENTH`: Wide compound interval with singing overtone.

### Mouse & Touch Glissando
- Click and sweep your mouse or finger horizontally across the ivory chime strip for an expressive harp or bell glissando.
- Keys feature velocity sensitivity and sustain hold until released.

---

## 3. The 4-Position Strum Switch

The rotary `STRUM` hardware switch in the Chords deck shapes polyphonic voice articulation:
- **`SLOW` (120 ms roll):** Deliberate, contemplative harp-like arpeggiation.
- **`MED` (50 ms roll):** Natural acoustic piano hand roll.
- **`FAST` (20 ms roll):** Tight, articulate strum.
- **`INSTANT` (0 ms block):** Simultaneous block chord for rhythmic strikes.

---

## 4. Twin Microtonal Drones & Quick-Snap Tuning

The twin continuous drone oscillators provide an organic analog foundation:
1. Toggle **DRONE 1** and **DRONE 2** on in the deck header.
2. Rather than hunting for resonant intervals with a rotary knob, use the four **Dieter Rams Quick-Snap** buttons:
   - **`SUB BASS`**: 32.7 Hz / 65.4 Hz ($C_1 / C_2$) deep sub foundation with 15 Hz highpass filtering and stereo monofication.
   - **`DEEP TONIC`**: 130.8 Hz ($C_3$) warm baseline.
   - **`PERFECT 5TH`**: 196.0 Hz ($G_3$) pure harmonic 3:2 reinforcement.
   - **`BEATING UNISON`**: $\pm 0.35\text{ Hz}$ subtle acoustic chorusing and phase pulsation.
3. **Sub-Hertz Beating & Detuning:** Fine-tune the beating offset knob (0.00 to 5.00 Hz) and detune dial ($\pm 35\text{ cents}$) to sculpt slow, hypnotic acoustic interference patterns.
4. **`MIDI TRACK` Mode:** When engaged, Drone 1 tracks piano chord roots with smooth 40 ms portamento, while Drone 2 tracks the harmonic ratio. When all keys and pedals are released, a 200 ms anti-pop exponential release envelope silences the drones cleanly.

---

## 5. Brian Eno Generative Rain & Spacebar Freeze

### Poisson Point-Process Generative Rain
Turn the **`GEN SPEED`** dial clockwise to activate the Harold Budd Poisson point-process generative engine. Notes drop like gentle rain with organic, non-repeating temporal spacing governed by an exponential inter-arrival distribution. All generative notes are strictly quantized to the active harmonic mode and velocity-scaled for subtle humanization.

### Calibrated Spacebar Freeze & Status Synchronization (v1.3.8 & v1.3.9)
- **Engaging Freeze:** Tap **`SPACEBAR`** or click the UI **FREEZE** button at any moment to latch the shimmer reverberation tank into infinite sustain.
- **Status Text Sync:** The UI updates in real time to display `FREEZE ACTIVE`, synchronized bidirectionally across Web Audio and C++ DSP.
- **Endless Ambient Bed:** The freeze recirculation loop maintains continuous audio pads with 75 Hz sub-bass roll-off and soft saturation ($\le 0.88$), preventing runaway buildup or trapped sub-bass resonance.
- **Clean Clickless Release:** Tap **`SPACEBAR`** again to disengage freeze. The recirculating buffer smoothly slews to zero (`freezeFb -> 0.0f` ~0.05s, `freezeWet -> 0.0f` ~0.08s, `freezeInGain -> 1.0f` ~0.08s), fading naturally to silence within 200 ms without clicks or DC thumps.
- **Panic & Emergency Silence:** Press **`Esc`** or trigger panic to release all notes and quench the freeze recirculation loop instantly.

---

## 6. Curated Factory Presets

Use the **PRESET** dropdown in the top toolbar to instantly morph the instrument between curated soundscapes:
- **HAROLD BUDD · PAVILION:** Intimate felt piano with soft una corda damping, acoustic hammer transient punch, warm wooden soundboard resonance, subtle tape wow, and floating celestial shimmer.
- **ENO · MUSIC FOR AIRPORTS:** Hypnotic sub-bass & beating-unison twin drones, slow Poisson generative rain, and lush octave-up shimmer reverb bloom (tap `SPACEBAR` when a chord blooms to freeze it infinitely).
- **VANGELIS · CS-80 BRASS:** Rich dual-oscillator detuned brass timbre, fast chord strumming, warm ladder filter resonance, and expansive stereophonic tape delay.
- **CALIBRATED DEFAULT:** The balanced, canonical Dieter Rams baseline configuration.

*(Musicians can also save, export, and load unlimited custom JSON patches at any time via the **EXPORT** and **LOAD** buttons).*
