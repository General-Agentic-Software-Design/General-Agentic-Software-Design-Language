# GASD Enhancement Proposal (GEP)

```text
GEP: 11
Title: Standard Annotation Semantics for STATUS and HASH
Author: Agentic Software Design (https://github.com/agentic-software-design)
Status: Draft
Type: Standards Track
Created: 2026-12-16
Requires: GEP 3 (TRANSFORM), GEP 6 (GASD 1.2)
```

---

# Abstract

GASD 1.2 would treat `@status` as review metadata checked at design time and `@hash` as a typed operation inside `TRANSFORM`. The validator checks each occurrence before certifying the semantic AST. For a hash, the AST links the source operand, algorithm, implementation assumption and consumer so a verifier can check which value the program actually used.

---

# Motivation

The [POX validation replay](GEP-10-Analysis/POX-validation.md#annotation-findings) reported 44 `UNVERIFIABLE_OBLIGATION` errors in 27 files. Two came from [consecutive fields in one regression fixture][fixture]. These diagnostics identify missing verification procedures. They establish no runtime failure.

| POX contract | Declaration in the regression suite | Gap |
|---|---|---|
| `STATUS` | `status: Integer @status AS USER_STATUS` | The annotation supplies no review state. An integer field named `status` cannot supply one. |
| `HASH` | `pwd_hash: String @hash(algo="bcrypt") AS PWD_HASH` | The annotation names an algorithm but identifies neither the input nor an operation that produces the field value. |

GASD 1.2 gives three different lists of lifecycle states. [§14.4][metadata] lists two, [§10][lifecycle] adds `REVIEW_REQUIRED`, and the [metamodel](../GASD-1.2/gasd-1.2.gasd#L254-L257) also uses `OFFICIAL`. For hashing, [§14.3][modifiers] lists an implementation modifier and [§7][flows] places it inside `TRANSFORM`. The example omits the alias required by [§14.6][aliases].

[GEP-10](GEP-10%3A%20Structured%20Invariant%20Verification.md#scope-of-the-44-pox-findings) addresses the other 42 findings independently. In particular, verifying one hash invocation cannot establish the [two system-wide hashing policies](GEP-10-Analysis/POX-validation.md#regression) expressed as prose invariants.

---

# Specification

## Placement and arguments

After adoption, apply these rules per declaring document. [§3](../GASD-1.2/GASD_Specification.md#3-context--directives) selects GASD 1.2 for `VERSION 1.2` and `VERSION 1.2.0`. Importing a 1.1 or unversioned document preserves its 1.1 rules.

Specialize [Appendix A][grammar] as follows. Use `status_annotation` at an eligible `annotation` site and `hash_transform` for a `term` whose modifier list contains `@hash`. The named forms add `=` syntax for these two names only. The generic `value_list` production does not express named arguments.

```ebnf
status_annotation ::= "@" "status" "(" [ "s" "=" ] string_literal ")" "AS" identifier
hash_selector     ::= "@" "hash" "(" [ "algo" "=" ] string_literal ")"
hash_annotation   ::= hash_selector "AS" identifier
hash_transform    ::= "TRANSFORM" "(" value "," hash_annotation ")"
```

The only independent use of `hash_selector` is an [`AFFECTS` reference](#implementation-assumptions). It creates no annotation or invocation. Parsers may validate after parsing generic syntax, but **MUST NOT** accept a malformed occurrence through a generic annotation, call or modifier rule.

1. **Arguments.** Match annotation and parameter names case-sensitively. Require exactly one nonempty string literal in parentheses. Check the authored sequence before converting it to a map. Reject missing, extra, mixed, duplicate and unknown arguments, including `value=`, `state=` and `algorithm=`. Reject identifiers, computed values and implicit conversions. Decode the literal once. Never trim whitespace or apply Unicode normalization.
2. **Aliases.** Each occurrence **MUST** have its own unquoted `AS` identifier matching the entire pattern `[A-Z][A-Z0-9_]*`. Check uniqueness against **all** annotation aliases in the declaring file, including nested expressions and other annotation kinds. An alias on the enclosing step cannot supply the inner alias. Apply [§15][lint] `LINT-010` to collisions and `LINT-011` to missing aliases.
3. **Diagnostics.** Report independent errors with the declaring file and offending span. Point to the name for a missing argument or alias, to the second occurrence for a duplicate with a reference to the first, and to the failing argument, operand, consumer or target for other errors. A syntax, semantic or required lint error **MUST** block certification. Never discard an invalid annotation to obtain a passing export.

## STATUS lifecycle metadata

```gasd
VERSION 1.2
CONTEXT: "Record the review state of a declaration"
TARGET: "Go"
NAMESPACE: "example.review"

TYPE User @status("REVIEW_REQUIRED") AS USER_REVIEW:
    status: Integer
```

Here `USER_REVIEW` identifies the review of `User`. The field `User.status` remains an integer. The named form `@status(s="REVIEW_REQUIRED") AS USER_REVIEW` has the same meaning.

Use this closed set of decoded, case-sensitive values in §10, §14.4, the metamodel and the validator.

| State | Meaning |
|---|---|
| `DRAFT` | Work in progress |
| `REVIEW_REQUIRED` | Awaiting review |
| `APPROVED` | Marked approved for generation |
| `OFFICIAL` | Marked as a published reference definition, as used by the GASD metamodel |

- Allow at most one `@status` per declaration, field, resource item or flow step at a site that admits annotations. Bind it to the directly annotated element. A step annotation inside an [`ACHIEVE` body][manual] before its `POSTCONDITION` belongs to that same step. Check multiplicity across all sites for that owner, even with different aliases. Reject unattached metadata and any use as an expression or transformation modifier.
- Absence leaves the state unspecified. A bare `@status` is invalid. A state never propagates to a child, caller or importing document. An explicit child state is independent of the parent's.
- Preserve the state and alias for review. Neither `APPROVED` nor `OFFICIAL` by itself authorizes generation, identifies a reviewer or overrides an [`APPROVE` decision](../GASD-1.2/GASD_Specification.md#questions--approvals). The separate `APPROVE.STATUS` vocabulary remains `APPROVED` and `REJECTED`. `REJECTED` is invalid in `@status`.
- Check this metadata structurally. It creates no [§5.3 validation guard](../GASD-1.2/GASD_Specification.md#53-annotation-enforcement-via-validate-binding), test or missing-`VALIDATE` warning. Other field constraints still apply. A verifier **MUST NOT** infer an application transition, process exit status, review witness or runtime `reported_status` claim.


## HASH transformation

```gasd
VERSION 1.2
CONTEXT: "Bind a transformation to a record field"
TARGET: "Go"
NAMESPACE: "example.credentials"

TYPE Credential:
    pwd_hash: String

FLOW build_credential(password: String) -> Credential:
    1. CREATE Credential:
        pwd_hash = TRANSFORM(password, @hash("bcrypt") AS PWD_HASH)
    2. RETURN result_of(step 1)

ASSUMPTION "The runtime provides the configured bcrypt implementation":
    AFFECTS: [PWD_HASH]
    CONSEQUENCE: "The flow cannot construct a credential"
```

The `@hash` occurrence belongs to the `TRANSFORM` expression. The assignment to `Credential.pwd_hash` consumes its result. Reading the field later, including through `result_of(step 1)`, causes no further invocation.

### Resolution and execution

1. **Placement.** Require exactly one source operand and `@hash` as the sole modifier. The expression must be evaluated by an executable `FLOW` action or control expression, including a `CREATE` initializer, `UPDATE` value, call argument or `RETURN` operand. Reject direct attachment to a declaration, field, step or assignment, and use inside annotations, contracts, postconditions or invariants. Check nested expressions separately.
2. **Algorithm.** Map only ASCII `A`–`Z` to `a`–`z` in the decoded name. Require an exact match to `bcrypt`, `sha256`, `sha512`, `argon2`, `scrypt` or `pbkdf2`. Thus `@hash(algo="BCRYPT") AS PWD_HASH` selects the same algorithm as the example. Reject `"sha-256"`, `" bcrypt"` and all other spellings outside this rule. Recognition carries no recommendation for a use case.
3. **Type.** Each algorithm has signature `String -> String`. Resolve and type the operand in the enclosing flow before considering the destination. Require a non-optional [§5.1 `String`](../GASD-1.2/GASD_Specification.md#51-strict-type-semantics). Reject unresolved values, `Any`, `null`, optional values, `Bytes` and implicit conversions. For a step result preserve [§7.3 resolution and path availability](../GASD-1.2/GASD_Specification.md#73-step-result-expressions--result_ofstep-n). Assign the transform type `String` and then check the enclosing expression and consumer under ordinary type rules.
4. **Evaluation.** On each active evaluation, evaluate the operand once. If it succeeds, invoke the selected operation once on that value. Supply that invocation's result to the immediate consumer. Distinct evaluations remain distinct even for equal operands. An untaken branch executes neither the operand nor the operation. Reusing a stored result does not re-evaluate the expression.
5. **Failure.** An operand error prevents invocation. An operation error produces no result. In either case propagate the error through the enclosing flow's error handling and skip the dependent write, call or return. Never substitute the original input, a placeholder, a prior result or another algorithm.

### Implementation assumptions

Each hash occurrence **MUST** have at least one [§9.2 `ASSUMPTION`][assumptions] with an explicit `AFFECTS` target and a nonempty `CONSEQUENCE`. Resolve targets after collecting the file's occurrences, irrespective of declaration order.

- Prefer the exact file-local alias, as in `AFFECTS: [PWD_HASH]`. A qualified reference must resolve uniquely through the declared namespace or import. Import order cannot resolve a tie. A wildcard, enclosing flow, destination field or mention in prose cannot discharge this requirement.
- The [GEP-6 selector](GEP-6%3A%20GASD%201.2%20%E2%80%94%20Formal%20Semantics%2C%20Contract%20Modeling%2C%20and%20Verification%20Support.md#81-explicit-assumption-blocks) `AFFECTS: [@hash("bcrypt")]` matches by normalized algorithm **in the declaring file only**. Require exactly one match. For two such transforms, list their distinct aliases to cover both. A selector never needs `AS`.
- Reject unknown or ambiguous targets at the reference. Report [`LINT-012`][lint] at each hash lacking a valid link. Preserve every distinct linked assumption and its consequence in verification output. Multiple explicit links to different assumptions are valid.

### Target configuration

For each occurrence, the build configuration **MUST** resolve one implementation of the named algorithm. Fix the implementation and variant, complete input encoding, parameter values or permitted per-call choices, output representation and independent verification procedure. Specify any input limits and how to obtain per-call parameters for checking. Require the full operand without implicit trimming, normalization or truncation. Reject unsupported input through the flow error path.

Missing, conflicting or unsupported configuration or an unavailable implementation at build time **MUST** block generation with a diagnostic at the transform. An assumption alone cannot supply a configuration. [Deterministic generation](../GASD-1.2/GASD_Specification.md#121-determinism-conformance) fixes the generated implementation for the same sources, target and configuration. Runtime results may vary when the configuration permits per-call randomness.


## Semantic AST and verification

### Occurrence and expression identity

Within a design revision, identify an annotation by its resolved source document and the position of its `@` token. Preserve its declaring owner and file-local alias. Multiple import paths to one occurrence yield one entry. Equal aliases in different files and identical operations at different positions remain distinct.

The semantic AST **MUST** carry the following information. Member names are illustrative. References may use IDs or structural paths if they resolve uniquely within the export.

| Node | Required information |
|---|---|
| `ResolvedAnnotation` | Occurrence, name, owner, attachment, alias, ordered `authoredArguments` with literal spelling and optional key, normalized `arguments`, and spans for the annotation, argument and alias |
| `Transform` | Expression span, enclosing flow and step, resolved `operand` subtree with binding identities and types, `String` result type, `annotationRef` and exact position in its consumer |
| `ASSUMPTION` | Source occurrence, text, consequence and authored targets with links to the resolved occurrences |

Normalize the examples to `{"s":"REVIEW_REQUIRED"}` and `{"algo":"bcrypt"}`. Preserve positional versus named spelling separately. A hash annotation has **expression** attachment even when stored alongside a field initializer. Each hash occurrence **MUST** resolve to exactly one `Transform` and vice versa. The annotation inventory and expression reference describe a single site.

In `build_credential` the operand resolves to the flow parameter `password`. The transform's result feeds step 1's assignment to `Credential.pwd_hash`. Step 2 reads step 1's record. For a call, preserve the resolved callee and argument index. For a nested expression, retain each parent and operand position up to the enclosing action. A display string, field name, flow ID or scalar type alone cannot establish these links.

### Extraction and pair verification

Use these [§14.7 semantic triples][triples]. The hash rule refines the [GEP-6 implementation modifier](GEP-6%3A%20GASD%201.2%20%E2%80%94%20Formal%20Semantics%2C%20Contract%20Modeling%2C%20and%20Verification%20Support.md#implementation-modifier-annotations) at each site. No alternate algorithm may supply that site's result. Other sites may select different algorithms.

| Annotation | Structural predicate | Runtime contract | Environmental dependency |
|---|---|---|---|
| `@status` | Legal owner, unique alias and exact lifecycle state | None | None |
| `@hash` | Unique alias, sole modifier, typed operand, selected algorithm, result and consumer | Each evaluation follows the [execution rules](#resolution-and-execution) and the consumer receives the independently checked result on success | Configured implementation available under the linked assumptions |

1. Check the certified AST against the original sources or a trusted inventory independently bound to that revision. Establish the complete set of occurrences and recheck arguments, owners, attachments, types, references, consumers and assumption links. Reject missing, extra, duplicated, conflicting or unsupported entries. Removing both an annotation and its inventory entry from the export cannot make it absent from the source.
2. Emit one structural claim per occurrence (POX Tier 1). For each hash add one runtime claim (Tier 2) and link the relevant environmental assumptions (Tier 3). Preserve each source assumption once and each dependency once per affected obligation. The flow's assignment, argument or return claim **MUST** reference the same transform result as the hash claim. Keep the expected target configuration as an explicit input when it is external to the AST.
3. To verify a proof obligation tree (POT) and Lean pair, independently reconstruct expected claims from the original source-checked, certified AST. Compare **both** artifacts with those claims, including coverage, tiers, dependencies, typed expressions, result bindings and evidence requirements. Matching artifacts and recomputed digests alone cannot detect the same omission in both.
4. On invalid input or failed reconstruction, report the occurrence and cause, withhold new artifacts and preserve any last verified pair. Successful validation, extraction or pair verification establishes no runtime outcome.

## Runtime evidence and outcomes

For each hash occurrence, fix the design revision, target configuration, run, expected cases and observation points before collecting evidence. Use an independent harness to establish which paths ran and how many evaluations were due. Observing only completed hash calls would miss a bypass.

1. **Correlate.** Identify each evaluation by occurrence, run, case, flow invocation and evaluation index. Bind the operand value, actual call input, implementation, algorithm, parameters, output or error, and immediate consumer to that evaluation. Distinguish repeated calls even when all strings are equal. Reject evidence assembled across invocations or supplied solely as a program verdict.
2. **Check the call.** Compare the actual call with the configured operation and the complete encoded operand. Independently check the output representation and result. For deterministic output recompute and compare exactly. For randomized output check the observed parameters against the configuration and verify the captured result against the input with those parameters. A second random output is no equality oracle.
3. **Check use and failure.** Establish that the actual consumer received that invocation's exact result. A different valid output for the same input still violates the claim. On failure check propagation and absence of a substitute effect. A correctly propagated error supplies no evidence of a successful transformation.
4. **Protect captures.** Keep inputs, outputs and sensitive parameters within the verifier's protected execution boundary. Reports, diagnostics and proof artifacts **MUST NOT** contain captured credentials or digests. Report occurrence and case IDs, evidence references, outcomes and reasons.

Apply the first matching row per occurrence and run. Report all established violations and evidence gaps, regardless of capture order.

| Outcome | Decision and example |
|---|---|
| **Violated** | Trustworthy evidence establishes a counterexample, even if another case has a gap. Examples include a complete trace showing a skipped or extra call, a wrong input or parameter, a negative independent check, a substituted result or a write after failure. |
| **Unverified** | No counterexample is established and coverage or evidence is insufficient. Examples include an absent or empty case plan, no successful evaluation, a missing consumer capture, replayed or duplicate submissions, or an unavailable checker. |
| **Satisfied for this run** | The plan and evidence are valid and complete, at least one successful evaluation was verified, and all required path, invocation, result and failure checks pass. |

An untaken branch requires no invocation. A complete trace showing two calls for one evaluation establishes a violation. Two copies of one capture establish a reporting gap. Exclude ambiguous, stale or unexpected captures from the decision about program behavior. Satisfaction covers only the observed cases and configuration.

---


# Rationale

The four lifecycle values retain the states already used by the specification and its metamodel. Treating `@status` as a runtime assertion would require an application to report a design review decision even when the application has no such behavior.

A field annotation could alternatively describe the format of a stored digest. That property is weaker than a claim that a particular operation produced the value. Requiring an explicit `TRANSFORM` preserves the source operand, evaluation site and consumer. It also avoids guessing whether a value read from storage should be transformed again.

The initial string signature limits the proposal to a representation the current toolchain can express. Binary inputs, additional algorithms and constraints on stored digest formats require separately specified contracts. Target configuration carries implementation details that an algorithm name alone cannot determine.

---

# Backwards Compatibility

This is a **validation tightening** for GASD 1.2. Existing tools may certify inputs that fail the proposed rules. GASD 1.1 retains its existing version rules. Other annotations, other transformation modifiers and prose invariants retain their current semantics.

| Existing source | Migration |
|---|---|
| Bare `@status` on an application field | If the field is ordinary data, remove the annotation and retain its declared type. If the author intended design review, obtain the actual state and attach it to the reviewed element. Never default to approval. |
| [`@status("REQUIRED")`](../examples/gasd-1.2/k8s_autoscaler_logic.gasd#L23) | Determine whether the author meant field presence or lifecycle review. Express the intended property explicitly. Do not silently map it to `REVIEW_REQUIRED`. |
| `@status("OFFICIAL")` on the [metamodel](../GASD-1.2/gasd-1.2.gasd#L39) | Retain the state and alias. |
| `pwd_hash: String @hash(algo="bcrypt") AS PWD_HASH` | Keep the field as data. When the flow actually computes its value, move the algorithm and alias to the corresponding `TRANSFORM` and link the implementation assumption. Never synthesize a missing input. |
| `TRANSFORM` in an older example without an alias | Add a unique `AS` identifier inside the expression and reference that occurrence in the assumption. |

Update the grammar, annotation tables, metamodel, examples and validator together. Publish support for typed transformations in consumers before relying on new exports. Re-export migrated sources and regenerate their matching artifacts. Preserve the original AST for historical pair checks. A consumer that cannot reconstruct an older claim must give a diagnostic and must not certify a weaker replacement.

Keep malformed examples as isolated rejection fixtures. Test parser rejection of invalid new sources separately from consumer rejection of invalid legacy ASTs. In particular, the [original two regression cases](../../Impl/tests/regression/test_semantic_coverage_gaps.py#L42) must remain testable even when the updated parser refuses to produce an AST for them.

---

# Reference Implementation (Optional)

This draft specifies proposed behavior. The following observations were reproduced with GASD Parser 2.2.19 and POX 1.2.14 on 2026-12-16.

| Input | Observed behavior | Proposed behavior |
|---|---|---|
| `@status("INVALID") AS USER_REVIEW` | The parser accepted it and POX verified the pair. | Reject the state during semantic validation. |
| `@status("REVIEW_REQUIRED") AS USER_REVIEW` | POX generated structural and `reported_status` claims. | Preserve the metadata and check it structurally. |
| Field-level `@hash(algo="bcrypt") AS PWD_HASH` | The parser accepted it. POX reported a missing invocation. | Reject the attachment during semantic validation. |
| The `build_credential` example above | The parser emitted `Transform` with result type `Any`. POX rejected the initializer. | Resolve the result to `String`, link the annotation to its operand and use the result in the field claim. |

Implementation work spans three components.

1. **Parser and semantic validator.** Update the annotation registry, argument validation, expression typing, assumption resolution and AST export. Preserve expression attachment even when a transform initializes a field. Report both original fixture errors independently.
2. **POX.** Align the [rule registry](../../Impl/pox/core/pot_construction/rule_registry.go#L442) and [annotation observer](../../Impl/pox/core/pot_construction/cpc_annotation_observer.go#L83) with the proposed triples. Add `Transform` handling to [typed expression lowering](../../Impl/pox/core/pot_construction/native_flow_expression.go#L291) and reuse it for [assignments](../../Impl/pox/core/pot_construction/flow_effects.go). Reconstruct the same typed relationship during pair verification.
3. **Runtime integration.** Record invocation identity and capture evidence at the input, output and consumer. Report unavailable evidence separately from a failed independent check.

---

# Test Plan

| ID | Test and expected result |
|---|---|
| AT-GEP11-001 | Validate all four states in positional and named forms. Verify the normalized state, source span, owner and alias. A field named `status` remains ordinary data. No runtime status claim is emitted. |
| AT-GEP11-002 | Export `build_credential` with positional and named algorithm arguments. Verify the input reference, `String` result, expression attachment, exact alias, field assignment and linked assumption. |
| AT-GEP11-003 | Use a transform in an initializer, update, call argument and return. Verify one invocation per executed expression and the dependency of each consumer on its own result. An untaken branch requires no invocation. |
| AT-GEP11-004 | Check a captured randomized result using its independent verifier. A substituted result violates the claim. Missing evidence leaves the claim unverified. Inspect reports for disclosure of sensitive inputs. |
| RT-GEP11-001 | Retain the metamodel's `OFFICIAL` declarations, the [manual review step](../../Validation/Regression/EPIC-004/integration_validation.gasd#L34) and ordinary `APPROVE` decisions. Preserve unrelated annotations and 1.1 behavior. |
| RT-GEP11-002 | Combine two files using the same file-local alias. Preserve each occurrence and its own assumption. Repeating an alias within one file still triggers `LINT-010`. |
| RT-GEP11-003 | Replay the [two original findings](../../Validation/Regression/EPIC-002/semantic_coverage_gaps.gasd#L10). Require separate diagnostics at lines 10 and 11 and no certified export. Replay malformed legacy ASTs separately and require rejection without publishing a pair. |
| NT-GEP11-001 | Reject bare, empty, unknown, wrongly cased, duplicate or nonliteral lifecycle states and a second `@status` on the same element. |
| NT-GEP11-002 | Reject missing, unknown, duplicate or mixed arguments, unsupported algorithms, a second modifier in a hash transform, misplaced annotations and a missing inner alias. Preserve `LINT-011` for the missing alias. |
| NT-GEP11-003 | Reject unresolved, optional, `Any` or non-string inputs and incompatible consumers. Locate the error on the relevant operand or consumer. |
| NT-GEP11-004 | An absent or ambiguous implementation assumption fails `LINT-012`. An unavailable configured implementation blocks generation without substitution. |
| NT-GEP11-005 | Swap an annotation reference, alter an algorithm, detach the operand or replace the consumed result in a pair. Verification must reject each mutation, including substitutions with the same scalar type. |

---

# Traceability

| Requirement | Specification and implementation | Tests |
|---|---|---|
| REQ-GEP11-001 · Argument and placement validation | [Appendix A](../GASD-1.2/GASD_Specification.md#appendix-a-formal-ebnf-grammar), [§14.6](../GASD-1.2/GASD_Specification.md#L882), [§15](../GASD-1.2/GASD_Specification.md#L953) | AT-GEP11-001, AT-GEP11-002, RT-GEP11-002, NT-GEP11-001, NT-GEP11-002 |
| REQ-GEP11-002 · Lifecycle metadata | [§10](../GASD-1.2/GASD_Specification.md#L660), [§14.4](../GASD-1.2/GASD_Specification.md#L848), [metamodel](../GASD-1.2/gasd-1.2.gasd#L254) | AT-GEP11-001, RT-GEP11-001, RT-GEP11-003, NT-GEP11-001 |
| REQ-GEP11-003 · Transformation typing and consumption | [§7](../GASD-1.2/GASD_Specification.md#L466), [§14.3](../GASD-1.2/GASD_Specification.md#L836), [HASH transformation](#hash-transformation) | AT-GEP11-002, AT-GEP11-003, RT-GEP11-003, NT-GEP11-002, NT-GEP11-003 |
| REQ-GEP11-004 · Evidence and integrity | [§9.2](../GASD-1.2/GASD_Specification.md#L611), [§14.7](../GASD-1.2/GASD_Specification.md#L902), [semantic AST and verification](#semantic-ast-and-verification), [pair verification](../../Impl/pox/core/pot_construction/cpc_pair.go) | AT-GEP11-004, RT-GEP11-002, NT-GEP11-004, NT-GEP11-005 |

---

# Change History

```text
2026-12-16 — Initial draft for lifecycle metadata and typed hash transformations.
```
