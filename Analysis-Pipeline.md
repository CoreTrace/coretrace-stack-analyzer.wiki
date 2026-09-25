# Analysis Pipeline

The analysis pipeline is the core orchestration layer that coordinates how a single LLVM module is analyzed.

---

## Entry Point

The public API `analyzeModule(llvm::Module&, const AnalysisConfig&)` in `StackUsageAnalyzer.cpp` delegates to `AnalysisPipeline`.

```cpp
AnalysisResult analyzeModule(llvm::Module& mod, const AnalysisConfig& config);
```

---

## Pipeline Stages

### Stage 1: Module Preparation

**File**: `src/analyzer/ModulePreparationService.cpp`

Builds `ModuleAnalysisContext` (or `PreparedModule`) containing:
- Local stack sizes for every function
- Filtered call graph (edges between analyzed functions)
- Recursion metadata (cycle detection, infinite self-recursion heuristic via DominatorTree)
- Function-level metadata (has dynamic alloca, is recursive, etc.)

This stage is **pure computation** with no diagnostic side effects. The `PreparedModule` is reusable and testable independently.

### Stage 2: Analysis Pass Execution

Each analysis module is invoked on the prepared module. Passes are independent and can run on any function:

| Pass | What it does |
|------|-------------|
| `StackComputation` | Computes max stack including callees, detects overflow |
| `StackBufferAnalysis` | Detects buffer overflow via GEP + store analysis |
| `DynamicAlloca` | Detects VLAs, user-controlled alloca, oversized alloca |
| `AllocaUsage` | Classifies alloca usage patterns |
| `MemIntrinsicOverflow` | Checks memcpy/memset sizes against buffer bounds |
| `StackPointerEscape` | Detects stack address leaks (store, callback, return) |
| `ResourceLifetimeAnalysis` | Model-driven acquire/release checking |
| `UninitializedVarAnalysis` | Detects reads before writes |
| `DuplicateIfCondition` | Detects duplicate conditions in if-else chains |
| `ConstParamAnalysis` | Detects parameters that could be const |
| `SizeMinusKWrites` | Detects off-by-one patterns |
| `InvalidBaseReconstruction` | Detects unsafe pointer arithmetic |
| `IntRanges` | Integer range analysis (used by other passes) |

### Stage 3: Reachability Filtering

**File**: `src/analysis/Reachability.cpp`

Filters out findings in unreachable code. Uses static reachability heuristics to annotate findings:
- Detached basic blocks (no predecessors)
- Blocks dominated by `unreachable` terminator paths
- Multi-predecessor blocks where all paths are unreachable

### Stage 4: Location Resolution

**File**: `src/analyzer/LocationResolver.cpp`

Converts LLVM debug locations (`!dbg` metadata) to source coordinates:
- Primary: instruction debug location
- Fallback: debug intrinsics (`dbg.declare`, `dbg.value`) for allocas
- Normalization: line/column numbers, file paths

### Stage 5: Diagnostic Emission

**File**: `src/analyzer/DiagnosticEmitter.cpp`

Converts raw analysis findings into `Diagnostic` structs:
- Assigns rule IDs (e.g., `StackBufferOverflow`, `ResourceLifetime.MissingRelease`)
- Sets severity (`Info`, `Warning`, `Error`)
- Formats human-readable messages with alias paths, index values, etc.
- Assigns CWE identifiers
- Computes SARIF-compatible source ranges

### Stage 6: SMT Refinement (optional)

**Files**: `include/analysis/smt/SmtRefinement.hpp`, `include/analysis/smt/SolverTypes.hpp`

Off by default. When `--smt=on`, findings that abstract interpretation left imprecise are handed
to a solver backend, which can confirm or discharge them.

- Backends: `interval` (built in), `z3` and `cvc5` (optional, auto-detected at build time).
- Modes: `single`, `portfolio`, `cross-check` (secondary only when the primary is inconclusive)
  and `dual-consensus` (strict agreement).
- Budgets: `--smt-timeout-ms` per query, `--smt-budget-nodes` per query complexity.
- Scope: `--smt-rules=<csv>` restricts refinement to selected rule families.

A query is built from the ranges known **at the program point** of the access; a query that would
carry no range constraint is not sent to a solver at all, since it could not decide anything.
Path conditions reaching that point are part of the query, so a branch that makes an access
unreachable is taken into account rather than ignored.

Design notes live in `docs/architecture/smt-solver-integration.md` and
`docs/architecture/smt-implementation-plans.md`.

---

## Shared Analysis Infrastructure

Several passes need the same LLVM-derived facts. Rather than each rebuilding them, they are
computed once per function and shared:

- **Reaching definitions come from MemorySSA**, not from hand-written slot reasoning. The
  previous ad-hoc reasoning was replaced by MemorySSA-backed reaching definitions, which is what
  made the initialization and resource rules agree on what a load can see.
- Dominator trees, call graph information and per-function traversals are built once and reused
  across passes, so adding a rule does not add a module walk.
- Intermediate artifacts are kept between passes of the same run.

`--timing` reports traversal estimates per step (`module` / `function` / `instruction`) and by
execution model (`subscriber-compatible` vs `independent`), plus a process-level hotspot summary
sorted by cumulative time. `CTRACE_HOTSPOT_TOP=<N>` controls how many hotspots are printed
(default 20, max 200).

See `docs/architecture/llvm-analysis-integration.md` and
`docs/architecture/pipeline-subscriber-classification.md`.

---

## Resource Ownership

Resource lifetime uses a **flow-sensitive ownership engine** driven by the external resource
model: acquire and release sites are matched along control flow, so a release on one path and
not another, a double release, a use after release and a released handle escaping through a
returned owner are each distinguishable.

When ownership cannot be decided, the pass says so — `ResourceLifetime.AnalysisIncomplete` —
rather than silently reporting nothing. See [External Models](External-Models) and
[Diagnostic Rule Catalog](Diagnostic-Rule-Catalog).

---

## Function Filtering

Before analysis, the pipeline applies function filtering:

1. **STL filter** (`FunctionFilter.cpp`): excludes standard library, system, and third-party functions by default (override with `--STL`)
2. **Name/path filters**: `--only-function`, `--only-file`, `--only-dir` are applied post-analysis during result filtering

---

## Analysis Profile Impact

The `fast` profile modifies pass behavior:
- `StackBufferAnalysis`: skips functions > 1200 IR instructions, limits to 16 GEP sites/function, disables alias backtracking
- `MultipleStores` (within `StackBufferAnalysis`): limits to 32 store sites/function

All other passes run identically in both profiles.

---

## Parallelism

Within a single module, analysis is sequential. Parallelism occurs at the multi-file level:
- Module loading is parallelized with `--jobs=<N|auto>`
- Cross-TU summary extraction is parallelized per module
- Without cross-TU, each file can be analyzed independently in parallel

A run that needs cross-TU summaries — resource lifetime, uninitialized variables, or global
read-before-write, and more than one input — takes the shared module-loading path so every pass
sees the same loaded modules; otherwise each module is loaded directly.

`--compile-ir-cache-dir=<path>` adds a dependency-aware IR cache across runs: a translation unit
whose sources and dependencies are unchanged is not recompiled.
