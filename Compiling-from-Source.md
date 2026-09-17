# Compiling from Source (Multi-Platform Build Guide)

The BRAUN AS 42 builds using **CMake 3.22+** across Windows, macOS, and Linux.

---

## 1. System Requirements & Dependencies

### Windows 10 / 11
- **Visual Studio 2022** with "Desktop development with C++".
- **CMake 3.22+**.
- *(Automatic)*: Microsoft WebView2 NuGet package is fetched and unpacked automatically.

### macOS (Apple Silicon & Intel Universal)
- **Xcode 14+** and Command Line Tools.
- **CMake 3.22+**.

### Linux (Ubuntu, Debian, Pop!_OS)
Install the required development packages:
```bash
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

## 2. Build Commands

### macOS (Universal Binary: AU, VST3, Standalone)
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release -DCMAKE_OSX_ARCHITECTURES="arm64;x86_64"
cmake --build build --config Release -j
```

### Linux (VST3 & Standalone Executable)
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -j
```

### Windows (VST3 & Standalone Exe)
```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

---

## 3. Build Flags & Options

- **`AS42_BUILD_TESTS`** (`ON` by default): Controls whether automated C++ DSP test executables (`dsp_tests`, `challenger_stress_tests`, `adversarial_challenge_suite`) are configured and built. Pass `-DAS42_BUILD_TESTS=OFF` for faster packaging.

---

## 4. Running the Tests

### C++ DSP Verification Suite (CTest)
```bash
ctest --test-dir build -C Release --output-on-failure
```
*Expected result:*
```
100% tests passed, 0 tests failed out of 3
```

### JavaScript Web Audio Test Suite
```bash
npm test
```
*Expected result:*
```
ℹ tests 454
ℹ suites 98
ℹ pass 454
ℹ fail 0
```
