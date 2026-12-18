# GASD Enhancement Proposal (GEP)

```text
GEP: 11
Title: Standard Annotation Semantics for STATUS and HASH
Author: Agentic Software Design (https://github.com/agentic-software-design)
Status: Accepted
Type: Standards Track
Created: 2026-12-16
Requires: GEP 3 (TRANSFORM), GEP 6 (GASD 1.2)
```

---

# Abstract

GASD 1.2 treats `@status` as review metadata checked at design time and `@hash` as a typed operation inside `TRANSFORM`. The validator checks each occurrence before certifying the semantic AST. For a hash, the AST links the source operand, algorithm, implementation assumption and consumer so a verifier can check which value the program actually used.

---

# Motivation

The [POX validation replay](GEP-10-Analysis/POX-validation.md#annotation-findings) reported 44 `UNVERIFIABLE_OBLIGATION` errors in 27 files. Two came from [consecutive fields in one regression fixture][fixture]. These diagnostics identify missing verification procedures. They establish no runtime failure.

| POX contract | Declaration in the regression suite | Gap |
|---|---|---|
| `STATUS` | `status: Integer @status AS USER_STATUS` | The annotation supplies no review state. An integer field named `status` cannot supply one. |
| `HASH` | `pwd_hash: String @hash(algo="bcrypt") AS PWD_HASH` | The annotation names an algorithm but identifies neither the input nor an operation that produces the field value. |

The earlier GASD 1.2 tables listed different lifecycle states. [§14.4][metadata] originally listed two, [§10][lifecycle] added `REVIEW_REQUIRED`, and the [metamodel](../GASD-1.2/gasd-1.2.gasd#L254-L257) also used `OFFICIAL`. For hashing, [§14.3][modifiers] listed an implementation modifier and the [§7 example][flows] omitted the alias required by [§14.6][aliases].

[GEP-10](GEP-10%3A%20Structured%20Invariant%20Verification.md#scope-of-the-44-pox-findings) addresses the other 42 findings independently. In particular, verifying one hash invocation cannot establish the [two system-wide hashing policies](GEP-10-Analysis/POX-validation.md#regression) expressed as prose invariants.

---

# Specification

## Placement and arguments

Apply these rules per declaring document. [§3](../GASD-1.2/GASD_Specification.md#3-context--directives) selects GASD 1.2 for `VERSION 1.2` and `VERSION 1.2.0`. Importing a 1.1 or unversioned document preserves its 1.1 rules.

[Appendix A][grammar] includes the following productions. Use `status_annotation` at an eligible `annotation` site and `hash_transform` for a `term` whose modifier list contains `@hash`. The named forms add `=` syntax for these two names only. The generic `value_list` production does not express named arguments.

```ebnf
status_annotation ::= "@" "status" "(" [ "s" "=" ] string_literal ")" "AS" identifier
hash_selector     ::= "@" "hash" "(" [ "algo" "=" ] string_literal ")"
hash_annotation   ::= hash_selector "AS" identifier
hash_transform    ::= "TRANSFORM" "(" value "," hash_annotation ")"
```

Outside a transform, `hash_selector` is legal only as an [`ASSUMPTION.AFFECTS` reference](#implementation-assumptions). It creates no annotation or invocation. Parsers may validate after parsing generic syntax, but **MUST NOT** accept a malformed occurrence through a generic annotation, call or modifier rule.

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

- Allow `@status` at existing annotation sites on declarations, fields, resource items and flow steps. Bind it to the directly annotated element. An annotation directly in a step's `block` belongs to that step. To preserve the [manual review example][manual], also admit `status_annotation` immediately after the `indent` in `achieve_body`, before `POSTCONDITION`.
- Allow at most one `@status` per owner across all sites, including the header and body of the same step. Different aliases do not make a second state valid. Reject unattached metadata and any use as an expression or transformation modifier.
- Absence leaves the state unspecified. A bare `@status` is invalid. A state never propagates to a child, caller or importing document. An explicit child state is independent of the parent's.
- Preserve the state and alias for review. Neither `APPROVED` nor `OFFICIAL` by itself authorizes generation, identifies a reviewer or overrides an [`APPROVE` decision](../GASD-1.2/GASD_Specification.md#questions--approvals). The separate `APPROVE.STATUS` vocabulary remains `APPROVED` and `REJECTED`. `REJECTED` is invalid in `@status`.
- Check this metadata structurally. It creates no [§5.3 validation guard](../GASD-1.2/GASD_Specification.md#53-annotation-enforcement-via-validate-binding), derived runtime test or missing-`VALIDATE` warning. Other field constraints still apply. A verifier **MUST NOT** infer an application transition, process exit status, review witness or runtime `reported_status` claim.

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

- Resolve a bare alias such as `AFFECTS: [PWD_HASH]` in the assumption's declaring file. To reference another file, qualify the alias with the imported namespace or import alias, for example `Credentials.PWD_HASH` for `IMPORT "credentials.gasd" AS Credentials`. Require exactly one resolved occurrence. Import order cannot resolve a tie. A wildcard, enclosing flow, destination field or mention in prose cannot discharge this requirement.
- The [GEP-6 selector](GEP-6%3A%20GASD%201.2%20%E2%80%94%20Formal%20Semantics%2C%20Contract%20Modeling%2C%20and%20Verification%20Support.md#81-explicit-assumption-blocks) `AFFECTS: [@hash("bcrypt")]` matches by normalized algorithm **in the declaring file only**. Require exactly one match. For two such transforms, list their distinct aliases to cover both. A selector never needs `AS`.
- Reject unknown or ambiguous targets at the reference. Report [`LINT-012`][lint] at each hash lacking a valid link. Preserve every distinct linked assumption and its consequence in verification output. Multiple explicit links to different assumptions are valid.

### Target configuration

For each occurrence, the build configuration **MUST** resolve one implementation of the named algorithm. Fix the implementation and variant, complete input encoding, parameter values or permitted per-call choices, output representation and independent verification procedure. Specify any input limits and how to obtain per-call parameters for checking. Require the full operand without implicit trimming, normalization or truncation. Reject unsupported input through the flow error path.

If the configuration is missing, conflicting or unsupported, or the implementation is unavailable at build time, the generator **MUST** report the transform and stop generation. An assumption alone cannot supply a configuration. [Deterministic generation](../GASD-1.2/GASD_Specification.md#121-determinism-conformance) fixes the generated implementation for the same sources, target and configuration. Runtime results may vary when the configuration permits per-call randomness.

## Semantic AST and verification

### Occurrence and expression identity

Within a design revision, identify an annotation by its resolved source document and the position of its `@` token. Preserve its declaring owner and file-local alias. Multiple import paths to one occurrence yield one entry. Equal aliases in different files and identical operations at different positions remain distinct.

The semantic AST **MUST** carry the following information. Member names are illustrative. References may use IDs or structural paths if they resolve uniquely within the export.

| Node | Required information |
|---|---|
| `ResolvedAnnotation` | Occurrence, name, owner, attachment, alias, ordered `authoredArguments` with literal spelling and optional key, normalized `arguments`, and spans for the annotation, argument and alias |
| `Transform` | Expression span, enclosing flow and step, resolved `operand` subtree with binding identities and types, `String` result type, `annotationRef` and exact position in its consumer |
| `ASSUMPTION` | Source occurrence, text, consequence and authored targets with links to the resolved occurrences |

Normalize positional and named arguments to the same keys, `s` for status and `algo` for hash. The examples yield `{"s":"REVIEW_REQUIRED"}` and `{"algo":"bcrypt"}`. A hash annotation has **expression** attachment even when stored alongside a field initializer. Require a one-to-one correspondence between `@hash` occurrences and `Transform` nodes using this modifier. The annotation inventory and expression reference describe a single site.

In `build_credential` the operand resolves to the flow parameter `password`. The transform's result feeds step 1's assignment to `Credential.pwd_hash`. Step 2 reads step 1's record. For a call, preserve the resolved callee and argument index. For a nested expression, retain each parent and operand position up to the enclosing action. A display string, field name, flow ID or scalar type alone cannot establish these links.

### Extraction and pair verification

Use these [§14.7 semantic triples][triples]. The hash rule refines the [GEP-6 implementation modifier](GEP-6%3A%20GASD%201.2%20%E2%80%94%20Formal%20Semantics%2C%20Contract%20Modeling%2C%20and%20Verification%20Support.md#implementation-modifier-annotations) at each site. No alternate algorithm may supply that site's result. Other sites may select different algorithms.

| Annotation | Structural predicate | Runtime contract | Environmental dependency |
|---|---|---|---|
| `@status` | Legal owner, unique alias and exact lifecycle state | None | None |
| `@hash` | Unique alias, sole modifier, typed operand, selected algorithm, result and consumer | Each evaluation follows the [execution rules](#resolution-and-execution) and the consumer receives the independently checked result on success | Configured implementation available under the linked assumptions |

1. Validate the certificate against the exact AST and source revision. Check coverage against the original sources or a trusted inventory independently bound to that revision. Recompute normalized arguments from the authored sequence. Recheck owners, aliases, attachments, types, references, consumers and assumption links. If correspondence cannot be established, or entries are missing, extra, duplicated, conflicting or unsupported, block extraction.
2. Emit one structural claim per occurrence (POX Tier 1). For each hash add one runtime claim (Tier 2) and link the relevant environmental assumptions (Tier 3). Preserve each source assumption once and each dependency once per affected obligation. Every consumer claim **MUST** reference the same transform result as the hash claim. The runtime claim must require complete evidence under the expected configuration, supplied as an explicit input when external to the AST.
3. To verify a proof obligation tree (POT) and Lean pair, independently reconstruct expected claims from the original source-checked, certified AST. Compare **both** artifacts with those claims, including coverage, tiers, dependencies, typed expressions, result bindings and evidence requirements. Matching artifacts and recomputed digests alone cannot detect the same omission in both.
4. On invalid input, failed reconstruction or a mismatch in either artifact, report the occurrence and cause, withhold new artifacts and preserve any last verified pair. Successful validation, extraction or pair verification establishes no runtime outcome.

## Runtime evidence and outcomes

Before collection, an independent harness **MUST** fix the design revision, occurrence, target configuration, run ID, expected case IDs and observation points. An absent, empty or untrusted plan, or duplicate expected IDs, leaves the occurrence **unverified**. For a valid plan, use the actual control flow and source expression to establish which evaluations were due. Counting only completed hash calls would miss a bypass.

1. **Correlate.** Identify each evaluation by occurrence, run, case, flow invocation and evaluation index. Record the operand value, actual call input, implementation, algorithm, parameters, output or error, and immediate consumer for that evaluation. Require one trace per expected case. Check provenance independently. Exclude stale, unexpected or mixed traces and every copy of a duplicate submission. Record these and missing traces as gaps. A program-supplied verdict cannot replace observations.
2. **Check the call.** Compare the observed invocation count, implementation, algorithm, parameters and complete encoded input with the expected operation. Independently check the output representation and result. For deterministic output, recompute and compare exactly. For randomized output, verify the captured result against the input using the recorded, allowed parameters. Comparing two fresh random outputs cannot establish correctness.
3. **Check use and failure.** Trace the result to the immediate consumer and compare the consumed value exactly. Equal strings from distinct invocations cannot establish that link. Substitution of another valid output for the same input violates the claim. On failure check error propagation and absence of a substitute effect. A correctly propagated error supplies no evidence of a successful transformation.
4. **Protect captures.** Keep inputs, outputs and sensitive parameters within the verifier's protected execution boundary. Reports, diagnostics and proof artifacts **MUST NOT** contain captured credentials or digests. Report occurrence and case IDs, evidence references, outcomes and reasons.

Apply the first matching row per occurrence and run. Report all established violations and evidence gaps, regardless of capture order.

| Outcome | Decision and example |
|---|---|
| **Violated** | An expected case has complete, independently attributable evidence for a failed check, even if another check has a gap. Examples include a skipped or extra call, a wrong input or parameter, a negative independent check, a substituted result or a write after failure. |
| **Unverified** | No counterexample is established and coverage or evidence is insufficient. Examples include no successful evaluation, a missing consumer capture, a duplicate submission or an unavailable checker. |
| **Satisfied for this run** | The plan and evidence are valid and complete, at least one successful evaluation was verified, and all required path, invocation, result and failure checks pass. |

An untaken branch requires no invocation. A complete trace showing two calls for one evaluation establishes a violation. Two copies of one trace establish a reporting gap. Satisfaction covers only the observed cases and configuration.

---

# Rationale

The four lifecycle values retain the states already used by the specification and its metamodel. Treating `@status` as a runtime assertion would require an application to report a design review decision even when the application has no such behavior.

A field annotation could alternatively describe the format of a stored digest. That property is weaker than a claim that a particular operation produced the value. Requiring an explicit `TRANSFORM` preserves the source operand, evaluation site and consumer. It also avoids guessing whether a value read from storage should be transformed again.

The initial string signature limits the proposal to a representation the current toolchain can express. Binary inputs, additional algorithms and constraints on stored digest formats require separately specified contracts. Target configuration carries implementation details that an algorithm name alone cannot determine.

---

# Backwards Compatibility

This is a **validation tightening** for GASD 1.2. Older tools may certify inputs that fail these rules. GASD 1.1 retains its existing version rules. Other annotations, other transformation modifiers and prose invariants retain their current semantics.

| Existing source | Migration |
|---|---|
| Bare `@status` on an application field | If the field is ordinary data, remove the annotation and retain its declared type. If the author intended design review, obtain the actual state and attach it to the reviewed element. Never default to approval. |
| `@status("REQUIRED")` | Determine whether the author meant field presence or lifecycle review. The [autoscaler example](../examples/gasd-1.2/k8s_autoscaler_logic.gasd#L23) now uses a required `String` field. Never infer `REVIEW_REQUIRED`. |
| `@status("OFFICIAL")` on the [metamodel](../GASD-1.2/gasd-1.2.gasd#L39) | Retain the state and alias. |
| `pwd_hash: String @hash(algo="bcrypt") AS PWD_HASH` | Keep the field as data. When the flow actually computes its value, move the algorithm and alias to the corresponding `TRANSFORM` and link the implementation assumption. Never synthesize a missing input. |
| `TRANSFORM` in an older example without an alias | Add a unique `AS` identifier inside the expression and reference that occurrence in the assumption. |
| One `@hash("bcrypt")` selector matches two operations | If the assumption applies to both, list both aliases in `AFFECTS`. Otherwise link each operation to the assumption that actually applies. |

Update validators and consumers to support typed transformations before migrating sources. Re-export the sources and regenerate matching artifacts. Retain original sources, ASTs and pairs for historical checks under their original rules. A legacy `PASSED` marker cannot establish conformance to this proposal. Consumers **MUST** reject claims they cannot reconstruct without guessing or weakening them.

Preserve the [original negative controls][regressions]. Exercise invalid new sources at the parser and retain source-matched legacy exports to test consumer rejection independently. Keep historical replay counts separate from runs over migrated sources.

---

# Reference Implementation (Optional)

The [specification](../GASD-1.2/GASD_Specification.md#148-status-and-hash-verification), [metamodel](../GASD-1.2/gasd-1.2.gasd#L597) and [tutorial](../GASD-1.2/GASD_Tutorial.md#35-review-state-and-hash-transformations) incorporate GEP-11. GASD Parser 2.2.19 validates the metamodel. The following results from 2026-12-17 show the remaining gaps in that parser and POX 1.2.14. For each example, save the complete block as `source.gasd` in its own empty directory. Run each command only if the previous one succeeds.

```sh
gasd_parser --ast-sem --ast-output ast.json source.gasd
pox ast.json --pot-output pot.json
pox --verify-pair ast.json pot.json lean_pos.lean
```

| Input or variation | Observed behavior | Required behavior |
|---|---|---|
| [Review example](#status-lifecycle-metadata) | POX verified the pair with a structural claim and a `reported_status` runtime claim. | Emit only the structural status claim. |
| Replace the state with `"INVALID"` | The parser accepted it and POX verified the pair. | Reject the state. |
| Replace the argument with `s="APPROVED", s="DRAFT"` | The AST retained both authored arguments but mapped `s` to `DRAFT`. POX verified the pair. | Reject the second argument. |
| [Regression fields][fixture] | The parser accepted both. POX reported missing state and missing invocation. | Diagnose both before certification. |
| [Credential example](#hash-transformation) | The parser exported expression attachment, a `String` operand and an `Any` result. POX stopped at `missing concrete operand type`. | Export a typed `String` result and link it to the assignment claim. |
| Remove the credential example's `ASSUMPTION` | The parser still certified the AST. | Fail `LINT-012`. |
| Replace `[PWD_HASH]` with `[@hash("bcrypt")]` | The parser reported `CPC-RECONCILIATION` for an annotation with no owner. | Resolve a reference to the single transformation. |

1. **Parser.** Check [authored syntax][syntax] before [registry validation][registry]. Register `status`, replace the type and field scopes for `hash` with expression attachment, check aliases file-wide and remove the [hash lint exemption][lint-engine]. Reconcile [assumption targets][resolver] with the [source inventory][inventory] and type the [transform operand and result][typing].
2. **POX.** Align the [tier registry][tiers] and [observer][observer] with the §14.7 triples. Implement `Transform` in [typed expression lowering][lowering] and reuse it for [assignment effects][effects]. The [diagnostic replay](GEP-10-Analysis/POX-validation.md#hash) exposed `unsupported typed operand "Transform"` after editing the result type in a copy. Only an unmodified, certified export can demonstrate end-to-end support.
3. **Runtime.** Observe both sides of the call and its consumer independently of the candidate. Distinguish an unavailable checker from a checker that rejects the result.

---

# Test Plan

These are conformance tests for the proposal. Use the [observed results](#reference-implementation-optional) as a baseline for older tools.

| ID | Test and expected result |
|---|---|
| AT-GEP11-001 | Exercise the four states in both argument forms. Assert the exact `s` value, authored spelling, span, owner, alias and one Tier 1 status claim. Give the field its own distinct state and then omit it. Check independence and absence of guards or runtime claims. |
| AT-GEP11-002 | Export `build_credential` with each algorithm and its corresponding assumption, varying argument form and ASCII case. Check canonical `algo`, parameter binding, `String` result, expression attachment, alias, assignment and assumption. Verify the POT and Lean pair without asserting a runtime verdict. |
| AT-GEP11-003 | Exercise an initializer, update, call argument, nested transform and return. Repeat with equal inputs. Check one invocation per active evaluation, correct operand and consumer positions, none on an untaken branch and none on reread. |
| AT-GEP11-004 | Verify deterministic and randomized outputs independently. Substituting a second valid randomized output at the consumer violates the claim. Missing evidence leaves it unverified. Inspect diagnostics, reports and artifacts for leaked capture values. |
| AT-GEP11-005 | Match a unique selector across positional and named spellings. Then cover two transforms by alias in one assumption and attach another assumption to just one. Verify exact Tier 3 dependencies without duplicates in either declaration order. |
| RT-GEP11-001 | Preserve the metamodel's `OFFICIAL` declarations, [manual review step][manual], `APPROVE` decisions, ordinary field constraints and unrelated modifiers. Check `1.2.0` parity and unchanged 1.1 and unversioned behavior. |
| RT-GEP11-002 | Combine files sharing an alias and import one twice through different paths. Resolve local and import-qualified targets to their respective sites, once each. Reject a same-file alias collision across owners or annotation kinds with `LINT-010`. |
| RT-GEP11-003 | Replay the [original AST](GEP-10-Analysis/POX-validation.md#reproduction) with POX 1.2.14. Expect exit `1`, 42 invariant and two annotation findings, and no new pair. With a conforming validator require separate [fixture][fixture] errors at `10:20` and `11:21` (one-based lines, zero-based columns) and no certified export. Reject malformed legacy ASTs independently. |
| NT-GEP11-001 | Reject bare, empty, unknown, padded, wrongly cased, duplicate or nonliteral states, `REJECTED`, a second status on the same owner and a status used as a modifier. |
| NT-GEP11-002 | For both annotations reject extra, missing, mixed, duplicate or misspelled arguments, incorrect alias syntax and missing aliases (`LINT-011`). Reject unsupported algorithms, missing operands, multiple modifiers, direct field or step hashes and transforms in postconditions. |
| NT-GEP11-003 | Reject unresolved names, unavailable step results, optional values, `Any` and non-string inputs even with a `String` destination. Locate incompatible assignments, arguments and returns at the consumer. |
| NT-GEP11-004 | Try no assumption, a wildcard alone, a missing consequence, an unrelated alias and a selector with two matches. Require `LINT-012` for each uncovered site. With valid links, a missing or conflicting configuration or unavailable implementation blocks generation. |
| NT-GEP11-005 | Swap same-typed operands, annotation references or consumers. Change a state, algorithm, tier or dependency. Mutate one artifact and then both together, recomputing digests. Pair verification must reject every mutation. |
| NT-GEP11-006 | Drop a status and its inventory entry, forge normalized arguments, detach the hash operand, duplicate a site or redirect its link to another file. Extraction must reject each against trusted source and preserve the last verified pair. |
| NT-GEP11-007 | Force operand and operation failures. Check invocation counts of zero and one respectively, propagation and no dependent effect. A fallback write, truncated input, bypass or extra call in a complete trace violates the claim. |
| NT-GEP11-008 | Try an empty plan, an untaken path only, a stale run, duplicate capture, mixed invocations or unavailable checker. Each leaves the claim unverified. With a valid plan and a separate verified counterexample, report the violation and the gap in either arrival order. |

---

# Traceability

| Requirement | Specification and implementation | Tests |
|---|---|---|
| REQ-GEP11-001 · Argument and placement validation | [Appendix A][grammar], [§14.6][aliases], [§15][lint], [syntax][syntax] | AT-GEP11-001, AT-GEP11-002, RT-GEP11-002, NT-GEP11-001, NT-GEP11-002 |
| REQ-GEP11-002 · Lifecycle metadata | [§10][lifecycle], [§14.4][metadata], [status rules](#status-lifecycle-metadata), [registry][registry] | AT-GEP11-001, RT-GEP11-001, RT-GEP11-003, NT-GEP11-001 |
| REQ-GEP11-003 · Transformation typing and consumption | [§7][flows], [§14.3][modifiers], [execution](#resolution-and-execution), [typing][typing] | AT-GEP11-002, AT-GEP11-003, RT-GEP11-003, NT-GEP11-002, NT-GEP11-003, NT-GEP11-007 |
| REQ-GEP11-004 · Evidence and integrity | [§14.7][triples], [runtime outcomes](#runtime-evidence-and-outcomes), [observer][observer] | AT-GEP11-003, AT-GEP11-004, NT-GEP11-005, NT-GEP11-007, NT-GEP11-008 |
| REQ-GEP11-005 · Environmental dependencies | [§9.2][assumptions], [assumption resolution](#implementation-assumptions), [configuration](#target-configuration) | AT-GEP11-005, RT-GEP11-002, NT-GEP11-004, NT-GEP11-005 |
| REQ-GEP11-006 · Faithful extraction and migration | [semantic AST](#semantic-ast-and-verification), [pair verification][pair], [migration](#backwards-compatibility) | AT-GEP11-001, AT-GEP11-002, RT-GEP11-002, RT-GEP11-003, NT-GEP11-005, NT-GEP11-006 |

---

# Change History

```text
2026-12-16 — Initial draft for lifecycle metadata and typed hash transformations.
2026-12-17 — Clarified source validation, assumption resolution, expression identity, pair verification and runtime outcomes. Expanded regression and mutation tests.
2026-12-17 — Accepted and incorporated into GASD 1.2 sections 7.4, 9.2, 10, 14, 15, Appendix A and the metamodel.
```

[flows]: ../GASD-1.2/GASD_Specification.md#7-design-flows--flow
[assumptions]: ../GASD-1.2/GASD_Specification.md#92-explicit-assumptions--assumption-gasd-12-addition
[lifecycle]: ../GASD-1.2/GASD_Specification.md#lifecycle--status
[modifiers]: ../GASD-1.2/GASD_Specification.md#143-implementation-modifiers
[metadata]: ../GASD-1.2/GASD_Specification.md#144-metadata--lifecycle
[aliases]: ../GASD-1.2/GASD_Specification.md#146-obligation-identifiers--as-gasd-12-addition
[triples]: ../GASD-1.2/GASD_Specification.md#147-annotation-semantic-triples-gasd-12-addition
[lint]: ../GASD-1.2/GASD_Specification.md#15-linting-engine-gasd-12-addition
[grammar]: ../GASD-1.2/GASD_Specification.md#appendix-a-formal-ebnf-grammar
[fixture]: https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Validation/Regression/EPIC-002/semantic_coverage_gaps.gasd#L10-L11
[manual]: https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Validation/Regression/EPIC-004/integration_validation.gasd#L33-L35
[regressions]: https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Impl/tests/regression/test_semantic_coverage_gaps.py#L42-L57
[syntax]: https://github.com/General-Agentic-Software-Design/GASD-Parser-Validator/blob/25fa3649b63251cd69c25f00f554876ae40b7d1a/Impl/grammar/GASDParser.g4#L539-L548
[registry]: https://github.com/General-Agentic-Software-Design/GASD-Parser-Validator/blob/25fa3649b63251cd69c25f00f554876ae40b7d1a/Impl/semantic/AnnotationRegistry.py#L119-L124
[lint-engine]: https://github.com/General-Agentic-Software-Design/GASD-Parser-Validator/blob/25fa3649b63251cd69c25f00f554876ae40b7d1a/Impl/semantic/LintEngine.py#L169-L188
[resolver]: https://github.com/General-Agentic-Software-Design/GASD-Parser-Validator/blob/25fa3649b63251cd69c25f00f554876ae40b7d1a/Impl/semantic/AssumptionResolver.py#L83-L102
[inventory]: https://github.com/General-Agentic-Software-Design/GASD-Parser-Validator/blob/25fa3649b63251cd69c25f00f554876ae40b7d1a/Impl/semantic/CPCInventory.py#L271-L272
[typing]: https://github.com/General-Agentic-Software-Design/GASD-Parser-Validator/blob/25fa3649b63251cd69c25f00f554876ae40b7d1a/Impl/semantic/StepExpressionResolver.py#L281-L284
[tiers]: https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Impl/pox/core/pot_construction/rule_registry.go#L442-L465
[observer]: https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Impl/pox/core/pot_construction/cpc_annotation_observer.go#L83-L138
[lowering]: https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Impl/pox/core/pot_construction/native_flow_expression.go#L291-L325
[effects]: https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Impl/pox/core/pot_construction/flow_effects.go#L20-L34
[pair]: https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/9c924ff1b6d617cee605f588d36a3ad86cc1d520/Impl/pox/core/pot_construction/cpc_pair.go#L73-L129
