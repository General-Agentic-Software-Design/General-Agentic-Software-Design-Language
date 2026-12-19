# GASD 1.2 — Official Authoritative General Agentic Software Design Language

GASD is a **Design Bridge Language** that connects upstream Requirements (SRS) to downstream Implementation (Code).

## Core Concept: The Deterministic Bridge

GASD does not contain requirements, and it does not contain implementation code. It captures **Design Decisions** and **Implementation Constraints** so that an AI agent produces **identical code every time**.

### Integration with Agile

For GASD to coexist with user-story driven development (Agile), it must not replace user stories — it must sit downstream of them. With GASD, you insert a deterministic design bridge:

`Epic` → `User Stories` → `Acceptance Criteria` → `SRS` (optional formalization layer) → `GASD` (deterministic architecture spec) → `Transpiled Code`

It supports two collaboration paths:

1. **Agent-First**: Agent drafts GASD from an SRS → Human reviews/modifies.
2. **Human-First**: Human specifies the design in GASD → Agent implements the code.

```mermaid
graph TD
    SRS[SRS: Requirements] --"1. Agent Drafts"--> GASD(GASD: Design Bridge)
    Human[Human Architect] --"2. Human Specifies"--> GASD
    GASD --"Transpilation"--> Code[Deterministic Output]
```

Standard natural language allows for "Agent Drift" — where the AI makes different implementation choices each time. GASD eliminates this through a strict constraint system, providing an unambiguous bridge for AI-human collaboration.

- **Lock down Architecture**: Use `DECISION` blocks to choose libraries, strategies, and patterns.
- **Lock down Data**: Use `TYPE` contracts with `@annotations` for validation and formatting.
- **Lock down Logic**: Use `FLOW` and `STRATEGY` with `@error_strategy` to define the steps and algorithms without writing raw code.
- **Strict Compliance**: Fully RFC 2119 compliant (MUST, SHALL, SHOULD) for both human specifications and AI interpretations.

## Documentation

- The formal grammar and conformance rules are in the [specification](GASD_Specification.md).
- The [machine-readable metamodel](gasd-1.2.gasd) defines directives, executable validation, typed invariant checks, review metadata, hash transformations, verification outcomes and code generation.
- Learn the language with the [tutorial](GASD_Tutorial.md).
- Browse the [GASD 1.2 examples](../examples/gasd-1.2), including the [user management service](../examples/gasd-1.2/user_management_v1_2.gasd) and the [multi-file order workflow](../examples/gasd-1.2/multi-file).
- Read the rationale for the Design Bridge in the [Design Principles](../Design_Principles.md).

## Getting Started

1. Draft a design from your user stories or software requirements specification. Begin the file with `VERSION 1.2` and set a `TARGET` for implementation. Use `ENTRYPOINT` to designate a startup flow when the GASD design defines one. [Hello World example](GASD_Specification.md#appendix-b-hello-world-example)
2. Review the design decisions, validate the interface contracts, and identify evidence for the expected outcomes.
3. Provide the reviewed design to your implementation agent or transpiler.

---

## Changelog

### Version 1.2

- **Formal semantics, contract modeling, and verification.** Adds the `VERSION` directive, `POSTCONDITION` for `ACHIEVE`, `CONTRACT` blocks at `IMPORT` boundaries, `DEPENDS_ON` step mappings, scoped `INVARIANT`s, environmental `ASSUMPTION`s, `MODEL` references for TLA+ and Alloy, and `AS` obligation identifiers for annotations. It defines 12 lint rules and describes annotation semantics in terms of structural predicates, runtime contracts, and environmental dependencies. [GEP-6](../GEPS/GEP-6%3A%20GASD%201.2%20%E2%80%94%20Formal%20Semantics%2C%20Contract%20Modeling%2C%20and%20Verification%20Support.md)
- **Contract validation and case guards.** Contracts must match the interface signature and declare at least one behavior case. Each case must specify a `POSTCONDITION` or `THROWS`, and `LINT-007` flags missing cases or outcomes. Optional `WHEN` guards determine which cases apply to the supplied inputs. A verifier checks the observed outcome against eligible cases and reports it as unverified when a case could match but evidence is missing. [GEP-7](../GEPS/GEP-7%3A%20GASD%201.2%20Contract%20Validation%20and%20Case%20Guards.md) · [Contract rules and guarded example](GASD_Specification.md#61-contract-modeling--contract-gasd-12-addition)
- **Executable entry points.** `ENTRYPOINT` optionally selects a local `FLOW` for startup. A combined executable can contain zero or one declaration across its source files and namespaces. Generators emit the flow directly in a compatible matching entry function or use a launcher to call it. [Specification](GASD_Specification.md#31-executable-entry-point-entrypoint) · [Tutorial](GASD_Tutorial.md#34-selecting-the-startup-flow-with-entrypoint) · [GEP-8](../GEPS/GEP-8%3A%20GASD%201.2%20-%20Target-Independent%20Executable%20Entry%20Point.md)
- **Step result expressions.** `result_of(step N)` reads the result of a unique numbered step in the same flow. The result must be available on the active path. A field selection such as `result_of(step 1).digest` keeps the producer and the field's declared type. [Specification](GASD_Specification.md#73-step-result-expressions--result_ofstep-n) · [Tutorial](GASD_Tutorial.md#35-review-state-and-hash-transformations) · [GEP-9](../GEPS/GEP-9%3A%20GASD%201.2%20Step%20Result%20Expressions.md)
- **Structured invariant verification.** A `LOCAL` or `GLOBAL` invariant can declare typed inputs in `OBSERVE` and comparisons in `VERIFY`. A complete counterexample violates the check. Missing evidence leaves it unverified unless another valid case demonstrates a violation. Satisfaction covers only the planned cases in that run. Existing prose declarations remain valid. [Specification](GASD_Specification.md#93-structured-invariant-verification) · [Tutorial](GASD_Tutorial.md#1221-checking-observed-balances) · [GEP-10](../GEPS/GEP-10%3A%20Structured%20Invariant%20Verification.md)
- **Standard annotation semantics.** [`@status`](GASD_Specification.md#lifecycle--status) records an optional, non-inherited review state. [`@hash`](GASD_Specification.md#74-hash-transformations) is the sole modifier of a `String` to `String` transformation inside `TRANSFORM`. Its alias connects the operation to an implementation assumption. Verification traces the result to its consumer. [Verification rules](GASD_Specification.md#148-status-and-hash-verification) · [Worked example](GASD_Tutorial.md#35-review-state-and-hash-transformations) · [Migration](GASD_Tutorial.md#migrating-annotations) · [GEP-11](../GEPS/GEP-11%3A%20Standard%20Annotation%20Semantics%20for%20STATUS%20and%20HASH.md)

The bundled inventory service shows success and failure cases for `release_stock`, including the observable effect of a repeated release. [Inventory service example](../examples/gasd-1.2/multi-file/inventory_service.gasd)

**Parser compatibility.** Run `gasd_parser --ast-sem GASD-1.2/gasd-1.2.gasd` from the repository root to validate the metamodel. Version 2.2.20 passes this check. Support for individual language features varies.

- **GEP-10.** Version 2.2.20 validates `OBSERVE` and `VERIFY` and preserves the typed observations and comparisons in the semantic AST. [Balance example](GASD_Tutorial.md#1221-checking-observed-balances)
- **GEP-11.** The language specification includes GEP-11. Parser support is pending. Version 2.2.20 accepts some invalid review states and field-level hash annotations. It exports the [response example](GASD_Tutorial.md#35-review-state-and-hash-transformations) with an `Any` hash result. POX 1.2.14 rejects that initializer. [Reproduction steps](../GEPS/GEP-11%3A%20Standard%20Annotation%20Semantics%20for%20STATUS%20and%20HASH.md#reference-implementation-optional)

GEP-7 records that `gasd_parser` 2.1.6 accepted guarded contracts while omitting `WHEN` guards from the AST. The proposal lists guard preservation, stricter static validation, and runtime call checks as follow-up work.

### Version 1.1.0

- **Literal Types** (via GEP-2): Specify that a field must match an exact string or number, enabling discriminant fields, strict state transitions, and constant values. See the [Tutorial](../GASD-1.1/GASD_Tutorial.md) and [Specification](../GASD-1.1/GASD_Specification.md) for details.
- **Formalized Flow Keywords** (via GEP-3): Explicitly defines `TRANSFORM`, `ON_ERROR`, `THROW`, `UPDATE`, and `APPLY` to support deterministic mutations and error handling. See the [Specification](../GASD-1.1/GASD_Specification.md#flow-keywords) for details.
- **Grammar Flexibility, Pattern Matching, and Resources** (via GEP-4): Expands identifier syntax for requirements traceability (e.g., `#AC-1`), allows permissive math expressions in actions, enhances `MATCH` with `CONTAINS` and OR patterns, and formalizes the `RESOURCES` definition block.
- **Mandatory Explicit VALIDATE AS TYPE Binding** (via GEP-5): Requires `VALIDATE expr AS TYPE.TypeName` on every validation step, establishing explicit TYPE→FLOW binding for deterministic annotation enforcement. See the [Specification](../GASD-1.1/GASD_Specification.md#53-annotation-enforcement-via-validate-binding) for details.

---
