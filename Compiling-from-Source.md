# Compiling from Source (Multi-Platform Build Guide)

The BRAUN AS 42 (v1.5.1) builds cleanly from source using **CMake 3.22+** across Windows, macOS, and Linux.

---

## 1. System Requirements & Dependencies

### Windows 10 / 11 (64-bit)
- **Visual Studio 2022** (Community, Professional, or Enterprise) with the *"Desktop development with C++"* workload.
- **CMake 3.22+** (included with Visual Studio or standalone).
- **Git** & **Node.js 20+** (for running the JavaScript verification suites).
- *(Automatic)*: JUCE 8.0.6 and the Microsoft WebView2 NuGet SDK (`1.0.2849.39`) are fetched and extracted automatically during CMake configuration.

### macOS (Apple Silicon M1–M4 & Intel Universal)
- **Xcode 14+** and Command Line Tools (`xcode-select --install`).
- **CMake 3.22+** (`brew install cmake`).
- Builds universal binaries (`arm64` and `x86_64`) targeting macOS 10.15+.

### Linux (Ubuntu, Debian, Fedora, Arch)
By default on Linux, `AS42_USE_WEBVIEW` is `OFF` so the native JUCE Dieter Rams vector GUI compiles without WebKitGTK dependencies:
```bash
sudo apt-get update && sudo apt-get install -y \
    build-essential \
    cmake \
    git \
    pkg-config \
    libasound2-dev \
    libjack-jackd2-dev \
    libfreetype6-dev \
    libx11-dev \
    libxinerama-dev \
    libxrandr-dev \
    libxcursor-dev \
    libxcomposite-dev \
    libgl1-mesa-dev
```
*(Optional: install `libwebkit2gtk-4.1-dev` and `libcurl4-openssl-dev` if passing `-DAS42_USE_WEBVIEW=ON`).*

---

## 2. Multi-Platform Build Commands

### macOS (Universal AUv2, VST3, Standalone)
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"
cmake --build build --config Release --parallel
```
*Artifacts produced:*
- `build/BRAUN_AS42_artefacts/Release/AU/BRAUN_AS42.component`
- `build/BRAUN_AS42_artefacts/Release/VST3/BRAUN_AS42.vst3`
- `build/BRAUN_AS42_artefacts/Release/Standalone/BRAUN_AS42.app`

### Windows (VST3 & Standalone Executable)
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel
```
*Artifacts produced:*
- `build/BRAUN_AS42_artefacts/Release/VST3/BRAUN_AS42.vst3`
- `build/BRAUN_AS42_artefacts/Release/Standalone/BRAUN_AS42.exe`

### Linux (VST3 & Standalone Binary)
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DAS42_USE_WEBVIEW=OFF
cmake --build build --config Release --parallel
```
*Artifacts produced:*
- `build/BRAUN_AS42_artefacts/Release/VST3/BRAUN_AS42.vst3`
- `build/BRAUN_AS42_artefacts/Release/Standalone/BRAUN_AS42`

---

## 3. Build Configuration Flags

- **`AS42_BUILD_TESTS`** (`ON` by default): Builds all 4 automated C++ test executables (`dsp_tests`, `challenger_stress_tests`, `adversarial_challenge_suite`, `plugin_lifecycle_tests`). Set to `OFF` for minimal distribution builds (`-DAS42_BUILD_TESTS=OFF`).
- **`AS42_USE_WEBVIEW`** (`ON` on Windows/macOS, `OFF` on Linux by default): Enables the embedded WebView2 / WKWebView hybrid UI alongside the Native JUCE GUI.
- **Compiler Optimization Flags:**
  - **MSVC (Windows):** `/utf-8 /W4 /O2 /fp:precise /arch:AVX2` for optimized SIMD vector execution and deterministic IEEE-754 floating-point precision.
  - **Clang / GCC (macOS & Linux):** `-O3 -Wall -Wextra` with strict IEEE-754 floating-point safety.

---

## 4. Comprehensive Verification Suite (602 Core Tests + 64 Probes)

The AS 42 maintains a two-tier verification suite covering the client-side Web Audio synthesis architecture, embedded asset integrity, and the real-time C++20 DSP & JUCE `AudioProcessor` lifecycle.

### Tier 1: JavaScript Master Verification Runner (587 Assertions)
Run the master verification runner:

```bash
node tests/verify.mjs
```

#### Test Suite Breakdown:
1. **Verification Checklist (`test/verify-checklist.mjs`):**
   - 16 core DSP specification criteria (11 modal scales, waveshaper bounds, feedback loop normalization, 4 factory presets, dynamic release scaling).
2. **Web Assets & APVTS Roundtrip (`test/web-assets-and-mime-stress.mjs`):**
   - 48 tests verifying SHA-256 asset integrity inside `build/web_assets.zip`, MIME type resolution, and echo-free bidirectional APVTS parameter roundtrips.
3. **Core DSP, UI & Web MIDI Test Suite (`npm test`):**
   - **523 tests across 111 test suites** running on Node.js's native test runner, including `standalone-startup-drone-guard.test.js` and `sub-bass-freeze-safeguard.test.js` validating 75 Hz sub-bass roll-off, soft limiting bounded by $\le 0.88$, clickless unfreeze slew (< 200 ms), and emergency panic flush.

### Tier 2: Native C++20 DSP & Lifecycle CTest Suite (79 Assertions across 4 Suites)
Execute all compiled C++ test executables via CTest:

```bash
ctest --test-dir build -C Release --output-on-failure
```

*Test Target Summary:*
- **`dsp_tests` (48 unit tests):** Validates biquad zero-crossing continuity, multi-steal pitch locks, 15 ms anti-click drone ON/OFF gating, Hermite limiter bounds, tape saturation feedback stability, 24-voice allocation, MIDI pitch tracking, soft compressor dynamics, freeze recirculation, and 192 kHz / 384 kHz dynamic FDN stability.
- **`challenger_stress_tests` (10 stress tests):** Verifies block sizes from 32 to 2048 samples, multiple sample rates (44.1 kHz to 192.0 kHz), rapid parameter sweeps, polyphonic voice stealing race conditions, and **0 heap allocations (0 bytes allocated)** during real-time `processBlock()`.
- **`adversarial_challenge_suite` (11 challenge tests):** Confirms zero NaNs, Infinities, or denormals under pathological input signals, DC offset bounded below `0.00025`, and continuous voice stealing fades.
- **`plugin_lifecycle_tests` (10 integration tests):** Validates `wrapperType_Standalone` cold-boot drone/freeze/power disarm vs `wrapperType_VST3` DAW session recall, VST3 `updateHostDisplay` program sync, click-free 45 ms $C^1$ Hermite power-off with active drones across 1–8192 sample blocks, idle-to-Standby recall silence without cold drone bursts, Octave-Up pitch range (`20–1000 Hz`), 16-property `UIExtendedState` persistence, live Win32 + WebView2 minimize/restore & VST3 child-HWND `SW_HIDE`/`SW_MINIMIZE`, concurrent audio/message thread state-recall stress, 50 ms power-off tail guard, and `WebResourceManager` binary-first path-traversal rejection.

*Expected Result:*
```text
100% tests passed, 0 tests failed out of 4
```
