# Troubleshooting

## Build Issues

### LLVM not found

```
CMake Error: Could not find a package configuration file provided by "LLVM"
```

Set the paths manually:

```bash
LLVM_DIR=/usr/lib/llvm-20/lib/cmake/llvm \
Clang_DIR=/usr/lib/llvm-20/lib/cmake/clang \
./build.sh
```

On macOS with Homebrew:

```bash
LLVM_DIR=$(brew --prefix llvm)/lib/cmake/llvm \
Clang_DIR=$(brew --prefix llvm)/lib/cmake/clang \
./build.sh
```

### LLVM version too old

The analyzer requires LLVM 19+. Check your version:

```bash
llvm-config --version
```

### Linking errors with LLVM

The default configuration uses `LLVM_LINK_LLVM_DYLIB=ON` (dynamic linking). If your LLVM installation doesn't provide `libLLVM.so`/`libLLVM.dylib`, try:

```bash
cmake -S . -B build -DLLVM_LINK_LLVM_DYLIB=OFF ...
```

---

## Analysis Issues

### "No analyzable functions" on every file

- Check that include paths are correct (`-I`)
- Verify the compile database entries point to existing files
- Use `--timing` to see if compilation fails silently
- Try `--dump-ir=debug/` to inspect the generated IR

### Cross-platform compile database mismatch

A `compile_commands.json` generated on macOS often fails in Linux CI:

```
fatal error: 'TargetConditionals.h' file not found
```

Solutions:
- Generate the compile database on the same platform as the analyzer
- Use `--compdb-fast` to strip platform-specific flags
- Extend the Docker image with needed headers

### Analysis is too slow

- Switch to `--analysis-profile=fast`
- Use `--jobs=<N>` for parallel processing
- Use `--exclude-dir` to skip third-party code
- Use `--compdb-fast` to speed up compilation from compile databases
- Use `--resource-summary-cache-memory-only` to avoid filesystem I/O
- Use `--compile-ir-cache-dir=<path>` so unchanged translation units are not recompiled between runs
- Turn SMT off, or narrow it with `--smt-rules=<csv>` — solver queries are the expensive part
- Run `--timing` to see where the time actually goes; it prints a hotspot ranking sorted by
  cumulative time (`CTRACE_HOTSPOT_TOP=<N>`)

### Too many false positives

- Use `--warnings-only` to focus on important findings
- Use `--escape-model` to suppress false stack escape warnings
- Use `--buffer-model` so copy and string APIs are recognised with their real size arguments,
  including the fortified `*_chk` forms an optimized build emits
- Try `--smt=on` with a backend: SMT refinement is what discharges findings abstract
  interpretation alone leaves imprecise
- Use `--only-dir` or `--only-file` to focus on your code
- Exclude third-party code with `--exclude-dir=_deps,vendor,third_party`

### Resource lifetime false positives

- Check that your `--resource-model` has correct acquire/release pairings
- Verify arg indices match the actual function signatures (0-based)
- Add `noeffect` entries for callees that neither release nor retain what they receive; without
  them the engine cannot conclude and reports it
- Use `if_ret==0` / `if_ret!=null` when an API only transfers ownership on success
- Use `ResourceLifetime.IncompleteInterproc` warnings to identify missing model entries
- `ResourceLifetime.AnalysisIncomplete` (Info) means the analysis did **not** conclude — it is a
  gap to close in the model, not a clean result
- Enable cross-TU summaries for better precision with multi-file projects

See [External Models](External-Models).

---

## Docker Issues

### Stale compile_commands.json paths

If the compile database was generated in a different checkout root (e.g., `/tmp/ci-build/...`) while the repo is mounted at `/workspace`, the Docker entrypoint automatically creates a compatibility symlink when safe.

### Permission errors in Docker

Run with matching user/group:

```bash
docker run --rm \
  -u "$(id -u):$(id -g)" \
  -v "$PWD:/workspace" \
  coretrace-stack-analyzer
```

---

## CI Issues

### "Analyzer binary not found"

The CI adapter looks for the binary at `build/stack_usage_analyzer` by default. Override with:

```bash
python3 scripts/ci/run_code_analysis.py --analyzer /path/to/stack_usage_analyzer ...
```

### "No input files selected"

Check that:
- `compile_commands.json` exists and is valid JSON
- Source files referenced in the database actually exist
- `--exclude` patterns are not too broad
- Enable `--inputs-from-git` as a fallback

### SARIF upload fails

Ensure the workflow has the correct permissions:

```yaml
permissions:
  contents: read
  security-events: write
```

---

## Debugging Tips

### Dump generated LLVM IR

```bash
./build/stack_usage_analyzer main.cpp --dump-ir=debug/main.ll
```

Inspect the IR to understand what the analyzer sees.

### Trace filter decisions

```bash
./build/stack_usage_analyzer --compdb=build --only-dir=src/ --dump-filter 2>filter.log
```

### Inspect the effective configuration

```bash
./build/stack_usage_analyzer --config=.ctrace-analyzer.cfg --print-effective-config
```

Prints the resolved configuration to stderr — the fastest way to see whether a flag, the config
file or an auto-selected profile won.

### Enable timing

```bash
./build/stack_usage_analyzer --compdb=build --timing 2>timing.log
```

Shows per-file compilation and analysis times, plus cross-TU summary iteration times.

### Verbose logging

The analyzer uses `coretrace-logger`. Debug-level logging is available but not exposed via CLI flags by default. Look for status lines on stderr for inter-procedural analysis status.
