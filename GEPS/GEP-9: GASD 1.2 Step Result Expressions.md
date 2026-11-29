# GASD Enhancement Proposal (GEP)

```text
GEP: 9
Title: GASD 1.2 Step Result Expressions
Author: Agentic Software Design (https://github.com/agentic-software-design)
Status: Accepted
Type: Standards Track
Created: 2026-11-29
Requires: GEP 6 (GASD 1.2)
```

---

# Abstract

Formalize `result_of(step N)` as a GASD 1.2 expression that reads the result of a numbered step in the enclosing `FLOW`. Appendix A defines the syntax for use in assignments, `RETURN` operands, and field access. The semantic AST preserves the link to the producing step and its resolved result type so validators and downstream tools can check the expression.

---

# Motivation

The §7 example assigns `payment_id = result_of(step 3)`. Bundled designs also use the expression in `RETURN` and select fields from its result. Appendix A previously defined `RETURN expr` and ordinary call arguments while omitting the `step N` form. The specification also left the semantic AST contract for the reference undefined. [§7 design flows](../GASD-1.2/GASD_Specification.md#7-design-flows--flow) · [Appendix A](../GASD-1.2/GASD_Specification.md#appendix-a-formal-ebnf-grammar) · [Example returning a result field](../examples/gasd-1.2/microservice_inventory_sync.gasd)

The parser's own acceptance criterion `AC-SEMAST-001-12` already requires a `StepReferenceNode`. Parser 2.2.2 accepts `RETURN result_of(step 1)` and exports the operand as a generic `String` with value `result_of(step1)` and no step link. POX 1.2.1 tries to resolve that text as a name and reports `UNVERIFIABLE_OBLIGATION` even when step 1 establishes its type with `POSTCONDITION: result IS Integer`. A typed reference gives validators, generators, and proof tools the producer and type they need. [Parser acceptance criterion](https://github.com/General-Agentic-Software-Design/GASD-Parser-Validator/blob/0457b20e6cfc3f6ff9782908fb37b9895d2f6654/Requirements/ver-1.x/ver-1.2/GASD%20Semantic%20AST.md#L85) · [Parser export](https://github.com/General-Agentic-Software-Design/GASD-Parser-Validator/blob/0457b20e6cfc3f6ff9782908fb37b9895d2f6654/Impl/semantic/SemanticPipeline.py#L236) · [POX return resolver](https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/ec9a32923217aeeab4acc3ae018f1fff86fed478/Impl/pox/core/pot_construction/semantic_extraction.go#L647-L662)

---

# Specification

## Grammar

Add a step result expression to `term`. Each `step_number` uses the same unsigned integer production as a numbered step label. A property value can follow either `:` or `=`, and `RETURN` takes the ordinary `expr` production. The excerpt uses the remaining productions from Appendix A. [Appendix A](../GASD-1.2/GASD_Specification.md#appendix-a-formal-ebnf-grammar)

```ebnf
step_number      ::= unsigned_integer
step_result_expr ::= "result_of" "(" "step" step_number ")"
term             ::= "TRANSFORM" "(" value "," annotations ")"
                   | string_literal | number_literal | boolean_literal | "null" | "void"
                   | step_result_expr { "." name_segment }
                   | qualified_name [ "(" [ arg_list ] ")" ]
                   | "(" expr ")"
property         ::= identifier ( ":" | "=" ) value
```

```gasd
VERSION 1.2
CONTEXT: "Payment record construction"
TARGET: "Go"
NAMESPACE: "example.payments"

TYPE ProviderReceipt:
    id: String

TYPE Payment:
    payment_id: String

FLOW create_payment() -> Payment:
    1. ACHIEVE "Create a provider receipt":
        POSTCONDITION: result IS ProviderReceipt
    2. CREATE Payment:
        payment_id = result_of(step 1).id
    3. RETURN result_of(step 2)
```

## Resolution and typing

- `N` **MUST** resolve to exactly one numbered step in the enclosing `FLOW`. The reference evaluates to that step's result. The result **MUST** be available on the execution path when the expression is evaluated.
- The producing operation or a postcondition on `result` establishes the result type. For example, `CREATE Payment` produces a `Payment`, and `POSTCONDITION: result IS Integer` establishes an `Integer` result. A non-null check such as `result != null` establishes only non-nullness.
- A field access uses the selected field's declared type. In the example, `result_of(step 1)` has type `ProviderReceipt` and `.id` has type `String`.
- For a `FLOW` with a declared output type, semantic validation **MUST** check a step-result `RETURN` operand for compatibility with that type. If the operand type cannot be established for the check, report the unresolved type at the `RETURN` operand. A `Void` flow may complete by reaching the end of its body. [§7.3 step result expressions](../GASD-1.2/GASD_Specification.md#73-step-result-expressions--result_ofstep-n)

## Semantic AST

The semantic AST **MUST** represent `result_of(step N)` as an abstract `StepReferenceNode` with the numeric step number, a link to the resolved step, and the producer's resolved result type when it can be established. Represent an unresolved type explicitly. A member access expression **MUST** retain the `StepReferenceNode` as its base so consumers can follow the link after field selection. Implementations **MAY** choose their concrete node and serialization formats. [§7.3 step result expressions](../GASD-1.2/GASD_Specification.md#73-step-result-expressions--result_ofstep-n)

---

# Rationale

A dedicated expression gives `step N` a precise meaning at its existing use sites. Extending the general argument grammar would accept the syntax more broadly and would still leave each consumer to determine which calls refer to step results.

Keeping the source text as a string is convenient for display. Resolving a step from that text adds a second interpretation of syntax and scope in each consumer. A semantic link lets the parser resolve that reference once. Carrying the producer's type also lets a checker compare it independently with the flow's expected output. Allowing implementation-specific serialization gives tools latitude to fit this information into their existing AST formats.

---

# Backwards Compatibility

The spelling used by existing GASD 1.2 designs remains valid. Both property separators remain available. A design whose step-result return has an unresolved type can establish the type through the producing operation or its postcondition. A design with a missing or ambiguous step number must correct the reference.

AST consumers that read only the former string operand need support for the structured reference in their parser's export format. After updating producer and consumer, regenerate semantic AST artifacts from the GASD source so the verifier receives the resolved link and type.

---

# Reference Implementation (Optional)

The upstream specification contains the language and AST rules in §7.3 and the productions in Appendix A. Parser and POX implementation work remains. Parse the step-result expression, resolve the producer and its type during semantic analysis, and preserve the structure in AST exports. The downstream return resolver can then follow the producer link and use the resolved operand type for its proof obligation. [§7.3 step result expressions](../GASD-1.2/GASD_Specification.md#73-step-result-expressions--result_ofstep-n) · [Appendix A](../GASD-1.2/GASD_Specification.md#appendix-a-formal-ebnf-grammar)

---

# Test Plan

| ID | Type | Expected result |
| --- | --- | --- |
| `AT-GEP9-001` | Acceptance | The example exports the assignment's field access with a `StepReferenceNode` linked to step 1 and typed `ProviderReceipt`. The field has type `String`. The return operand links to step 2 and has type `Payment`. |
| `AT-GEP9-002` | Acceptance | Two flows can each refer to their own step 1. Each AST link resolves to its enclosing flow's producer in both single-file and combined AST exports. |
| `AT-GEP9-003` | Acceptance | An `Integer` flow whose step 1 establishes `result IS Integer` returns `result_of(step 1)`. The AST carries the producer link and `Integer` type. POX emits a typed return obligation and its Lean/POT pair passes verification. |
| `RT-GEP9-001` | Regression | Ordinary calls, qualified names, literal return operands, and explicit `DEPENDS_ON STEP N` clauses retain their existing form and meaning. Both `:` and `=` work for properties in flow blocks. |
| `RT-GEP9-002` | Regression | A `Void` flow that completes after its final side-effecting step extracts successfully with no explicit return operand. |
| `NT-GEP9-001` | Negative | Syntax validation rejects `result_of(step 1.5)` and `result_of(step 1, step 2)`. Semantic validation diagnoses a missing or ambiguous producer, including a number that exists solely in another flow. |
| `NT-GEP9-002` | Negative | A reachable reference to a result unavailable on its execution path fails the availability requirement. |
| `NT-GEP9-003` | Negative | An `Integer` flow returning a known `String` step result reports a type mismatch. A producer that only asserts `result != null` yields an unresolved-type diagnostic when its result is returned as an `Integer`. |

The typed return case in `AT-GEP9-003` reproduces the current Parser 2.2.2 and POX 1.2.1 failure. The table specifies the expected results for a conforming implementation.

---

# Traceability

| Requirement | Specification and artifacts | Tests |
| --- | --- | --- |
| Parse step result expressions in assignments and returns, including field access | [§7 example](../GASD-1.2/GASD_Specification.md#7-design-flows--flow) · [Appendix A](../GASD-1.2/GASD_Specification.md#appendix-a-formal-ebnf-grammar) | `AT-GEP9-001`, `RT-GEP9-001`, `NT-GEP9-001` |
| Resolve and preserve the producer in the semantic AST | [§7.3 step result expressions](../GASD-1.2/GASD_Specification.md#73-step-result-expressions--result_ofstep-n) · [AC-SEMAST-001-12](https://github.com/General-Agentic-Software-Design/GASD-Parser-Validator/blob/0457b20e6cfc3f6ff9782908fb37b9895d2f6654/Requirements/ver-1.x/ver-1.2/GASD%20Semantic%20AST.md#L85) · [AC-SEMAST-006-08](https://github.com/General-Agentic-Software-Design/GASD-Parser-Validator/blob/0457b20e6cfc3f6ff9782908fb37b9895d2f6654/Requirements/ver-1.x/ver-1.2/GASD%20Semantic%20AST.md#L356) | `AT-GEP9-001`, `AT-GEP9-002`, `NT-GEP9-001`, `NT-GEP9-002` |
| Preserve the result type and check compatibility with the flow output | [§7.3 return checks](../GASD-1.2/GASD_Specification.md#73-step-result-expressions--result_ofstep-n) · [POX return resolver](https://github.com/General-Agentic-Software-Design/Proof-Obligation-Extractor/blob/ec9a32923217aeeab4acc3ae018f1fff86fed478/Impl/pox/core/pot_construction/semantic_extraction.go#L647-L662) | `AT-GEP9-001`, `AT-GEP9-003`, `RT-GEP9-002`, `NT-GEP9-003` |

---

# Change History

```text
2026-11-29 — Initial draft
2026-11-29 — Accepted
```
