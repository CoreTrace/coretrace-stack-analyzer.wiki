# CoreTrace Stack Analyzer

**Static stack usage and safety analysis for C/C++ code** -- detects stack overflows,
stack-buffer issues, VLA/alloca risks, recursion without a base case, resource-lifetime bugs,
uninitialized reads, integer-overflow patterns in size computations, null dereferences, TOCTOU
and command-injection patterns, and quality issues.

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
| [Diagnostic Rule Catalog](Diagnostic-Rule-Catalog) | Every rule ID, its severity and its CWE |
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

- **30+ rule IDs** across memory safety, stack budget, recursion, integer handling,
  initialization, resource lifetime, injection/sequencing and code quality — each carrying the
  CWE it maps to
- **Cross-TU analysis**: resource lifetimes, uninitialized variables and global read-before-write
  across translation units
- **External model files**: describe API ownership, escape and buffer-write semantics without
  touching analyzer code
- **SMT-assisted refinement** (`--smt=on`): optional `interval`, `z3` or `cvc5` backends, with
  single, portfolio, cross-check and dual-consensus modes
- **Multiple output formats**: human-readable, JSON, SARIF 2.1.0 with per-rule CWE tags and
  `security-severity` for GitHub Code Scanning
- **CI/CD ready**: GitHub Actions module, Docker images, policy gates
- **Library mode**: embed the analyzer in your own tools via the C++ API
- **Parallel analysis**: `--jobs=N|auto`, plus a dependency-aware IR compile cache

### Honest about what it could not prove

Two rules, `UninitializedLocalRead.AnalysisIncomplete` and `ResourceLifetime.AnalysisIncomplete`,
report that the analysis **did not converge** rather than a property of the code. They are
emitted as `Info` with no CWE, so they neither rank among security findings nor fail a build —
but a clean report that contains them means *nothing was proven*, not *nothing is wrong*.

Likewise, an unresolved call makes a function's maximum stack **unknown** rather than
under-counted; `--assume-external-frame=<value>` charges a fixed budget per unresolved call
instead.
