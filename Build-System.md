# Build System

The project uses CMake 3.16+ with C++20 and LLVM as the primary dependency.

---

## CMake Configuration

### Quick Build

```bash
./build.sh --type Release
```

### Manual CMake

```bash
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DLLVM_DIR=/usr/lib/llvm-20/lib/cmake/llvm \
  -DClang_DIR=/usr/lib/llvm-20/lib/cmake/clang \
  -DLLVM_LINK_LLVM_DYLIB=ON

cmake --build build -j$(nproc)
```

---

## CMake Options

| Option | Default | Description |
|--------|---------|-------------|
| `BUILD_CLI` | `ON` | Build the `stack_usage_analyzer` CLI binary |
| `BUILD_SHARED_LIB` | `ON` | Reserved compatibility option (current target is still `stack_usage_analyzer_lib` static library) |
| `BUILD_ANALYZER_UNIT_TESTS` | `OFF` | Build unit tests (standalone builds only) |
| `ENABLE_STACK_USAGE` | `ON` | Emit per-function `.su` files |
| `ENABLE_Z3_BACKEND` | `ON` | Build the optional Z3 SMT backend **if Z3 is available** (auto-detected) |
| `ENABLE_WARN_PADDED` | `ON` | Enable `-Wpadded` warnings |
| `ENABLE_WARN_REORDER_INIT_LIST` | `ON` | Enable `-Wreorder-init-list` when supported |
| `ENABLE_DEBUG_ASAN` | `OFF` | Enable AddressSanitizer + debug symbols |
| `LLVM_LINK_LLVM_DYLIB` | `ON` | Link against `libLLVM` shared library |

---

## CMake Targets

| Target | Type | Description |
|--------|------|-------------|
| `stack_usage_analyzer_lib` | Static library | Core analysis engine |
| `coretrace::stack_usage_analyzer_lib` | Alias | For FetchContent consumers |
| `stack_usage_analyzer` | Executable | CLI tool (requires `BUILD_CLI=ON`) |
| `stack_usage_analyzer_unit_tests` | Executable | Unit tests (requires `BUILD_ANALYZER_UNIT_TESTS=ON`) |
| `format` | Custom | Run clang-format on all sources |
| `format-check` | Custom | Verify clang-format compliance |

---

## Dependencies

### Required

| Dependency | Minimum Version | How It's Found |
|-----------|----------------|----------------|
| LLVM | 19 | `find_package(LLVM REQUIRED CONFIG)` |
| Clang | (matches LLVM) | Via LLVM |

### FetchContent (auto-downloaded)

| Dependency | Repository | Purpose |
|-----------|-----------|---------|
| `coretrace-compiler` | `CoreTrace/coretrace-compiler` | C/C++ to LLVM IR compilation |
| `coretrace-logger` | `CoreTrace/coretrace-log` | Structured logging |

Both are fetched from `main` branch during CMake configure.

---

## LLVM Linking

The default mode is **dynamic linking** (`LLVM_LINK_LLVM_DYLIB=ON`), which links against `libLLVM.so`/`libLLVM.dylib`.

If dynamic linking is not available, set `LLVM_LINK_LLVM_DYLIB=OFF` to link individual LLVM component libraries (`core`, `irreader`, `support`).

---

## Build Script (`build.sh`)

The `build.sh` wrapper auto-detects LLVM/Clang:

**macOS**: uses `brew --prefix llvm` to find Homebrew LLVM.

**Linux**: uses `llvm-config` to locate LLVM CMake configs.

### Options

```bash
./build.sh --type Release          # Build type
./build.sh --generator Ninja       # CMake generator
./build.sh --jobs 8                # Parallel jobs
./build.sh --build-dir out/build   # Custom output dir
./build.sh --clean                 # Clean before build
./build.sh --configure-only        # Only run CMake configure
./build.sh --llvm-dir /path/...    # Override LLVM path
./build.sh --clang-dir /path/...   # Override Clang path
```

### Environment Variables

| Variable | Description |
|----------|-------------|
| `LLVM_DIR` | Path to LLVM CMake config directory |
| `Clang_DIR` | Path to Clang CMake config directory |
| `DEBUG_ASAN` | Set to `ON` to enable AddressSanitizer |

---

## Consuming as a Library

Other CMake projects can consume the analyzer via FetchContent:

```cmake
include(FetchContent)
FetchContent_Declare(
    stack-analyzer
    GIT_REPOSITORY https://github.com/CoreTrace/coretrace-stack-analyzer.git
    GIT_TAG main
)
FetchContent_MakeAvailable(stack-analyzer)

target_link_libraries(my_tool PRIVATE coretrace::stack_usage_analyzer_lib)
```

See `extern-project/` for a complete example.

---

## Formatting

### Run Formatter

```bash
./scripts/format.sh
# or
cmake --build build --target format
```

### Check Formatting

```bash
./scripts/format-check.sh
# or
cmake --build build --target format-check
```

Target version: `clang-format` 20 (used in CI).

---

## AddressSanitizer

Enable ASAN for debugging:

```bash
./build.sh --type Debug
# Then rebuild with ASAN:
cmake -S . -B build -DENABLE_DEBUG_ASAN=ON ...
cmake --build build
```

Or via environment:

```bash
DEBUG_ASAN=ON ./build.sh --type Debug
```

ASAN flags are applied to both the library and CLI binary.

---

## Optional Z3 SMT Backend

`ENABLE_Z3_BACKEND` is `ON` by default and **auto-detects** Z3: the build succeeds without it,
and the analyzer simply has one backend fewer. Install Z3 first to get it:

```bash
# Debian/Ubuntu
sudo apt-get install libz3-dev pkg-config
# macOS
brew install z3
```

```bash
# Auto-detect (default)
cmake -S . -B build

# Force-disable
cmake -S . -B build -DENABLE_Z3_BACKEND=OFF

# Force-enable (fails if Z3 is missing)
cmake -S . -B build -DENABLE_Z3_BACKEND=ON
```

The backend is selected at run time with `--smt-backend=z3`; SMT itself stays off unless
`--smt=on` is passed. See [CLI Reference](CLI-Reference#smt-options).
