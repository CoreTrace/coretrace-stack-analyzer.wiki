# Diagnostic Rule Catalog

This page documents the **actual `ruleId` values** produced by the current implementation (`src/analyzer/DiagnosticEmitter.cpp` + `src/report/ReportSerialization.cpp`).

---

## How Rule IDs Are Computed

Serialization uses this strategy:

1. If a diagnostic has an explicit `ruleId`, use it.
2. Otherwise, fallback to `enumToString(errCode)` (for example `StackBufferOverflow`).

This means every JSON/SARIF diagnostic has a non-empty `ruleId`.

---

## Explicit Rule IDs (Current)

| Rule ID | Typical Severity | Notes |
|--------|-------------------|-------|
| `DuplicateIfCondition` | Warning | Duplicate condition in `if`/`else if` chain. |
| `UninitializedLocalRead` | Warning | Read-before-definite-initialization path. |
| `UninitializedLocalVariable` | Warning | Declared but never definitely initialized. |
| `ConstParameterNotModified.Pointer` | Info | Pointer parameter not used to mutate pointee. |
| `ConstParameterNotModified.PointerConstOnly` | Info | Pointer can often become pointer-to-const. |
| `ConstParameterNotModified.Reference` | Info | Non-rvalue reference not used to mutate referent. |
| `ConstParameterNotModified.ReferenceRvaluePreferValue` | Info | Rvalue reference not mutating referent; value/const-ref may be better. |
| `ResourceLifetime.MissingRelease` | Warning | Missing release for acquired resource. |
| `ResourceLifetime.DoubleRelease` | Error | Potential double release / ownership mismatch. |
| `ResourceLifetime.MissingDestructorRelease` | Warning | Class field resource acquired but not released in destructor. |
| `ResourceLifetime.IncompleteInterproc` | Warning | Inter-procedural resource reasoning is incomplete. |

---

## Fallback Rule IDs (From `errCode`)

The following IDs are produced via fallback (`ruleId` unset in emitter):

- `StackBufferOverflow`
- `NegativeStackIndex`
- `VLAUsage`
- `StackPointerEscape`
- `MemcpyWithStackDest`
- `MultipleStoresToStackBuffer`
- `AllocaUserControlled`
- `AllocaTooLarge`
- `AllocaUsageWarning`
- `InvalidBaseReconstruction`
- `SizeMinusOneWrite`
- `StackFrameTooLarge`
- `None` (used by recursion/infinite-recursion summary diagnostics)

---

## Severity Notes

- Some families have **dynamic severity**:
  - `InvalidBaseReconstruction`: warning or error depending on out-of-bounds certainty.
  - `AllocaUserControlled`: warning by default, escalated to error in recursive contexts.
- For CI gates, prefer severity filtering in addition to `ruleId`.

---

## JSON/SARIF Tips

- JSON severity is emitted as enum text (`INFO`, `WARNING`, `ERROR`).
- SARIF severity uses `note`, `warning`, `error`.
- Use [Output Formats](Output-Formats) for exact field layout examples.
