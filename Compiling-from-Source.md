# Compiling from Source (Multi-Platform Build Guide)

The BRAUN AS 42 builds cleanly from source using **CMake 3.22+** across Windows, macOS, and Linux.

---

## 1. System Requirements & Dependencies

### Windows 10 / 11 (64-bit)
- **Visual Studio 2022** (Community, Professional, or Enterprise) with the *"Desktop development with C++"* workload.
- **CMake 3.22+** (included with Visual Studio or standalone).
- **Git**.
- *(Automatic)*: The Microsoft WebView2 Windows Implementation Library (WIL) and NuGet packages are downloaded and extracted automatically during CMake configuration.

### macOS (Apple Silicon M1–M4 & Intel Universal)
- **Xcode 14+** and Command Line Tools (`xcode-select --install`).
- **CMake 3.22+** (`brew install cmake`).
- Builds universal binaries (`arm64` and `x86_64`) targeting macOS 10.15+.

### Linux (Ubuntu, Debian, Fedora, Arch)
Install the required system development headers:
```bash
# Ubuntu / Debian / Pop!_OS
sudo apt-get update && sudo apt-get install -y \
    build-essential \
    cmake \
    git \
    libwebkit2gtk-4.1-dev \
    libcurl4-openssl-dev \
    libasound2-dev \
    libjack-jackd2-dev \
    libgl1-mesa-dev \
    libx11-dev \
    libxrandr-dev \
    libxinerama-dev \
    libxcursor-dev
```

---

## 2. Multi-Platform Build Commands

### macOS (Universal AUv2, VST3, Standalone)
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"
cmake --build build --config Release -j
```
*Artifacts produced:*
- `build/plugin/BRAUN_AS42_artefacts/Release/AU/BRAUN_AS42.component`
- `build/plugin/BRAUN_AS42_artefacts/Release/VST3/BRAUN_AS42.vst3`
- `build/plugin/BRAUN_AS42_artefacts/Release/Standalone/BRAUN_AS42.app`

### Windows (VST3 & Standalone Executable)
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -j
```
*Artifacts produced:*
- `build/plugin/BRAUN_AS42_artefacts/Release/VST3/BRAUN_AS42.vst3`
- `build/plugin/BRAUN_AS42_artefacts/Release/Standalone/BRAUN_AS42.exe`

### Linux (VST3 & Standalone Binary)
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -j
```
*Artifacts produced:*
- `build/plugin/BRAUN_AS42_artefacts/Release/VST3/BRAUN_AS42.vst3`
- `build/plugin/BRAUN_AS42_artefacts/Release/Standalone/BRAUN_AS42`

---

## 3. Build Configuration Flags

- **`AS42_BUILD_TESTS`** (`ON` by default): Builds the automated C++ test executables (`dsp_tests`, `challenger_stress_tests`, `adversarial_challenge_suite`). Set to `OFF` for fast distribution packaging (`-DAS42_BUILD_TESTS=OFF`).
- **Compiler Optimization Flags:**
  - **MSVC (Windows):** `/O2 /fp:precise /arch:AVX2` for optimized SIMD vector execution and deterministic floating-point precision.
  - **Clang / GCC (macOS & Linux):** `-O3 -Wall -Wextra` with strict IEEE-754 floating-point safety.

---

## 4. Comprehensive Verification Suite (529 Tests Passed)

The AS 42 maintains a comprehensive two-tier verification suite covering the real-time C++ DSP engine and the client-side Web Audio synthesis architecture.

### Tier 1: Master Verification Suite (529 Tests)
Run the master verification runner to validate all 529 automated assertions across Web Audio, MIDI parsing, and DSP mathematical invariants:

```bash
# Run the master verification suite (All 529 tests)
npm run verify:all
```
*or via Node directly:*
```bash
node tests/verify.mjs
```

#### Test Suite Breakdown:
1. **Verification Checklist (`test/verify-checklist.mjs`):**
   - 16 core DSP specification criteria (zero NaN/Inf, denormals, sample rate adaptability 44.1k–192k, 0 heap allocations, memory leak audit).
2. **Web Assets & APVTS Roundtrip (`test/web-assets-and-mime-stress.mjs`):**
   - 48 tests verifying SHA-256 asset integrity, embedded web resources, and bidirectional 38-parameter serialization roundtrips.
3. **Core DSP & Web Audio Test Suite (`npm test`):**
   - 465 tests across 98 test suites running on Node.js's native test runner.
   - Includes `sub-bass-freeze-safeguard.test.js` validating 75 Hz sub-bass roll-off, soft limiting ($\le 0.88$), clickless unfreeze slew (<200 ms), and emergency panic flush.

*Expected Output:*
```text
================================================================
  BRAUN AS-42 · MASTER VERIFICATION RUNNER (ALL 529 TESTS)      
================================================================

>>> [1/3] Running Verification Checklist (16 tests)...
✔ [1/3] Verification Checklist passed (16/16)

>>> [2/3] Running Web Assets & APVTS Roundtrip Suite (48 tests)...
✔ [2/3] Web Assets & APVTS Roundtrip passed (48/48)

>>> [3/3] Running Core DSP & Web Audio Test Suite (465 tests)...
✔ [3/3] Core DSP & Web Audio Test Suite passed (465/465)

================================================================
  ALL 529 OF 529 TESTS PASSED CLEANLY (100% PASS)
================================================================
```

### Tier 2: Native C++ DSP CTest Suite (65 Assertions)
Execute the compiled C++ test executables via CTest:

```bash
ctest --test-dir build -C Release --output-on-failure
```

*Test Target Summary:*
- **`dsp_tests` (44 unit tests):** Validates biquad state preservation across zero-crossings, voice stealing pitch locks, Hermite limiter bounds, tape saturation feedback stability, voice allocation, note-off gating with mid-release retriggering, oscilloscope visualizer ring buffer bounds, and Test 44 verifying 4-second continuous freeze sustain (>0.05 RMS) and clean decay to silence (<0.001 within 200 ms).
- **`challenger_stress_tests` (10 stress tests):** Verifies block sizes from 32 to 2048 samples, multiple sample rates (44.1 kHz to 192.0 kHz), rapid sweeps across all 38 parameters, polyphonic voice stealing race conditions, and **0 heap allocations (0 bytes allocated)** during real-time `processBlock()`.
- **`adversarial_challenge_suite` (11 challenge tests):** Confirms zero NaNs, Infinities, or denormals under pathological input signals, DC offset bounded below 0.00025, and continuous voice stealing fades.

*Expected Result:*
```text
100% tests passed, 0 tests failed out of 3
```
