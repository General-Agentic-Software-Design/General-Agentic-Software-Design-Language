# GASD Enhancement Proposal (GEP)

```text
GEP: 10
Title: Structured Invariant Verification
Author: Agentic Software Design (https://github.com/agentic-software-design)
Status: Accepted
Type: Standards Track
Created: 2026-12-16
Requires: GEP 6 (GASD 1.2)
```

---

# Abstract

A scoped `INVARIANT` may optionally declare typed inputs in `OBSERVE` and the comparisons they must satisfy in `VERIFY`. The validator checks the declaration, the extractor preserves the comparisons, and the runtime verifier distinguishes a counterexample from a gap in the evidence. A passing result covers only the declared cases in that run. Existing prose invariants remain valid.

---

# Motivation

Consider two declarations from the POX negative validation suites.

```gasd
INVARIANT LOCAL: "Negative tests exercise only rejection paths, never success paths"
INVARIANT LOCAL: "All negative validation results are deterministic"
```

The first leaves open how to distinguish the expected rejection from a crash. The second leaves open which executions to compare and which parts of their results must match. A comparison of exit codes alone would miss a change in the reported error.

[GASD 1.2 §9.1](../GASD-1.2/GASD_Specification.md#9-constraints--invariants) defines the scope of an invariant. The original grammar stored the description as a string. POX 1.2.14 looks up an observer by declaring owner, scope and exact wording. Without a matching rule it reports `UNVERIFIABLE_OBLIGATION`, even when GASD validation succeeds. Editing the wording can also break that lookup.

Authors need a way to specify the check next to the requirement. Reviewers should be able to see which evidence supports it. Tool authors should be able to implement the same check without interpreting prose or maintaining a separate rule for every sentence.

## Scope of the 44 POX findings

The [POX 1.2.14 replay](GEP-10-Analysis/POX-validation.md#reproduction) reported 44 `UNVERIFIABLE_OBLIGATION` errors in 27 files. Each diagnostic identifies a missing verification procedure. The replay supplies no verdict on the behavior of the programs.

| POX contract type | Count | What GEP-10 covers |
|---|---:|---|
| `INVARIANT_LOCAL` | 41 | The blocks apply to local invariants. The example covers rejection and repeatability. Authors must define each check and identify its evidence. Some claims require additional analysis, such as measuring branch coverage. |
| `INVARIANT_GLOBAL` | 1 | The [safe-state declaration](https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Validation/Regression/EPIC-006/exhaustive_audit.gasd#L51) still needs a definition of safety and evidence for the relevant transitions. |
| `STATUS` | 1 | [GEP-11 lifecycle metadata](GEP-11%3A%20Standard%20Annotation%20Semantics%20for%20STATUS%20and%20HASH.md#status-lifecycle-metadata) addresses the missing state. |
| `HASH` | 1 | [GEP-11 hash transformation](GEP-11%3A%20Standard%20Annotation%20Semantics%20for%20STATUS%20and%20HASH.md#hash-transformation) addresses the missing operation. |

The [analysis](GEP-10-Analysis/POX-validation.md#evidence-to-consider) groups the 42 invariant occurrences by the evidence each needs. These groups guide migration. They are independent of the [two annotation findings](GEP-10-Analysis/POX-validation.md#annotation-findings).

| Findings | What an author must supply |
|---|---|
| 16 repeatability, 4 expected rejection, 3 failure behavior | Identify the result fields, independent executions and expected outcomes. Observe branch traces or publication attempts when the claim covers them. |
| 10 coverage, 5 result type | Enumerate the required cases or return sites independently of the observed set. Equal counts can hide a duplicate and an omission. |
| 2 hash policy, 1 manual review, 1 global safety | Establish the observed operation and input, obtain an independent witness, or define the safe transitions and their enforcement points. Keep the deliberate missing-witness case as a negative control. |

---

# Specification

## Structured syntax

The language rules are in [GASD 1.2 §9.3](../GASD-1.2/GASD_Specification.md#93-structured-invariant-verification). The example checks two properties independently. Each case expects a [POX semantic rejection](https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/README.md#exit-codes) with exit code `1` and exactly one error. Repeating the case should preserve the observed result fields.

```gasd
VERSION 1.2
CONTEXT: "Check rejection and repeatability of negative validation cases"
TARGET: "Validation Engine"
NAMESPACE: "pox.validation.negative.example"

TYPE NegativeRun:
    exit_code: Integer
    error_count: Integer
    first_error_code: String

INVARIANT LOCAL: "Each negative case produces its expected semantic rejection"
    OBSERVE:
        expected_error: String
        actual: NegativeRun
    VERIFY:
        actual.exit_code == 1
        actual.error_count == 1
        actual.first_error_code == expected_error

INVARIANT LOCAL: "Repeating a case preserves its exit code, error count and first error code"
    OBSERVE:
        first: NegativeRun
        second: NegativeRun
    VERIFY:
        first.exit_code == second.exit_code
        first.error_count == second.error_count
        first.first_error_code == second.first_error_code
```

The fixture supplies a nonempty `expected_error` before execution. An absent or empty expectation leaves the rejection check unverified. The harness records the exit code, counts all error diagnostics and reads the first error code in emission order. **Only a complete capture with zero errors** yields `error_count = 0` and `first_error_code = ""`. A missing stream, a truncated capture or an error without a readable code leaves the record incomplete.

The harness may use the same execution for `actual` and `first`. It must establish independently that `second` is a distinct execution with identical input, configuration and required initial state. These are conditions for a valid comparison. Replaying the first capture or changing the input leaves repeatability **unverified**. Two comparable runs with different exit codes **violate** it. The checks say nothing about later error codes or internal branch coverage.

## Grammar

The following productions are part of [Appendix A](../GASD-1.2/GASD_Specification.md#appendix-a-formal-ebnf-grammar). Only a top-level `constraint` can introduce a structured declaration. A `MODEL.VERIFIES` entry ends at the header and creates no additional obligation for the invariant.

```ebnf
invariant_header ::= "INVARIANT" [ scope_qualifier ] ":" string_literal
invariant_def    ::= invariant_header [ invariant_checks ]
invariant_ref    ::= invariant_header
invariant_checks ::= indent
                     "OBSERVE" ":" indent observation { observation } dedent
                     "VERIFY" ":" indent predicate { predicate } dedent
                     dedent
observation      ::= name_segment ":" qualified_name
predicate        ::= operand comparison_op operand
operand          ::= boolean_literal | string_literal | integer_literal | qualified_name
integer_literal  ::= [ "-" ] unsigned_integer
```

Use Appendix A for the remaining productions. Each header, block label, binding and comparison occupies its own logical line. Blank lines and comments contribute no entries. `OBSERVE` and `VERIFY` act as keywords only at block-label positions. The `qualified_name` after a binding's colon names a type. In a comparison it denotes a path, with every dot separating two `name_segment` tokens. A bare `true` or `false` is always a Boolean literal.

## Static validation

1. **Version and placement.** Require GASD 1.2 and explicit `LOCAL` or `GLOBAL` scope for structured declarations. Apply `LINT-003` to missing scope in 1.2. Preserve the 1.1 default of `LOCAL` for prose. Once the body starts, require exactly one nonempty `OBSERVE` followed by exactly one nonempty `VERIFY`. Reject partial, reversed, repeated or misplaced blocks, including bodies on model references.
2. **Names.** Binding names are case-sensitive and unique within the declaration. Reject `true`, `false`, `null` and `void` as binding names. Resolve each type to exactly one built-in scalar or one record definition visible through the declaring document's namespace and imports. Import order **MUST NOT** break a tie.
3. **Records.** Permit the three scalar types below and finite `TYPE` records whose required fields recursively satisfy the same rules. Each field name must be a unique single `name_segment`. Reject cycles, ambiguous fields, optional or nullable values, collections, literal types, enums, `Any` and other unsupported types, including in unreferenced fields.
4. **Paths.** Start at a binding in this declaration. Resolve each subsequent segment against the preceding record. Reject missing fields, traversal through a scalar and paths ending at a record. A bare scalar binding is a complete path. There are no implicit bindings from a flow, an import or another invariant. Every binding **MUST** be used.
5. **Comparisons.** Require exactly one operator and two operands of the same scalar type. At least one operand must be a path. Reject a comparison of a path with itself, such as `actual.exit_code == actual.exit_code`. Different bindings may hold equal values. Calls, arithmetic, assignments, chained comparisons, quoted predicates and coercions are invalid.
6. **Scope and models.** Retain the [§9.1 enforcement-point comment](../GASD-1.2/GASD_Specification.md#91-invariant-scoping-gasd-12-addition), [`LINT-006`](../GASD-1.2/GASD_Specification.md#15-linting-engine-gasd-12-addition) and [§12.1 model and file checks](../GASD-1.2/GASD_Specification.md#121-external-model-integration--model-gasd-12-addition). A model reference can establish a link to a structured declaration only by matching its scope and decoded description uniquely in the declaring document. Reject an ambiguous match involving a structured declaration. Model consistency remains a separate obligation.

The following subset of [§5.1](../GASD-1.2/GASD_Specification.md#51-strict-type-semantics) applies to literals, observations, exported values and generated checks. The integer limit applies only to structured invariants.

| Type | Operators | Value and comparison |
|---|---|---|
| `Boolean` | `==`, `!=` | Only `true` and `false`. Integers and strings cannot stand in for Booleans. |
| `Integer` | `==`, `!=`, `<`, `<=`, `>`, `>=` | This version supports −2⁶³ through 2⁶³−1 inclusive. Compare signed values exactly, including values beyond floating-point precision. Reject wider ranges and out-of-range literals. Never round, wrap or clamp. |
| `String` | `==`, `!=` | Compare decoded Unicode scalar sequences exactly. Require valid UTF-8 at text boundaries. Preserve case, whitespace and normalization form. |

Every predicate contributes to one conjunction in source order. On a syntax or static error, report the offending token or missing construct's position, identify the declaration and **withhold certified export**. A malformed body **MUST NOT** be reinterpreted as prose.

## Semantic AST and extraction

The [metamodel's `InvariantDefinition`](../GASD-1.2/gasd-1.2.gasd#L528) includes an optional `verification` object. A prose declaration omits it. For a structured declaration the semantic AST **MUST** preserve the owner, scope, description and source span. Its `verification` object contains two nonempty arrays in source order.

| Member | Required content |
|---|---|
| `observations` | Unique local binding ID, name, resolved type reference and source span. A record reference identifies its declaring document and type definition. |
| `predicates` | Operator and its span, ordered left and right operands, Boolean result type and comparison span. |

An operand has exactly one form. A **reference** carries a local binding ID and an ordered list of resolved fields with their source spans. The list is empty for a scalar binding. A **literal** carries its scalar kind and exact value. Both carry their resolved scalar type and source span. For example, `actual.exit_code == 1` compares the `exit_code` field of the second binding of the first invariant with an `Integer` literal. The extractor must be able to recover that comparison without parsing display text.

### Occurrence and extraction rules

1. Within a design revision, identify a declaration by its resolved source document, header position and declaring owner. Preserve that identity across imports and combined exports. Multiple import paths to one declaration yield one obligation. Two declarations with the same wording, even within one owner, remain distinct. Never substitute the importing namespace for the owner.
2. Determine which declarations have bodies from the original source or a trusted source inventory tied to that revision. A consumer **MUST** compare this information with the AST before choosing an observer. Absence of `verification` alone cannot establish that a declaration was prose. If the form cannot be established, or a body is missing, extra, null, empty or unsupported, block extraction. Reject conflicting copies of one occurrence. Historical prose exports retain their existing format.
3. Resolve every reference again against its own binding table and record definitions. Check the operator, both types, exact literal values and source correspondence. Derive one runtime obligation per structured occurrence containing **all** comparisons. The description remains explanatory. A matching legacy observer cannot replace or supplement the checks.
4. A consumer that cannot reconstruct a structured obligation **MUST** report the occurrence and the cause, withhold the new artifacts and preserve any last verified pair. A verifier checking a proof obligation tree (POT) and Lean pair **MUST** reconstruct the expected obligations from the original certified AST and compare both artifacts with them. Check coverage, scope, owner, bindings, operand order, field paths, types, values, operators and conjunction. Matching the two artifacts to each other alone cannot detect a predicate removed from both.

The generated claim must require a valid, nonempty case inventory, complete evidence and every comparison for every required case. The evidence remains an input to the claim. A Boolean expression for satisfaction alone cannot distinguish a counterexample from missing evidence. A verifier reporting outcomes must retain that distinction.

## Runtime evidence and outcomes

### Establish the cases before collection

For each occurrence, the harness **MUST** fix an inspectable plan before observing results. The plan is external to GASD. It identifies the design revision, occurrence, scope, owner, verification run, expected case IDs and the source of each binding for each case. Case IDs must be unique within the plan. Specify which captures share an execution, which require distinct executions, and which inputs, configurations or initial states must match.

Derive the case inventory and expected values independently of the program under test. An independent observer must associate measurements with their actual source and execution. A candidate-supplied verdict, two different labels on one execution or a list containing only successful captures cannot establish these facts.

- **`LOCAL`** covers the declaring owner's component boundary. An imported invariant keeps that boundary.
- **`GLOBAL`** covers the system boundary of the declaring owner. Map the enforcement points identified by the §9.1 comment to required captures. Every point must be covered. When a comparison spans points, correlate the measurements within the same case. For example, to compare a submitted amount with a stored amount, identify the same request at the service and database. A write from a different request cannot complete the case.

### Validate evidence before comparison

1. Establish the plan independently of the captures. An absent, untrusted, empty or ambiguous plan leaves the occurrence **unverified**. No case can be attributed reliably to that plan. An otherwise valid plan that omits a required global point has a coverage gap. Its independently valid cases can still expose a violation.
2. Group captures by expected case ID before evaluating any predicates. Require exactly one complete set of bindings per case. A missing case, duplicate submission or unexpected case is a gap. Exclude every copy of a duplicated case and never evaluate an unexpected case. An unexpected case cannot satisfy or violate the obligation.
3. Check every required capture against the plan, including revision, occurrence, boundary, run, case, source and execution relationships. Reject replayed evidence from another run. If an observed field represents a provenance fact, it must agree with the independent record. A missing or conflicting fact invalidates that case.
4. Require each declared binding and every declared record field exactly once, recursively. Reject unknown, duplicate, null, ill-typed or out-of-range values before any conversion can discard duplicates or lose precision. A malformed case contributes a gap and **no comparison results**, even if a readable field appears to refute a predicate. Never supply a default value.
5. Evaluate every predicate for every remaining case. Attribute failures to the occurrence, case ID and comparison span. Identify the missing or invalid evidence for each gap. Report both kinds of finding even if the outcome is already determined.

### Decide the outcome

Apply the first matching row **per invariant occurrence and verification run**.

| Outcome | Rule |
|---|---|
| **Violated** | At least one predicate is false in a complete, valid expected case, even if another case has a gap. |
| **Unverified** | No valid counterexample was observed. The plan is invalid or at least one evidence or coverage gap remains. |
| **Satisfied for this run** | The plan is valid and nonempty, coverage is exact, and all predicates hold in every expected case. |

Parsing, extraction and artifact verification establish no runtime outcome. A rejected declaration or artifact stops at that stage. A successful run establishes only the stated comparisons for the cases observed.

For the [example](#structured-syntax), the fixture expects `CYCLIC_DEPENDENCY` (abbreviated `C`). Each tuple gives the exit code, error count and first error code. Unless indicated, captures are complete and executions comparable. Each row is a separate one-case run.

| First execution | Second execution | Rejection check on first | Repeatability check |
|---|---|---|---|
| `1, 1, C` | `1, 1, C` | Satisfied | Satisfied |
| `1, 1, WRONG_ERROR` | `1, 1, WRONG_ERROR` | Violated | Satisfied |
| `1, 1, C` | `1, 1, WRONG_ERROR` | Satisfied | Violated |
| `1, 2, C` | `1, 2, C` | Violated | Satisfied |
| `0, 0, ""` | `2, 0, ""` | Violated | Violated |
| `1, 1, C` | Missing or reused first execution | Satisfied | Unverified |
| Exit `0`, diagnostic capture lost | `1, 1, C` | Unverified | Unverified |

---

# Rationale

Keeping the description gives reviewers the intended property. Explicit evidence and predicates disclose how much of that intent the check actually covers. The example shows why rejection and repeatability deserve independent checks. A consistently wrong result is repeatable.

An `ENSURE` inside a `FLOW` works well for a guard during one invocation. A suite-wide check or comparison across executions also needs a defined population and independent observations. An external observer registry can supply these for existing prose, but ties the definition to wording outside the design. Restricting the initial predicate language to typed comparisons makes it practical for independent runtimes and proof generators to agree. Aggregation, quantifiers and arbitrary user code are outside this proposal.

---

# Backwards Compatibility

Existing GASD 1.1 and 1.2 prose declarations, `MODEL` references and their AST shapes retain their current behavior. An unsupported prose invariant may still fail extraction under the consumer's existing policy. This proposal does not require an observer entry for every possible sentence.

Older tools may reject the new blocks. Upgrade the parser, AST consumers and verifier before migrating a declaration. Retain the original source and AST for historical pair checks. A tool that cannot represent structured checks **MUST** report that limitation and preserve the source. It must never discard the blocks during conversion or present a newer export as a legacy one.

Migrate one occurrence at a time. Document the expected cases, capture sources and limits of the comparison. For example, a count comparison cannot replace a check on the membership of a set. Retain the existing observer when the structured language cannot express the full claim. Where both checks exist, compare their results on passing, failing and incomplete captures before retiring the older rule. Update any model reference when the description changes.

---

# Reference Implementation (Optional)

The [specification](../GASD-1.2/GASD_Specification.md#93-structured-invariant-verification), [metamodel](../GASD-1.2/gasd-1.2.gasd#L528) and [tutorial](../GASD-1.2/GASD_Tutorial.md#1221-checking-observed-balances) incorporate GEP-10. GASD Parser 2.2.19 validates the metamodel but rejects the structured syntax. The following parser and POX 1.2.14 integration work remains.

1. Extend the parser's [`invariant_stmt`](https://github.com/General-Agentic-Software-Design/GASD-Parser-Validator/blob/25fa3649b63251cd69c25f00f554876ae40b7d1a/Impl/grammar/GASDParser.g4#L333). Keep [`invariant_ref`](https://github.com/General-Agentic-Software-Design/GASD-Parser-Validator/blob/25fa3649b63251cd69c25f00f554876ae40b7d1a/Impl/grammar/GASDParser.g4#L408) header-only. Export the typed body with its inventory entry.
2. In POX, select the structured path in [invariant binding](https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Impl/pox/core/pot_construction/cpc_invariant.go) before consulting the [prose registry](https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Impl/pox/core/pot_construction/invariant_observers.tsv). Preserve Tier 2 classification, dependencies and the existing boundary convention of `owner` for local checks and `system/<owner>` for global checks.
3. Extend the [sample contract](https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Design/EPIC-002/invariant_observation_design.gasd) and [Lean predicate](https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Impl/pox/core/pot_construction/cpc_invariant_lean.go) for records, Booleans, signed integers, case identity and provenance. Use a signed representation for `Integer`. The current `Nat` count cannot encode negative values. Distinguish an invalid sample from a false comparison before reporting a verdict.

---

# Test Plan

| ID | Test and expected result |
|---|---|
| AT-GEP10-001 | Export the example as two occurrences, each with two bindings and three predicates. Verify operand kinds, exact values, paths, order and spans. |
| AT-GEP10-002 | Reproduce both outcomes in every [example row](#decide-the-outcome). A fully captured fatal exit of `2` as the first execution also violates the rejection check. |
| AT-GEP10-003 | Resolve an imported record. Import one declaration through two paths and preserve it once. Retain separate occurrences for equal descriptions at different positions and in different owners. |
| AT-GEP10-004 | Compare submitted and stored amounts for one request. Matching amounts satisfy the check. A different amount for the same request violates it. An absent point or another request's write leaves it unverified. |
| AT-GEP10-005 | Generate and verify a POT and Lean pair for a nested field, a negative integer and a Boolean. Pair verification alone produces no runtime verdict. |
| AT-GEP10-006 | Exercise all six integer operators at both signed limits. With `n` bound to 9007199254740993, `n > 9007199254740992` holds. The strings U+00E9 and U+0065 U+0301 compare unequal. |
| RT-GEP10-001 | Replay existing prose declarations, legacy observer lookups, `MODEL.VERIFIES` references and the GASD 1.1 scope default. Preserve existing results and export shapes. |
| RT-GEP10-002 | Change only a structured description and regenerate the pair. The checks remain equivalent even if provenance changes. Keep `OBSERVE` and `VERIFY` legal as ordinary field names. |
| RT-GEP10-003 | Replay the [unchanged AST with POX 1.2.14](GEP-10-Analysis/POX-validation.md#reproduction). Expect exit `1`, 41 local, 1 global and 2 annotation findings, and no new pair. Track migrated cases separately. |
| NT-GEP10-001 | Reject 1.1 bodies, missing 1.2 scope, partial, empty, reversed or repeated blocks and bodies on model references. Require a source diagnostic and no certified export. |
| NT-GEP10-002 | Reject duplicate, reserved or unused bindings, ambiguous imports, cyclic or optional fields, unknown segments, scalar traversal, record operands and cross-invariant references. |
| NT-GEP10-003 | Try a missing repeat, wrong owner, stale revision, forged execution ID, changed input and reused capture. Each leaves the affected comparison unverified. |
| NT-GEP10-004 | Swap same-typed fields, reverse an ordered comparison, alter a literal or remove a predicate. Mutate one artifact and then both together, updating digests. Pair verification must reject each mutation. |
| NT-GEP10-005 | Reject literal-only and self-comparisons, mixed types, string ordering, calls, chained operators and integers outside the signed range. Locate each error. |
| NT-GEP10-006 | Remove the body alone or along with its inventory entry, add a body to prose, duplicate a binding ID or change a resolved type. Check against the original sources. With a matching prose rule present, extraction still fails and preserves the last verified pair. |
| NT-GEP10-007 | Omit a required global enforcement comment or model file, use only application enforcement, or reference two matching declarations from one model. Each blocks validation. |
| NT-GEP10-008 | Supply an extra binding, duplicate nested field, missing field, null, integer as Boolean or out-of-range integer. Even with a visibly false predicate elsewhere in the same case, the case remains unverified. |
| NT-GEP10-009 | An empty plan, duplicate expected ID, duplicate submission or unexpected case prevents success. A false predicate in an unexpected or duplicated submission cannot establish a violation. With a valid plan and a separate complete failing case, report the violation and all gaps regardless of arrival order. |

---

# Traceability

| Requirement | Specification or implementation artifact | Tests |
|---|---|---|
| REQ-GEP10-001 · Optional structured syntax | [§9.1 and scope rules](../GASD-1.2/GASD_Specification.md#9-constraints--invariants), [Appendix A](../GASD-1.2/GASD_Specification.md#appendix-a-formal-ebnf-grammar), `invariant_def`, `invariant_ref` | AT-GEP10-001, RT-GEP10-001, NT-GEP10-001 |
| REQ-GEP10-002 · Typed bindings and comparisons | [Static validation](#static-validation), [semantic AST](#semantic-ast-and-extraction) | AT-GEP10-001, AT-GEP10-003, AT-GEP10-006, RT-GEP10-002, NT-GEP10-002, NT-GEP10-005 |
| REQ-GEP10-003 · Scope and runtime evidence | [Negative suites](GEP-10-Analysis/POX-validation.md#negative), [case plan](#establish-the-cases-before-collection), [runtime outcomes](#decide-the-outcome) | AT-GEP10-002, AT-GEP10-004, NT-GEP10-003, NT-GEP10-007, NT-GEP10-008, NT-GEP10-009 |
| REQ-GEP10-004 · Faithful extraction and verification | [Extraction rules](#occurrence-and-extraction-rules), [pair verification](https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Impl/pox/core/pot_construction/cpc_pair.go) | AT-GEP10-003, AT-GEP10-005, RT-GEP10-002, NT-GEP10-004, NT-GEP10-006 |
| REQ-GEP10-005 · Prose compatibility and migration | [Migration guidance](#backwards-compatibility), [44 original findings](GEP-10-Analysis/POX-validation.md#source-locations) | RT-GEP10-001, RT-GEP10-002, RT-GEP10-003, NT-GEP10-006 |

---

# Change History

```text
2026-12-16 — Initial draft for structured invariant verification.
2026-12-17 — Clarified typing, extraction, evidence provenance, outcome precedence and migration tests.
2026-12-17 — Accepted and incorporated into GASD 1.2 §9.3, Appendix A and the metamodel.
```
