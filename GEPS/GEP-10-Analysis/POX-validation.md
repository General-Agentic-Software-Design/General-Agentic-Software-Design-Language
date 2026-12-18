# POX validation findings for GEP-10

On 2026-12-16, POX 1.2.14 reported **44 `UNVERIFIABLE_OBLIGATION` errors in 27 files**. All 44 were missing Tier 2 observers. These diagnostics describe missing verification procedures. They do not establish that the underlying behaviors failed.

## Reproduction

From the repository root, use the existing combined export in `_tmp`.

```sh
cd _tmp
pox val_ast.json --pot-output val_pot.json
```

GASD Parser 2.2.19 certified 738 flows from 167 Validation files and one imported Design file. All 168 source SHA-512 hashes matched the checkout. The SHA-256 digest of the exact AST file was `6defa393e07987bc2632da2fd83a626739ed915b0987e71cd23af4213c74a44a`.

POX exited 1 with empty stdout. It wrote no `val_pot.json`. The existing Design AST, POT and Lean file retained their original checksums, and `pox --verify-pair ast.json pot.json lean_pos.lean` passed.

## Scope of the proposal

[GEP-10](../GEP-10%3A%20Structured%20Invariant%20Verification.md) concerns the **42 invariants** below. The proposed blocks can express comparisons over supplied observations. Authors still need to define the required measurements, and a verifier needs an independent source for them. For example, a flow count alone cannot establish that every required case ran.

The remaining two findings concern `@status` without an authored state and `@hash` without an authored invocation. The [annotation regression tests](../../../Impl/tests/regression/test_semantic_coverage_gaps.py#L42) exercise such failures. The [manual review fixture](../../../Validation/Negative/EPIC-003/handoff_validation.gasd#L7) also explicitly requires rejection when evidence is absent. Preserve negative controls when migrating positive scenarios.

| Suite | Local | Global | Status | Hash | Total |
|---|---:|---:|---:|---:|---:|
| Acceptance | 10 | 0 | 0 | 0 | 10 |
| Design | 11 | 0 | 0 | 0 | 11 |
| Negative | 11 | 0 | 0 | 0 | 11 |
| Regression | 9 | 1 | 1 | 1 | 12 |
| Total | 41 | 1 | 1 | 1 | 44 |

## Annotation findings

[GEP-11](../GEP-11%3A%20Standard%20Annotation%20Semantics%20for%20STATUS%20and%20HASH.md) addresses these two findings in [GASD 1.2 §14.8](../../GASD-1.2/GASD_Specification.md#148-status-and-hash-verification). The observations below record the earlier behavior of GASD Parser 2.2.19 and POX 1.2.14.

### STATUS

The [source field](https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Validation/Regression/EPIC-002/semantic_coverage_gaps.gasd#L10) supplies no argument. The AST preserves that empty argument list. [POX](https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Impl/pox/core/pot_construction/cpc_annotation_observer.go#L83) requires an authored state. In isolated examples the parser accepted bare `@status` and `@status("INVALID")`. POX rejected the former and verified a pair for the latter, so pair verification alone cannot catch an invalid lifecycle value.

- **Specification.** [§10](../../GASD-1.2/GASD_Specification.md#lifecycle--status), [§14.4](../../GASD-1.2/GASD_Specification.md#144-metadata--lifecycle) and the [metamodel](../../GASD-1.2/gasd-1.2.gasd#L254) now agree on `DRAFT`, `REVIEW_REQUIRED`, `APPROVED` and `OFFICIAL`. The original annotation table listed only `DRAFT` and `APPROVED`.
- **Parser.** Reject missing and unknown states during semantic validation at the annotation location. Retain accepted lifecycle states and their aliases.
- **POX and fixtures.** Distinguish design lifecycle metadata from application state. A field named `status` does not imply a lifecycle claim. Avoid inventing a default approval state. Test invalid legacy ASTs separately from parser rejections.

### HASH

The [source field](https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Validation/Regression/EPIC-002/semantic_coverage_gaps.gasd#L11) preserves `algo="bcrypt"` in the AST. It contains no invocation. The [POX observer](https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Impl/pox/core/pot_construction/cpc_annotation_observer.go#L110) requires a flow in which it can observe a hash operation. This is separate from the two prose invariants about SHA-256 and SHA-512.

- **Specification.** [§14.3](../../GASD-1.2/GASD_Specification.md#143-implementation-modifiers) and [§7.4](../../GASD-1.2/GASD_Specification.md#74-hash-transformations) now require a typed `TRANSFORM` with its own alias and [implementation assumption](../../GASD-1.2/GASD_Specification.md#hash-assumption-targets). A field holding an existing digest is ordinary data.
- **Parser.** A field annotation passed, while a direct `@hash` on an `ACHIEVE` step failed scope validation. In a `CREATE` initializer, `TRANSFORM(password, @hash("bcrypt") AS PWD_HASH)` parsed with a `String` input and destination but an `Any` result. Validate placement against the clarified rule and export the resolved transformation result, operand, algorithm, alias and location.
- **POX.** The unmodified export failed with `missing concrete operand type`. In an isolated diagnostic copy, changing only the result type to `String` exposed a second failure, `unsupported typed operand "Transform"`. Implement typed transformation handling and link the observed invocation to the assigned result. Keep rejection tests for missing evidence. A manually edited AST cannot establish end-to-end compatibility.

## Evidence to consider

The grouping below is an engineering assessment of the declarations. The individual findings are listed by source location in the next section.

| Category | Findings | Suggested check |
|---|---:|---|
| Repeatability | 16 | Compare specified result fields from distinct executions. Match inputs, configuration and any required baseline or initial state. |
| Expected rejection | 4 | Compare the process outcome and error code with the fixture. If the requirement concerns internal paths, collect a branch trace as well. |
| Result type | 5 | Check each flow signature and the type of every returned value against the allowed result types. |
| Coverage | 10 | Derive the expected cases from the requirements or design inventory. Match case IDs or compare independently computed counts as the declaration requires. |
| Failure behavior | 3 | Check the required exit code, publication behavior or diagnostic specificity for the applicable failure class. |
| Hash policy | 2 | Observe the algorithm, full input and digest. Claims about exclusive use also require evidence for every applicable path. |
| Manual review | 1 | Keep the deliberate missing-witness case as a negative control. A real witness claim needs independent attestation. |
| Global safety | 1 | Define safe states and the relevant transitions. Use the enforcement points and justify completeness of the evidence. |
| Annotation | 2 | Check the authored state or hash invocation separately. These annotations are outside the proposed invariant syntax. |

## Source locations

Lines are one-based and columns are zero-based. Each link opens the declaration that produced the diagnostic.

### Acceptance

| File, line and column | Category | Declaration |
|---|---|---|
| [EPIC-001/acceptance_validation.gasd:380:0](../../../Validation/Acceptance/EPIC-001/acceptance_validation.gasd#L380) | Result type | Each acceptance validation flow returns a typed AcceptanceValidationResult |
| [EPIC-001/acceptance_validation.gasd:381:0](../../../Validation/Acceptance/EPIC-001/acceptance_validation.gasd#L381) | Coverage | AT-001, AT-002, AT-003 are exhaustively decomposed into sub-scenarios |
| [EPIC-002/acceptance_validation.gasd:461:0](../../../Validation/Acceptance/EPIC-002/acceptance_validation.gasd#L461) | Result type | Each acceptance validation flow returns AcceptanceValidationResult |
| [EPIC-002/acceptance_validation.gasd:462:0](../../../Validation/Acceptance/EPIC-002/acceptance_validation.gasd#L462) | Coverage | AT-004 through AT-011 are exhaustively decomposed into sub-scenarios |
| [EPIC-003/acceptance_validation.gasd:281:0](../../../Validation/Acceptance/EPIC-003/acceptance_validation.gasd#L281) | Result type | Each acceptance validation flow returns AcceptanceValidationResult |
| [EPIC-003/acceptance_validation.gasd:282:0](../../../Validation/Acceptance/EPIC-003/acceptance_validation.gasd#L282) | Coverage | AC-012 through AC-014 are exhaustively decomposed into sub-scenarios |
| [EPIC-004/acceptance_validation.gasd:400:0](../../../Validation/Acceptance/EPIC-004/acceptance_validation.gasd#L400) | Result type | Each acceptance validation flow returns AcceptanceValidationResult |
| [EPIC-004/acceptance_validation.gasd:401:0](../../../Validation/Acceptance/EPIC-004/acceptance_validation.gasd#L401) | Coverage | AC-015 through AC-019 are exhaustively decomposed into sub-scenarios |
| [EPIC-005/acceptance_validation.gasd:216:0](../../../Validation/Acceptance/EPIC-005/acceptance_validation.gasd#L216) | Coverage | Every AC from US-020, US-021, US-022, US-023 MUST be exercised |
| [EPIC-006/acceptance_validation.gasd:183:0](../../../Validation/Acceptance/EPIC-006/acceptance_validation.gasd#L183) | Coverage | Every AC from US-023, US-024, US-025, and US-026 MUST be exercised |

### Design

| File, line and column | Category | Declaration |
|---|---|---|
| [EPIC-001/design_validation.gasd:620:0](../../../Validation/Design/EPIC-001/design_validation.gasd#L620) | Repeatability | All design validation results are deterministic for the same input |
| [EPIC-001/design_validation.gasd:621:0](../../../Validation/Design/EPIC-001/design_validation.gasd#L621) | Result type | Every validation flow produces a typed DesignValidationResult or TraceabilityAuditResult |
| [EPIC-001/design_validation.gasd:622:0](../../../Validation/Design/EPIC-001/design_validation.gasd#L622) | Coverage | DV flow count MUST equal or exceed the count of distinct design constructs |
| [EPIC-002/design_validation.gasd:701:0](../../../Validation/Design/EPIC-002/design_validation.gasd#L701) | Repeatability | All design validation results are deterministic for the same input |
| [EPIC-002/design_validation.gasd:702:0](../../../Validation/Design/EPIC-002/design_validation.gasd#L702) | Coverage | DV flow count MUST equal or exceed the count of distinct design construct categories |
| [EPIC-003/design_validation.gasd:599:0](../../../Validation/Design/EPIC-003/design_validation.gasd#L599) | Repeatability | All design validation results are deterministic for the same input |
| [EPIC-003/design_validation.gasd:600:0](../../../Validation/Design/EPIC-003/design_validation.gasd#L600) | Coverage | DV flow count MUST equal or exceed the count of distinct design construct categories |
| [EPIC-004/design_validation.gasd:662:0](../../../Validation/Design/EPIC-004/design_validation.gasd#L662) | Repeatability | All design validation results are deterministic for the same input |
| [EPIC-004/design_validation.gasd:663:0](../../../Validation/Design/EPIC-004/design_validation.gasd#L663) | Coverage | DV flow count MUST equal or exceed the count of distinct design construct categories |
| [EPIC-005/design_validation.gasd:340:0](../../../Validation/Design/EPIC-005/design_validation.gasd#L340) | Repeatability | All design validation results are deterministic |
| [EPIC-006/design_validation.gasd:244:0](../../../Validation/Design/EPIC-006/design_validation.gasd#L244) | Repeatability | All design validation results are deterministic |

### Negative

| File, line and column | Category | Declaration |
|---|---|---|
| [EPIC-001/negative_validation.gasd:266:0](../../../Validation/Negative/EPIC-001/negative_validation.gasd#L266) | Repeatability | All negative validation results are deterministic for the same input |
| [EPIC-001/negative_validation.gasd:267:0](../../../Validation/Negative/EPIC-001/negative_validation.gasd#L267) | Expected rejection | Negative tests exercise only rejection paths, never success paths |
| [EPIC-002/negative_validation.gasd:362:0](../../../Validation/Negative/EPIC-002/negative_validation.gasd#L362) | Repeatability | All negative validation results are deterministic |
| [EPIC-002/negative_validation.gasd:363:0](../../../Validation/Negative/EPIC-002/negative_validation.gasd#L363) | Expected rejection | Negative tests exercise only rejection paths |
| [EPIC-003/handoff_validation.gasd:35:0](../../../Validation/Negative/EPIC-003/handoff_validation.gasd#L35) | Manual review | The manual review has been independently witnessed |
| [EPIC-003/negative_validation.gasd:207:0](../../../Validation/Negative/EPIC-003/negative_validation.gasd#L207) | Repeatability | All negative validation results are deterministic |
| [EPIC-003/negative_validation.gasd:208:0](../../../Validation/Negative/EPIC-003/negative_validation.gasd#L208) | Expected rejection | Negative tests exercise only rejection paths |
| [EPIC-004/negative_validation.gasd:249:0](../../../Validation/Negative/EPIC-004/negative_validation.gasd#L249) | Repeatability | All negative validation results are deterministic |
| [EPIC-004/negative_validation.gasd:250:0](../../../Validation/Negative/EPIC-004/negative_validation.gasd#L250) | Expected rejection | Negative tests exercise only rejection paths |
| [EPIC-005/negative_validation.gasd:106:0](../../../Validation/Negative/EPIC-005/negative_validation.gasd#L106) | Failure behavior | Every expected error condition MUST lead precisely to exit code 2 per specification |
| [EPIC-006/negative_validation.gasd:159:0](../../../Validation/Negative/EPIC-006/negative_validation.gasd#L159) | Failure behavior | Every expected error condition MUST route completely blocking PO extraction |

### Regression

| File, line and column | Category | Declaration |
|---|---|---|
| [EPIC-001/regression_validation.gasd:240:0](../../../Validation/Regression/EPIC-001/regression_validation.gasd#L240) | Repeatability | All regression results are deterministic for the same input and baseline |
| [EPIC-001/regression_validation.gasd:241:0](../../../Validation/Regression/EPIC-001/regression_validation.gasd#L241) | Hash policy | SHA-256 hashing is the sole mechanism for drift detection |
| [EPIC-001/regression_validation.gasd:242:0](../../../Validation/Regression/EPIC-001/regression_validation.gasd#L242) | Hash policy | PO ID generation uses full SHA-512 semantic identity hashing, not truncated source-coordinate hashing |
| [EPIC-002/regression_validation.gasd:200:0](../../../Validation/Regression/EPIC-002/regression_validation.gasd#L200) | Repeatability | All regression results are deterministic for the same input |
| [EPIC-002/semantic_coverage_gaps.gasd:10:20](../../../Validation/Regression/EPIC-002/semantic_coverage_gaps.gasd#L10) | Annotation | `status: Integer @status AS USER_STATUS` |
| [EPIC-002/semantic_coverage_gaps.gasd:11:21](../../../Validation/Regression/EPIC-002/semantic_coverage_gaps.gasd#L11) | Annotation | `pwd_hash: String @hash(algo="bcrypt") AS PWD_HASH` |
| [EPIC-003/regression_validation.gasd:166:0](../../../Validation/Regression/EPIC-003/regression_validation.gasd#L166) | Repeatability | All regression results are deterministic for the same input |
| [EPIC-004/regression_validation.gasd:161:0](../../../Validation/Regression/EPIC-004/regression_validation.gasd#L161) | Repeatability | All regression results are deterministic for the same input |
| [EPIC-005/regression_validation.gasd:122:0](../../../Validation/Regression/EPIC-005/regression_validation.gasd#L122) | Repeatability | All regression results are deterministic for the same input and state |
| [EPIC-006/exhaustive_audit.gasd:51:0](../../../Validation/Regression/EPIC-006/exhaustive_audit.gasd#L51) | Global safety | System remains in safe state |
| [EPIC-006/regression_validation.gasd:255:0](../../../Validation/Regression/EPIC-006/regression_validation.gasd#L255) | Repeatability | All regression results are deterministic for the same input and state |
| [EPIC-006/regression_validation.gasd:256:0](../../../Validation/Regression/EPIC-006/regression_validation.gasd#L256) | Failure behavior | All structural validation errors MUST propagate specific error codes, not generic ones |
