# CLI Reference

## Usage

```
stack_usage_analyzer <file.ll|.c|.cpp> [file2 ...] [options]
```

Input files can be LLVM IR (`.ll`), C (`.c`), or C++ (`.cpp`, `.cc`, `.cxx`).

---

## Analysis Options

| Option | Default | Description |
|--------|---------|-------------|
| `--mode=ir\|abi` | `ir` | Analysis mode. `ir` = pure LLVM IR sizes. `abi` = includes ABI calling convention overhead. |
| `--analysis-profile=fast\|full` | `full` | Precision/speed tradeoff. See [Analysis Profiles](Analysis-Profiles). |
| `--stack-limit=<value>` | `8MiB` | Stack size overflow threshold. Accepts bytes or units (e.g., `8KiB`, `1MiB`, `2GiB`). |
| `--jobs=<N\|auto>` | `1` | Parallel jobs for multi-file loading, analysis, and cross-TU summary build. |
| `--assume-external-frame=<value>` | off | Charge `<value>` (bytes, or `KiB`/`MiB`/`GiB`) per **unresolved** call instead of reporting max stack as unknown. `0` ignores such calls. |
| `--timing` | off | Print compilation/analysis timings to stderr, including the aggregated hotspot ranking. |

Without `--assume-external-frame`, a call the analyzer cannot resolve makes the function's
maximum stack **unknown** rather than silently under-counted: an unknown is reported as unknown.

---

## Input Options

| Option | Description |
|--------|-------------|
| `<file> [file2 ...]` | Source or IR files to analyze. |
| `--compile-commands=<path>` | Path to `compile_commands.json` (file or directory). |
| `--compdb=<path>` | Alias for `--compile-commands`. |
| `--compdb-fast` | Strip heavy build flags (optimizations, sanitizers) for faster analysis. |
| `--include-compdb-deps` | Include `_deps` entries from compile database (skipped by default). |
| `-I<dir>` or `-I <dir>` | Add include directory for C/C++ inputs. |
| `-D<name>[=value]` or `-D <name>[=value]` | Define preprocessor macro. |
| `--compile-arg=<arg>` | Pass extra argument to the compiler (repeatable). |
| `--compile-ir-cache-dir=<path>` | Dependency-aware LLVM IR compile cache: reuse IR for unchanged translation units, keyed on source and dependency stamps. |
| `--compile-ir-format=bc\|ll` | Source compilation IR format: `bc` (default, compile to bitcode then parse) or `ll` (textual IR). |

When `--compile-commands` is provided without explicit input files, the analyzer auto-discovers all supported entries from the database.

---

## Output Options

| Option | Default | Description |
|--------|---------|-------------|
| `--format=human\|json\|sarif` | `human` | Output format. |
| `--quiet` | off | Suppress per-function diagnostics entirely. |
| `--warnings-only` | off | Hide info-level diagnostics. In human output, list only functions that still have warnings/errors. |
| `--base-dir=<path>` | - | Strip this base directory from SARIF URIs for relative paths. |
| `--sarif-out=<path>` | - | Write the SARIF report to this file, in addition to stdout. |
| `--demangle` | off | Show demangled C++ function names. |
| `--dump-ir=<path>` | - | Write generated LLVM IR to file (or directory for multiple inputs). |

JSON reports include a root-level `diagnosticsSummary` object,
`{"info": <count>, "warning": <count>, "error": <count>}`, computed from the emitted diagnostics
**after** filtering, so it matches the human summary totals.

---

## Filter Options

| Option | Description |
|--------|-------------|
| `--only-file=<path>` | Only report functions from this source file. |
| `--only-dir=<path>` | Only report functions under this directory. |
| `--exclude-dir=<dir0,dir1>` | Exclude input files under these directories (comma-separated). |
| `--only-function=<name>` | Only report functions matching this name (comma-separated). |
| `--only-func=<name>` | Alias for `--only-function`. |
| `--STL` | Include STL/system library functions (excluded by default). |
| `--dump-filter` | Print filter decisions to stderr for debugging. |

See [Filtering and Configuration](Filtering-and-Configuration) for details.

---

## Model Options

| Option | Description |
|--------|-------------|
| `--resource-model=<path>` | Load external acquire/release rules for resource lifetime analysis. |
| `--escape-model=<path>` | Load external noescape rules (`noescape_arg`) for stack pointer escape analysis. |
| `--buffer-model=<path>` | Load external buffer write rules (`bounded_write` / `unbounded_write`) for copy and string overflow checks. |
| `--resource-cross-tu` | Enable cross-TU resource summaries (default: on). |
| `--no-resource-cross-tu` | Disable cross-TU resource summaries. |
| `--uninitialized-cross-tu` | Enable cross-TU uninitialized summaries (default: on). |
| `--no-uninitialized-cross-tu` | Disable cross-TU uninitialized summaries. |
| `--resource-summary-cache-dir=<path>` | Cache directory for cross-TU **resource** summaries (default: `.cache/resource-lifetime`). |
| `--resource-summary-cache-memory-only` | Use in-memory cache only (no filesystem writes). |

See [External Models](External-Models) for the model file format.

---

## Configuration File

| Option | Description |
|--------|-------------|
| `--config=<path>` | Load an optional `key=value` configuration file. |
| `--print-effective-config` | Print the resolved runtime configuration to stderr. |

CLI flags override config values. `.ctrace-analyzer.cfg` at the repository root is the
conventional name.

```bash
./build/stack_usage_analyzer --config=.ctrace-analyzer.cfg --print-effective-config
```

---

## SMT Options

SMT-assisted reasoning refines results that abstract interpretation alone leaves imprecise. It is
**off by default**: it costs solver time, and the analyzer is expected to be usable without a
solver installed.

| Option | Default | Description |
|--------|---------|-------------|
| `--smt=on\|off` | `off` | Enable SMT-assisted reasoning. |
| `--smt-backend=<name>` | `interval` | Primary backend: `interval`, `z3` or `cvc5`. |
| `--smt-secondary-backend=<name>` | - | Secondary backend for the coupled modes. |
| `--smt-mode=<mode>` | `single` | `single`, `portfolio`, `cross-check` or `dual-consensus`. |
| `--smt-timeout-ms=<N>` | - | Per-query timeout budget. |
| `--smt-budget-nodes=<N>` | - | Per-query complexity budget. |
| `--smt-rules=<csv>` | all | Restrict SMT to selected rule ids, e.g. `recursion,integer-overflow`. |

Modes:

| Mode | Behavior |
|---|---|
| `single` | Run only the primary backend |
| `portfolio` | Run several backends and aggregate |
| `cross-check` | Run the secondary backend only when the primary is inconclusive |
| `dual-consensus` | Require strict agreement across the configured backends |

The Z3 backend is optional and auto-detected (`ENABLE_Z3_BACKEND=ON` by default); install Z3
first (`libz3-dev` + `pkg-config` on Debian/Ubuntu, `brew install z3` on macOS). See
[Build System](Build-System).

```bash
# Baseline: SMT disabled
./build/stack_usage_analyzer file.c

# Interval backend only, restricted to the recursion rules
./build/stack_usage_analyzer file.c --smt=on --smt-backend=interval --smt-rules=recursion

# Z3 primary, interval secondary, portfolio
./build/stack_usage_analyzer file.c --smt=on --smt-backend=z3 \
    --smt-secondary-backend=interval --smt-mode=portfolio --smt-rules=recursion
```

---

## Other Options

| Option | Description |
|--------|-------------|
| `--verbose` | Verbose progress output. |
| `--ct-optnone` | Add `optnone`/`noinline` to user functions when compiling sources. |
| `-h`, `--help` | Show help message and exit. |

---

## Examples

```bash
# Basic analysis
./build/stack_usage_analyzer main.cpp -I./include

# JSON output for CI
./build/stack_usage_analyzer src/*.cpp --format=json --warnings-only

# Analyze using compile database with fast profile
./build/stack_usage_analyzer --compdb=build/compile_commands.json --analysis-profile=fast --jobs=4

# ABI mode with custom stack limit
./build/stack_usage_analyzer main.c --mode=abi --stack-limit=1MiB

# Resource lifetime analysis with external model
./build/stack_usage_analyzer a.c b.c \
  --resource-model=models/resource-lifetime/generic.txt \
  --resource-summary-cache-memory-only \
  --warnings-only

# SARIF to a file for CI upload
./build/stack_usage_analyzer --compdb=build --format=sarif --sarif-out=artifacts/stack-usage.sarif

# Debug: dump generated IR
./build/stack_usage_analyzer main.cpp --dump-ir=./debug/main.ll

# Filter to specific files and functions
./build/stack_usage_analyzer --compdb=build --only-dir=src/ --only-func=main,processData
```
