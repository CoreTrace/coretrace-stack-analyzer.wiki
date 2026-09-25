# Diagnostic Rule Catalog

The **actual `ruleId` values** the current implementation produces
(`src/analyzer/DiagnosticEmitter.cpp` + `src/report/ReportSerialization.cpp`), with the CWE each
one carries.

---

## How Rule IDs Are Computed

1. If a diagnostic has an explicit `ruleId`, use it.
2. Otherwise fall back to `enumToString(errCode)`, for example `StackBufferOverflow`.

Every JSON and SARIF diagnostic therefore has a non-empty `ruleId`.

## CWE tags

Diagnostics carry a CWE identifier, which SARIF exposes as a rule tag and as
`security-severity`. **A rule without a CWE is deliberate**, not an omission: it marks a finding
that is a pattern to know about or an analysis limitation, not a weakness — so it does not get
ranked among security findings.

---

## Memory safety

| Rule ID | Severity | CWE |
|---|---|---|
| `StackBufferOverflow` | Error | `CWE-121` / `CWE-787` (global storage), `CWE-124` / `CWE-127` (under-write / under-read), `CWE-125` |
| `NegativeStackIndex` | Error | `CWE-124` / `CWE-127` |
| `OutOfBoundsRead.MissingNullTerminator` | Warning | `CWE-125` |
| `OutOfBoundsRead.HeapIndex` | Warning | `CWE-125` |
| `MemcpyWithStackDest` | Warning | `CWE-121` with an explicit length, `CWE-120` without |
| `SizeMinusOneWrite` | Warning | `CWE-191` |
| `InvalidBaseReconstruction` | Warning or Error | `CWE-823` |
| `NullPointerDereference` | Error, Warning when the path is conditional | `CWE-476` |
| `TypeConfusion.IncompatibleStructView` | Warning | `CWE-843` |
| `MultipleStoresToStackBuffer` | Warning | — |
| `StackPointerEscape` | Warning | `CWE-562` |

## Stack budget and recursion

| Rule ID | Severity | CWE |
|---|---|---|
| `StackFrameTooLarge` | Error | — |
| `AllocaUserControlled` | Warning, Error in a recursive context | `CWE-770` |
| `AllocaTooLarge` | Warning | `CWE-789` |
| `AllocaUsageWarning` | Warning | `CWE-770` |
| `VLAUsage` | Warning | `CWE-770` |
| `Recursion.Detected` | Info | — (a pattern to know about, not a flaw) |
| `Recursion.Unconditional` | Error | `CWE-674` |

`Recursion.Unconditional` fires on self-recursion with no base case, which will overflow the
stack at run time. `Recursion.Detected` only states that a function is recursive or mutually
recursive.

## Integer handling

| Rule ID | Severity | CWE |
|---|---|---|
| `IntegerOverflow.SizeComputation` | Warning | `CWE-190` |
| `IntegerOverflow.SignedArithmetic` | Warning | `CWE-190` |
| `IntegerConversion.SignedToSize` | Warning | `CWE-195` |
| `IntegerTruncation.SizeComputation` | Warning | `CWE-197` |

## Initialization

| Rule ID | Severity | CWE |
|---|---|---|
| `UninitializedLocalRead` | Warning | `CWE-457` |
| `UninitializedLocalVariable` | Warning | `CWE-457` |
| `InformationExposure.UninitializedStackBytes` | Warning | `CWE-200` |
| `GlobalReadBeforeWrite` | Warning | `CWE-665` |
| `UninitializedLocalRead.AnalysisIncomplete` | **Info**, no CWE | — |

## Resource lifetime

Driven by the external resource model, see [External Models](External-Models).

| Rule ID | Severity | CWE |
|---|---|---|
| `ResourceLifetime.MissingRelease` | Warning | `CWE-772` |
| `ResourceLifetime.MissingDestructorRelease` | Warning | `CWE-772` |
| `ResourceLifetime.DoubleRelease` | Error | `CWE-415` |
| `ResourceLifetime.UseAfterRelease` | Error | `CWE-416` |
| `ResourceLifetime.ReleasedHandleEscapes` | Warning | `CWE-416` |
| `ResourceLifetime.IncompleteInterproc` | Warning, no CWE | — |
| `ResourceLifetime.AnalysisIncomplete` | **Info**, no CWE | — |

## Injection and sequencing

| Rule ID | Severity | CWE |
|---|---|---|
| `CommandInjection.NonLiteralCommand` | Warning | `CWE-78` |
| `TOCTOU.PathCheckThenUse` | Warning | `CWE-367` |

## Code quality

| Rule ID | Severity | CWE |
|---|---|---|
| `DuplicateIfCondition` | Warning | `CWE-561` |
| `ConstParameterNotModified.Pointer` | Info | — |
| `ConstParameterNotModified.PointerConstOnly` | Info | — |
| `ConstParameterNotModified.Reference` | Info | — |
| `ConstParameterNotModified.ReferenceRvaluePreferValue` | Info | — |

---

## The `AnalysisIncomplete` rules

`UninitializedLocalRead.AnalysisIncomplete` and `ResourceLifetime.AnalysisIncomplete` are not
findings about the code. They report that the analysis **could not reach a conclusion** — the
fixpoint did not converge, or the interprocedural view was incomplete.

They are deliberately emitted as `Info` and carry **no CWE**, so they neither rank among security
findings nor turn a build red, while still being visible. Reading a clean report without noticing
them would mean mistaking *nothing was proven* for *nothing is wrong*.

Related: `ResourceLifetime.IncompleteInterproc` reports a partial interprocedural view at
`Warning`, also without a CWE.

---

## Dynamic severity

Some families decide severity at emission time:

| Rule | Escalates when |
|---|---|
| `InvalidBaseReconstruction` | the out-of-bounds access is certain rather than possible |
| `AllocaUserControlled` | the allocation sits in a recursive context |
| `NullPointerDereference` | the dereference is unconditional; a conditional path stays a warning |

For CI gates, filter on severity in addition to `ruleId`.

---

## JSON and SARIF

- JSON severity is emitted as enum text: `INFO`, `WARNING`, `ERROR`.
- SARIF severity uses `note`, `warning`, `error`.
- The CWE appears as a SARIF rule tag and drives `security-severity`.
- Rules are merged into the SARIF `rules` array once per rule, not once per result.

Field layouts: [Output Formats](Output-Formats).
