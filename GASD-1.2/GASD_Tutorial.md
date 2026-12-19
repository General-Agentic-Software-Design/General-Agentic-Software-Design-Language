# Mastering GASD 1.2: The Official Guide

Welcome to **GASD 1.2 (General Agentic Software Design Language)**. This tutorial will take you from the basics of design-level abstraction to expert-level techniques for generating deterministic, production-ready code. GASD is the **Official Authoritative** technical standard for AI-human architectural collaboration.

---

## 1. What is GASD?

GASD is a **Design Bridge Language**. It sits between your upstream requirements — whether that's a formal **SRS** or **Agile User Stories** — and your Implementation (Code).

Instead of telling an AI agent what you *want* in natural language (which leads to "Agent Drift" and inconsistent code), you use GASD to define the **constraints and decisions** that make the implementation inevitable.

It supports two distinct engineering workflows:

1. **AI-Driven**: An agent drafts the design from your requirements, which you then review and refine.
2. **Human-Driven**: You write the design first to "contract" the agent to write the implementation for you.

### 1.1 Agile & User Story Coexistence

For GASD to coexist with user-story driven development (Agile), it must not replace user stories — it must sit downstream of them. With GASD, you insert a deterministic design bridge:

`Epic` → `User Stories` → `Acceptance Criteria` → `SRS` (optional formalization layer) → `GASD` (deterministic architecture spec) → `Transpiled Code`

- **SRS or User Stories define behavior.**
- **GASD removes architectural degrees of freedom.**

By strictly separating these concerns, GASD makes code generation:

- **Deterministic**: The same input always yields the same output.
- **Stable**: Changes to requirements don't break the architecture.
- **Reproducible**: Anyone can regenerate the codebase.
- **Testable**: Design decisions are explicit and verifiable.
- **Versionable**: Architecture is code.

> [!IMPORTANT]
> **GASD Rule #1**: If the agent has a choice, you haven't written enough GASD.
>
> **GASD Rule #2**: All design elements **MUST** align with the [Official Self-Definition](gasd-1.2.gasd).

---

## 2. The Core Syntax

### 2.1 Setting the Stage: `CONTEXT`, `TARGET`, and `TRACE`

Begin with `VERSION 1.2` to select this release. `CONTEXT` and `TARGET` describe the implementation environment. `TRACE` links the design to upstream artifacts such as requirements, user stories, or acceptance criteria.

```gasd
VERSION 1.2
CONTEXT: "Microservices Architecture / Kubernetes"
TARGET: "Rust 1.70+"

// SRS-driven
TRACE: "SRS-101", "SRS-115"

// Or User Story-driven
TRACE: "EPIC-007", "US-042", "AC-042-1"
```

### 2.2 Locking the Architecture: `DECISION`

Use `DECISION` blocks to eliminate variance in library choices or strategies.

```gasd
DECISION "State Management" @status("APPROVED") AS STATE_MANAGEMENT_REVIEW:
    CHOSEN: "Redux with Saga"
    RATIONALE: "Needed for complex side-effects in the dashboard"
    ALTERNATIVES: ["Redux with Thunk"]
    AFFECTS: [DashboardComponent, NotificationSystem]
```

### 2.3 The Data Contract: `TYPE`

GASD uses strict type contracts. Constraints such as `@format` and `@range` generate validation logic when the type is validated. Review metadata such as `@status` describes the design.

```gasd
TYPE User:
    id: UUID @auto_generate AS USER_ID
    email: String @format("email") AS USER_EMAIL_FORMAT @unique AS USER_EMAIL_UNIQUE
    age: Integer @range(18, 120) AS USER_AGE

TYPE HttpError:
    status: 404         // Literal Type: Must be exactly 404
    message: String
```

> [!NOTE]
> GASD supports **Literal Types** (like `404` or `"SUCCESS"`). Instead of specifying a broad shape (`Integer`), you can enforce that a variable must match an exact literal value. This bridges the gap to modern discriminated unions.

---

## 3. Designing Logic with `FLOW`

A `FLOW` is not "code"—it's a series of design-level steps. It uses high-level primitives that the transpiler understands.

```gasd
FLOW process_payment(amount, token):
    1. VALIDATE amount > 0
    2. ACHIEVE "Authorize with Stripe"
        ON_ERROR: THROW PaymentUnauthorizedException
    3. CREATE TransactionRecord:
        status: "AUTHORIZED"
        timestamp: @now
    4. PERSIST TransactionRecord via DB
    5. RETURN TransactionRecord.id
```

---

### 3.1 VALIDATE Binding: Mandatory `AS TYPE`

When a `FLOW` uses `VALIDATE`, it **MUST** include an explicit `AS TYPE.TypeName` binding to select the type's validation constraints. A review state alone creates no guard or missing-binding warning.

```gasd
// Simple: explicit binding required
FLOW validate_user(user: User) -> Result<User>:
    1. VALIDATE user AS TYPE.User
    2. RETURN user

// Multi-TYPE: each VALIDATE requires its own binding
FLOW validate_order_and_user(order: Order, user: User) -> Result<(Order, User)>:
    1. VALIDATE order AS TYPE.Order
    2. VALIDATE user AS TYPE.User
    3. RETURN (order, user)

// Transform: binding to the result TYPE
FLOW transform_and_validate(raw: RawInput) -> Result<ProcessedData>:
    1. ACHIEVE "Transform RawInput to ProcessedData"
    2. VALIDATE result AS TYPE.ProcessedData
    3. RETURN result
```

See §5.3 in the [Specification](GASD_Specification.md) for full details.

---

### 3.2 ACHIEVE with POSTCONDITION *(GASD 1.2 addition)*

In GASD 1.2, you must formally define the expected outcome of an `ACHIEVE` step using a `POSTCONDITION` expression. This makes the high-level goal verifiable.

```gasd
FLOW create_account(email: String):
    1. ACHIEVE "Register external billing customer"
        POSTCONDITION: result.customerId IS UUID
        ON_ERROR: THROW BillingException("Registration failed")
    2. RETURN result.customerId
```

You can chain multiple postconditions and set timeouts:

```gasd
    1. ACHIEVE "Sync database records"
        POSTCONDITION:
            result.syncedCount > 0
            result.errors == null
        TIMEOUT: 5000ms
```

---

### 3.3 Explicit Step Dependencies: `DEPENDS_ON` *(GASD 1.2 addition)*

In GASD 1.1, step execution order and dependencies were inferred. GASD 1.2 introduces the `DEPENDS_ON` clause to structure unambiguous, verifiable execution graphs. This is particularly important for concurrent or independent tasks.

```gasd
FLOW process_order(order: Order) -> Receipt:
    1. VALIDATE order AS TYPE.Order
    2. ACHIEVE "Check inventory"
        POSTCONDITION: result.available == true
    3. ACHIEVE "Reserve payment" DEPENDS_ON STEP 2
        POSTCONDITION: result.reserved == true
    4. ACHIEVE "Ship order" DEPENDS_ON STEP 2, STEP 3
        POSTCONDITION: result.shipped == true
    5. RETURN Receipt
```

### 3.4 Selecting the Startup Flow with `ENTRYPOINT`

For an executable, add `ENTRYPOINT: greet` after `CONTEXT` and `TARGET` to run the top-level `FLOW greet` in the same file. The directive uses the GASD flow name. Choose any signature and body the selected target can implement, and specify launch inputs or result handling when your design requires them. [Entry-point validation](GASD_Specification.md#31-executable-entry-point-entrypoint)

The Hello World design uses `ENTRYPOINT: greet`. Since Go's entry function is `main`, the generated launcher calls `greet` directly. [Hello World design](GASD_Specification.md#appendix-b-hello-world-example)

```go
package main

import "fmt"

func greet() {
	fmt.Println("Hello, World!")
}

func main() {
	greet()
}
```

Rename the flow to `main` and use `ENTRYPOINT: main` to emit the same body directly in Go's entry function.

```go
package main

import "fmt"

func main() {
	fmt.Println("Hello, World!")
}
```

An executable can omit the directive and use startup from its target or build configuration. If it declares one, that is the single `ENTRYPOINT` across all of its files, including imports and files in other namespaces. File-based targets such as Python and Node.js can also place startup code directly in the launch file. [Target examples](../GEPS/GEP-8%3A%20GASD%201.2%20-%20Target-Independent%20Executable%20Entry%20Point.md#hello-world-across-targets)

---

### 3.5 Review state and hash transformations

Suppose an HTTP client records the response code and a digest of the response body. An architect still needs to review the record design. Save this example as `response.gasd`.

```gasd
VERSION 1.2
CONTEXT: "Summarize a text response"
TARGET: "Go"
NAMESPACE: "example.responses"

TYPE ResponseSummary @status(s="REVIEW_REQUIRED") AS SUMMARY_REVIEW:
    status: Integer
    digest: String

FLOW summarize(code: Integer, body: String) -> ResponseSummary:
    1. CREATE ResponseSummary:
        status = code
        digest = TRANSFORM(body, @hash(algo="SHA256") AS BODY_HASH)
    2. RETURN result_of(step 1)

ASSUMPTION "The runtime provides the configured SHA-256 implementation":
    AFFECTS: [BODY_HASH]
    CONSEQUENCE: "The client cannot produce a response summary"
```

1. **Find the owner.** `SUMMARY_REVIEW` identifies the review state of `ResponseSummary`. A response code of `404` goes into the integer field `status`. Changing the review state has no effect on that code. You can spell the same annotation `@status("REVIEW_REQUIRED") AS SUMMARY_REVIEW`.
2. **Follow the value.** Step 1 hashes `body` once. The algorithm normalizes to `sha256`, so `@hash("sha256") AS BODY_HASH` is equivalent. The operand and result are both `String`. The result initializes `digest`. [`result_of(step 1)`](GASD_Specification.md#73-step-result-expressions--result_ofstep-n) returns the record that step 1 created. To return only the digest, change the flow's return type to `String` and return `result_of(step 1).digest`. Neither read repeats the operation.
3. **Connect the assumption.** Put the alias inside `TRANSFORM` and use it in `AFFECTS`. If two expressions select the same algorithm, give them separate aliases and list both if the assumption applies to both. An algorithm selector such as `@hash("sha256")` in `AFFECTS` works only for a single local match.
4. **Check an execution.** Configure the target to hash the complete UTF-8 input and return lowercase hexadecimal text. Before running the example, identify the requests to test and where to observe the input, call and assignment. An independent checker recomputes the digest and traces that invocation's output into the record. Keep captured values out of reports.

#### Reading the evidence

Suppose the plan calls for one request and one evaluation of `BODY_HASH`. Each row describes a separate run.

| What the checker observes | Outcome for `BODY_HASH` |
|---|---|
| One call receives the complete body. Its verified result reaches `digest`. | **Satisfied for this run** |
| A complete trace shows two calls for that one evaluation. | **Violated**, even if both return the same string |
| The harness receives two copies of the same trace. | **Unverified**. Exclude both copies. |
| The call succeeds, but the observation of the assignment is missing. | **Unverified** |
| The call fails and a fallback value is written to `digest`. | **Violated**. The flow must propagate the error and skip the write. |

For a randomized operation, check the captured output with its recorded parameters. A fresh invocation may produce a different valid string. The consumer must still receive the exact output of the original call. The review label `SUMMARY_REVIEW` needs only a structural check.

#### Migrating annotations

- Remove a bare `@status` from an ordinary data field. A required field uses a non-optional type. `"REQUIRED"` is invalid as a review state. If the author intended a review label, obtain the actual state and attach it to the reviewed element.
- For a stored digest, keep the field as data. Move a field-level `@hash` to the flow that actually computes it, using its real input and a file-unique alias. Never hash an existing digest just to satisfy validation.
- If a second operation also uses SHA-256, replace the ambiguous selector `AFFECTS: [@hash("sha256")]` with the intended aliases, such as `AFFECTS: [BODY_HASH, HEADER_HASH]` when both rely on the same implementation. An uncovered operation triggers `LINT-012`.

**Tool support.** GEP-11 parser support is pending. Running `gasd_parser --ast-sem --ast-output response.json response.gasd` with version 2.2.20 accepts this example and exports the transform result as `Any`. A passing parser check cannot establish GEP-11 conformance. A conforming export must preserve the `String` result and the exact annotation, operand and consumer links. [Hash rules](GASD_Specification.md#74-hash-transformations) · [Verification outcomes](GASD_Specification.md#148-status-and-hash-verification) · [GEP-11](../GEPS/GEP-11%3A%20Standard%20Annotation%20Semantics%20for%20STATUS%20and%20HASH.md)

---

## 4. Modular Design (Multi-File Support)

For large systems, you can split your design into multiple GASD files using `NAMESPACE` and `IMPORT`.

### Key Concepts

1. **`NAMESPACE`**: Defines a logical package for your types (prevents name collisions).
2. **`IMPORT`**: Brings external definitions into your current file.

### Example Structure

```text
project/
├── common/
│   └── types.gasd      (NAMESPACE: "common")
└── services/
    └── payment.gasd    (IMPORT "../common/types.gasd" AS Shared)
```

### 4.1 Defining Shared Types (`types.gasd`)

```gasd
NAMESPACE: "common"
TYPE Money:
    amount: Decimal
    currency: String
```

### 4.2 Importing and Using (`payment.gasd`)

```gasd
NAMESPACE: "payment"
IMPORT "../common/types.gasd" AS Shared

TYPE Transaction:
    id: UUID
    cost: Shared.Money  // <-- Using imported type
```

For a complete GASD 1.2 design, compare the [common types](../examples/gasd-1.2/multi-file/common_types.gasd) with their use in the [payment service](../examples/gasd-1.2/multi-file/payment_service.gasd).

### 4.3 Defining CONTRACTs at IMPORT Boundaries *(GASD 1.2 addition)*

When building large systems with GASD 1.2, you cannot just indiscriminately `IMPORT` another component without knowing its specific behavior. A `CONTRACT` explicitly models what you expect from that imported component.

```gasd
NAMESPACE: "orders"
IMPORT "../services/payment.gasd" AS Payment

CONTRACT Payment.chargeCard:
    INPUT: amount: Decimal, token: String
    OUTPUT: TransactionReceipt
    BEHAVIORS:
        CASE success:
            POSTCONDITION: result.status == "CLEARED"
        CASE declined:
            THROWS: CardDeclinedException
        CASE network_timeout:
            THROWS: GatewayTimeoutException
            AFTER: 5000ms
    IDEMPOTENT: true
    VERSION: "2.1.0"
```

The agent uses this contract to generate all necessary error handling, retries, and fallback logic in your `orders/` code, guaranteeing safety at the architectural boundary.

---

## 5. Designing for UX & Web Apps

GASD can support complex web application development with many UX elements.
However, it adheres to a strict philosophy:

- **It defines behavior, not pixels.**
- **It constrains logic, not layout.**
- **It drives state, not CSS.**

If architected correctly, your GASD file becomes a **deterministic behavioral backbone** for large-scale UX systems (React, Vue, Swift).

### Example: The "Behavioral Backbone"

Instead of describing a "Blue Button", describe the **Flow** that happens when a user attempts an action.

```gasd
// The UI is a function of this State
TYPE WizardState:
    step: Enum(IDENTITY, PAYMENT, SUCCESS)
    errors: List<String>

// The Logic determines valid transitions
FLOW next_clicked(current_state: WizardState, input: FormData):
    MATCH current_state.step:
        IDENTITY ->
            1. VALIDATE input.email
            2. IF valid -> TRANSITION to PAYMENT
            3. ELSE -> RETURN error "Invalid Email"
```

The agent generates the State Machine logic (Redux/Zustand), while the frontend team (or agent) builds the UI components to *render* that state.

See the [GASD 1.1 onboarding wizard](../examples/gasd-1.1/onboarding_wizard.gasd) for the original design.

---

## 6. Workflow A: AI-Driven Drafting (SRS or User Stories → GASD)

One of the most powerful features of GASD is its ability to serve as a handoff point between an AI agent and a human engineer. The upstream input can be a formal **SRS** or **Agile artifacts** (Epics, User Stories, Acceptance Criteria) — GASD is agnostic to which methodology you use.

### The Lifecycle

1. **Input**: You provide upstream artifacts to an AI agent — either an **SRS** or a set of **User Stories with Acceptance Criteria**.
2. **Generation**: The agent generates a `.gasd` file. It uses **`TRACE`** to link components back to the source artifacts and **`@agent_note`** to explain its architectural choices.
3. **Review the design.** Choose at most one state per element. Use `DRAFT` for work in progress, `REVIEW_REQUIRED` when awaiting review, `APPROVED` for a design marked approved and `OFFICIAL` for a published reference definition. Preserve the alias when you change the state. Omission leaves the state unspecified. Children and imports never inherit it.
4. **Record the decision.** Use `APPROVE` to record the reviewer, date and decision (`APPROVED` or `REJECTED`). A lifecycle label alone cannot establish who reviewed the design or authorize generation. See [§10](GASD_Specification.md#lifecycle--status).

To flag just one step for review, place its annotation before the postcondition. In this example the label belongs to step 1. The postcondition checks the returned value independently.

```gasd
VERSION 1.2
CONTEXT: "Review the design of a receipt lookup"
TARGET: "Go"
NAMESPACE: "example.receipts"

FLOW lookup_receipt(order_id: String) -> String:
    1. ACHIEVE "Look up the receipt ID for the order":
        @status("REVIEW_REQUIRED") AS LOOKUP_REVIEW
        POSTCONDITION:
            result IS String
    2. RETURN result_of(step 1)
```

Adding another `@status` to the step header would give the same step two states, even if the aliases differed. The label creates no obligation to return `"REVIEW_REQUIRED"`.

### Example: Agent-Generated Draft (from SRS)

```gasd
TRACE: "SRS-402 (Payment Gateway)"

COMPONENT StripeAdapter @status("REVIEW_REQUIRED") AS SRS_ADAPTER_REVIEW:
    @agent_note("Selected Stripe due to SRS mention of credit card support") AS SRS_ADAPTER_NOTE
    INTERFACE:
        process(payment: Payment) -> Result<Void>
```

### Example: Agent-Generated Draft (from User Story)

```gasd
TRACE: "US-042 (As a customer, I want to pay by credit card)"
TRACE: "AC-042-1 (System must support Visa and Mastercard)"

COMPONENT StripeAdapter @status("REVIEW_REQUIRED") AS STORY_ADAPTER_REVIEW:
    @agent_note("Selected Stripe because AC-042-1 requires Visa/Mastercard support") AS STORY_ADAPTER_NOTE
    @trace("AC-042-1") AS CARD_SUPPORT_TRACE
    INTERFACE:
        process(payment: Payment) -> Result<Void>
```

> [!TIP]
> **Expert Workflow**: Use the agent to do the "heavy lifting" of mapping requirements or stories to components, then use your expertise to "lock down" the critical architectural decisions that an agent might miss.

---

## 7. Workflow B: Human-Driven Specification (Writing GASD First)

Sometimes you already know exactly how the system should be built. In this mode, you write GASD to "contract" the agent to do the coding for you.

### Why write GASD first?

- **Speed**: It's faster to write a `FLOW` than to write 500 lines of boilerplate C++ or Java.
- **Portability**: Write the design once, generate it in Rust today and Go tomorrow.
- **Enforcement**: You define the `DECISION` (e.g., "Use Redis for caching") and the agent *must* follow it.

### Workflow

1. **Define Intent**: You write types, components, and flows in GASD.
2. **Set Constraints**: You add `@range`, `@format`, and `INVARIANT` rules.
3. **Agent Generates**: The agent implements the "how" while respecting your "what".

---

## 8. Hands-on Tutorial: Building a "Notification Service"

Let's design a service that sends alerts to users, fulfilling **SRS-102 (User Notifications)**.

### Step 1: Context and Tracing

Start by setting up the file.

```gasd
VERSION 1.2
CONTEXT: "User Messaging Service"
TARGET: "TypeScript"
TRACE: "SRS-102"
```

### Step 2: Define the Types

Define the data contract for an alert.

```gasd
TYPE AlertRequest:
    user_id: UUID
    message: String @max_length(280) AS ALERT_MESSAGE_LIMIT
    priority: Enum(LOW, MEDIUM, HIGH)
```

### Step 3: Define the Component

Architect the service as an Observer pattern.

```gasd
COMPONENT NotificationService @status("APPROVED") AS NOTIFICATION_REVIEW:
    PATTERN: "Observer"
    DEPENDENCIES: [EmailProvider, PushNotificationProvider]
    INTERFACE:
        send_alert(request: AlertRequest) -> Result<Void>
```

### Step 4: Define the Flow with Strategic Precision

Describe the logic in deterministic steps.

```gasd
FLOW send_alert(request):
    MATCH request.priority:
        HIGH -> ACHIEVE "Send Push" AND "Send Email" @async AS ALERT_ASYNC
        MEDIUM -> ACHIEVE "Send Push": priority_score = (request.score + 1) * 2
        LOW -> ACHIEVE "Log to Buffer"
    RETURN Result.success
```

### 8.5 Adding GASD 1.2 Constructs: Verification and Rigor

Now add the notification service's assumptions, delivery requirements and provider contract. The declarations describe what a verifier should check. A delivery claim also needs evidence from each enforcement point.

```gasd
VERSION 1.2
CONTEXT: "User Messaging Service"
TARGET: "TypeScript"

// 1. Declare explicit assumptions about the environment
ASSUMPTION "Push Notification Provider has 99.9% uptime":
    AFFECTS: [NotificationService.send_alert]
    CONSEQUENCE: "Alerts may be dropped if provider is down"

// 2. Enforcement points are send_alert, both provider callbacks and the delivery audit table.
INVARIANT GLOBAL: "High priority alerts must never be silently dropped"

// 3. Define a CONTRACT for our external dependency
IMPORT "providers/email.gasd" AS EmailProvider

CONTRACT EmailProvider.send:
    INPUT: to: String, body: String
    OUTPUT: Void
    BEHAVIORS:
        CASE sent:
            POSTCONDITION: result == void
        CASE rate_limited:
            THROWS: RateLimitException
            AFTER: retry(3)

// 4. Update the FLOW with new 1.2 primitives
FLOW send_alert(request) -> Result<Void>:
    1. VALIDATE request AS TYPE.AlertRequest
    
    // Use POSTCONDITION and DEPENDS_ON to formally structure the achievement
    2. ACHIEVE "Format message body"
        POSTCONDITION: result.body IS String
        
    MATCH request.priority:
        HIGH -> 
            3. ACHIEVE "Send Push" DEPENDS_ON STEP 2
                POSTCONDITION: result.delivered == true
                TIMEOUT: 1000ms
            
            4. ACHIEVE "Send Email" DEPENDS_ON STEP 2
                POSTCONDITION: result.delivered == true
        
        MEDIUM ->
            5. ACHIEVE "Send Push" DEPENDS_ON STEP 2
                POSTCONDITION: result.delivered == true
        
        // Use the AS obligation identifier for traceability
        LOW -> 
            6. ACHIEVE "Log to Buffer" AS LOGGING_OBLIGATION
                POSTCONDITION: result == void
                
    RETURN Result.success
```

By adding these constructs:

- **`VERSION 1.2`** enables the verification rules described below.
- **`ASSUMPTION`** makes our external reliance explicit for ops teams.
- **`CONTRACT`** formally models the errors our code must handle from `EmailProvider`.
- **`POSTCONDITION`** makes every `ACHIEVE` decidable to an analyzer.
- **`DEPENDS_ON`** guarantees the execution graph structure.
- **`AS` identifiers** create stable tracking for quality metrics.

---

## 9. Comprehensive GASD Examples

Start with the [GASD 1.2 examples](../examples/gasd-1.2). Compare the [prose invariant in the transfer service](../examples/gasd-1.2/secure_financial_transfer.gasd#L32) with the [structured balance check](#1221-checking-observed-balances). The examples below use the earlier GASD 1.1 syntax.

### 9.1 Basic Foundations

1. **Hello World**: [hello_world.gasd](../examples/gasd-1.1/hello_world.gasd) - Minimal valid GASD file.
2. **Binary Search**: [binary_search.gasd](../examples/gasd-1.1/binary_search.gasd) - Pure algorithmic logic with constraints.
3. **Discount Calculation**: [discount_calculation.gasd](../examples/gasd-1.1/discount_calculation.gasd) - Simple business logic branching.

### 9.2 Service Design Patterns

1. **User Registration**: [user_registration.gasd](../examples/gasd-1.1/multi_doc_dep/user_registration.gasd) - CRUD service with validation.
2. **E-commerce Checkout**: [ecommerce_checkout.gasd](../examples/gasd-1.1/ecommerce_checkout.gasd) - Dependency injection and persistence.
3. **User Management System**: [user_management.gasd](../examples/gasd-1.1/multi_doc_dep/user_management.gasd) - Full microservice with global architectural rules.

### 9.3 Advanced Distributed Systems

1. **Distributed SAGA Transaction**: [saga_transaction.gasd](../examples/gasd-1.1/saga_transaction.gasd) - Handling distributed failure with compensation.
2. **Raft Consensus (Lite)**: [raft_consensus.gasd](../examples/gasd-1.1/raft_consensus.gasd) - Strict state machine implementation.
3. **Autonomous Drone Navigation**: [drone_navigation.gasd](../examples/gasd-1.1/drone_navigation.gasd) - Human-in-the-Loop safety systems.

---

## 10. Engineering Best Practices

### 💡 Practice 1: Favor Constraints over Logic

Instead of writing complex loops in `FLOW`, use `@annotations` or `STRATEGY`. Let the transpiler handle the implementation details of the loop while you define the *rules*.

### 💡 Practice 2: The "Determinism Test"

Ask yourself: "If I give this GASD file to two different AI agents, will they make different choices?" If yes, add a `DECISION` or a `CONSTRAINT` to lock it down.

### 💡 Practice 3: Cross-Language Thinking

GASD types are abstract. `List<T>` might be `ArrayList` in Java and `Vec` in Rust. Trust the `TARGET` directive to handle the mapping.

---

## 11. Expert Tips

### 🚀 Tip 1: Strategic Algorithmic Precision

When the *way* something is calculated matters, use `STRATEGY`.

```gasd
STRATEGY tax_calculation:
    ALGORITHM: "Bracket-based progressive tax"
    PRECISION: "Decimal (18, 8)"
    COMPLEXITY: O(n) where n is number of brackets
```

### 🚀 Tip 2: Human-in-the-Loop

Use `QUESTION` to pause the generation if a design choice is ambiguous.

```gasd
QUESTION: "Should we use a cache-aside or write-through pattern for the session store?"
    BLOCKING: true
```

### 🚀 Tip 3: The AI-Readable Ground Truth

The machine-readable self-definition provides the metamodel for GASD 1.2. [Official self-definition](gasd-1.2.gasd)

---

## 12. Formal Verification Support (GASD 1.2)

GASD 1.2 lets you declare what the environment must provide, where a rule applies and which observations would demonstrate a violation. A validator checks the design. A runtime verifier checks the evidence from a run.

### 12.1 Explicit Assumptions

Environmental dependencies (like databases or third-party uptime) must be declared openly using `ASSUMPTION`.

```gasd
ASSUMPTION "Payment gateway responds within 3000ms":
    AFFECTS: [PaymentService.createCustomer]
    CONSEQUENCE: "Timeout behavior undefined if violated"
```

### 12.2 Scoped Invariants

Choose `LOCAL` for a rule inside one component and `GLOBAL` for a system-wide rule. Every `GLOBAL` declaration needs a comment naming all enforcement points, including database constraints and administrative paths where applicable.

```gasd
// Component-scoped: verified within this component's boundary
INVARIANT LOCAL: "Account balance must never be negative"

// Enforcement points are registration, profile edits, admin imports and the database unique index.
INVARIANT GLOBAL: "User email must be unique in the system at all times"
```

These prose declarations remain valid. A verifier needs a way to check the text, such as an existing observer. To specify a check directly, add both blocks below.

#### 12.2.1 Checking observed balances

Suppose you want to check account balances after each withdrawal in a test run. The first rule above says “never.” A finite test can establish what happened at the observations it covers. Give the check a description that makes that limit clear.

```gasd
VERSION 1.2
CONTEXT: "Account balances after withdrawals"
TARGET: "Ledger service"
NAMESPACE: "example.ledger"

TYPE BalanceSnapshot:
    balance_cents: Integer
    currency: String

INVARIANT LOCAL: "Each observed withdrawal leaves a nonnegative balance in the requested currency"
    OBSERVE:
        requested_currency: String
        after: BalanceSnapshot
    VERIFY:
        after.balance_cents >= 0
        after.currency == requested_currency
```

1. **Plan the cases.** Before running the service, list the withdrawal IDs and requested currencies from your test fixtures. Use a different case ID for each withdrawal. If you build this list from the responses, a missing response disappears from the check.
2. **Collect the evidence.** Supply `requested_currency` from the fixture. Have an independent observer read `after` from the ledger after the same withdrawal. Associate each capture with its run, case and source. A zero balance is valid data. A missing balance leaves the whole case incomplete.
3. **Read the result.** Both comparisons must hold. Try the following runs with two planned withdrawals, A and B, both in USD.

| A after withdrawal | B after withdrawal | Outcome | Reason |
|---|---|---|---|
| 500 USD | 0 USD | Satisfied for this run | Both complete snapshots pass. |
| 500 USD | 0 EUR | Violated | The second currency differs from the request. |
| 500 USD | Missing | Unverified | The verifier cannot check B. |
| −1 USD | Missing | Violated | A is a counterexample. The verifier also reports the gap for B. |
| −1 with currency missing | 0 USD | Unverified | A is incomplete, so neither comparison for A can be evaluated. |

Use a separate comparison on each line. You can compare two paths or a path and a literal of the same type. Only integers support ordering. An expression such as `after.balance_cents >= "0"` fails validation because the quoted value is a string. For a global check, plan evidence for every enforcement point and correlate observations from the same case.

**Tool support.** Save this example as `balance.gasd` and run `gasd_parser --ast-sem --ast-output balance.json balance.gasd` with version 2.2.20. The invariant's `verification` object contains two `observations` and two `predicates`. Runtime verification still requires the planned captures. POX 1.2.14 reports a missing observer when run directly on this export. See the [full rules in §9.3](GASD_Specification.md#93-structured-invariant-verification).

### 12.3 Obligation Identifiers (`AS`)

GASD 1.2 requires an unquoted `AS` identifier on **every annotation**, including the [modifier inside `TRANSFORM`](#35-review-state-and-hash-transformations). Match `[A-Z][A-Z0-9_]*` and choose a unique alias across the entire file. A step alias cannot name an inner annotation. A missing alias triggers `LINT-011` and a collision triggers `LINT-010`.

```gasd
TYPE RequestData:
    password: String
        @min_length(8) AS PASSWORD_MIN
        @constraint("must contain uppercase") AS PASSWORD_COMPLEXITY
```

### 12.4 External Model Integration (`MODEL`)

Some architectural properties (like distributed saga compensation or eventual consistency) cannot be verified by analyzing a single service's code locally. GASD 1.2 introduces the `MODEL` block to integrate with external formal provers like TLA+ or Alloy.

```gasd
MODEL "Payment Saga Correctness":
    TYPE: TLA+
    FILE: "models/payment_saga.tla"
    VERIFIES:
        INVARIANT GLOBAL: "Payment and user creation are atomic"
    ASSUMPTIONS:
        "Network partitions resolve within retry budget"
```

Inside `VERIFIES`, include only the invariant header. Put `OBSERVE` and `VERIFY` on the top-level declaration. For a structured invariant, the scope and description must identify one declaration in the same document. The model check and the check on captured evidence have separate outcomes.

---

## 13. Operational & Infrastructure Design

Real-world engineering requires more than just business logic. GASD allows you to codify infrastructure, security, and maintenance concerns so the generated system is "production-ready" by design.

### 13.1 Infrastructure & Deployment Strategy

Use `CONTEXT` and `DECISION` to lock down how the system is hosted and deployed.

```gasd
CONTEXT: "AWS / EKS / Terraform"

DECISION "Deployment Strategy":
    CHOSEN: "Blue-Green Deployment"
    RATIONALE: "Zero-downtime requirements for the checkout service"
    AFFECTS: [CheckoutService]
```

### 13.2 Security Boundaries

Use annotations to enforce security at the design level. This ensures the agent implements proper middleware and encryption.

```gasd
TYPE UserSecret @sensitive:  // Never logged or exposed in API
    api_key: String @mask

FLOW delete_resource(id):
    @authorized("ROLE_ADMIN")
    1. ACHIEVE "Delete from DB"
```

### 13.3 Error Handling & Resilience

Beyond simple `THROW`, use systemic directives to handle failure at scale. The `@error_strategy` annotation defines the overall approach for a flow (e.g., "Fail-Fast" vs "Exception-based").

```gasd
FLOW external_api_call():
    @error_strategy("Fail-Fast")
    @retry(3)
    @circuit_breaker
    @timeout(500)
    1. ACHIEVE "Call Remote Service"
        ON_ERROR @type("NetworkError"):
            LOG "Remote service unreachable" @severity("CRITICAL")
            RETURN Result.failure
```

### 13.4 Logging & Monitoring

Codify what needs to be tracked for DevOps visibility.

```gasd
FLOW process_order(order):
    1. LOG "Starting order process" @trace_id(order.id)
    2. ACHIEVE "Payment"
    3. UPDATE Metric "orders_processed" @increment
```

---

## 14. Next Steps

1. Explore the [GASD Specification](GASD_Specification.md) for a full keyword list.
2. Try generating code from your first GASD file!
3. Review the [GASD 1.1 operational concerns example](../examples/gasd-1.1/operational_concerns.gasd) for production design patterns.
