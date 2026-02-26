# CoreTrace Stack Analyzer

**Static stack usage and safety analysis for C/C++ code** -- detects stack overflows, stack-buffer issues, VLA/alloca risks, resource-lifetime bugs, uninitialized reads, and quality issues.

CoreTrace Stack Analyzer is a static analysis tool working on LLVM IR and C/C++ source files. It integrates with CI/CD pipelines via GitHub Actions, Docker, JSON, and SARIF reports compatible with GitHub Code Scanning.

---

## User Guide

For users who want to **analyze their C/C++ code** with the tool.

| Page | Description |
|------|-------------|
| [Getting Started](Getting-Started) | Installation, first scan, understanding results |
| [CLI Reference](CLI-Reference) | Complete command-line options reference |
| [Analysis Categories](Analysis-Categories) | All diagnostic checks explained with examples |
| [Analysis Profiles](Analysis-Profiles) | `fast` vs `full` precision/performance tradeoff |
| [Output Formats](Output-Formats) | Human-readable, JSON, and SARIF output |
| [External Models](External-Models) | Resource lifetime and stack escape model files |
| [Filtering and Configuration](Filtering-and-Configuration) | File, directory, and function filters |
| [Diagnostic Rule Catalog](Diagnostic-Rule-Catalog) | Rule IDs emitted in JSON/SARIF and severity mapping |
| [CI/CD Integration](CI-CD-Integration) | GitHub Actions, Docker, compile_commands.json |
| [Troubleshooting](Troubleshooting) | Common issues and solutions |

---

## Developer Guide

For contributors who want to **understand, modify, or extend** the analyzer source code.

| Page | Description |
|------|-------------|
| [Architecture Overview](Architecture-Overview) | High-level design, module map, data flow |
| [Analyzer Modules Architecture](Analyzer-Modules-Architecture) | Detailed split of analyzer orchestration modules |
| [Analysis Pipeline](Analysis-Pipeline) | How analysis passes are orchestrated |
| [Adding a New Check](Adding-a-New-Check) | Step-by-step guide to implement a new diagnostic |
| [Test Infrastructure](Test-Infrastructure) | Regression tests, unit tests, fixtures |
| [Build System](Build-System) | CMake configuration, dependencies, targets |
| [Code Style and Conventions](Code-Style-and-Conventions) | Formatting, naming, patterns |
| [Public API and Library Mode](Public-API-and-Library-Mode) | Using the analyzer as a C++ library |

---

## Quick Start

```bash
# Build
./build.sh --type Release

# Analyze a single file
./build/stack_usage_analyzer main.cpp -I./include

# Analyze a project with compile_commands.json
./build/stack_usage_analyzer --compile-commands=build/compile_commands.json

# Get JSON output for CI
./build/stack_usage_analyzer main.cpp --format=json
```

---

## Key Features

- **16 diagnostic families** with sub-rules for resources/const-correctness/uninitialized usage
- **Cross-TU analysis**: track resource lifetimes and uninitialized variables across translation units
- **External model files**: define API ownership semantics without modifying analyzer code
- **Multiple output formats**: human-readable, JSON, SARIF 2.1.0 (GitHub Code Scanning)
- **CI/CD ready**: GitHub Actions module, Docker images, policy gates
- **Library mode**: embed the analyzer in your own tools via the C++ API
- **Parallel analysis**: `--jobs=N` for multi-file scanning
