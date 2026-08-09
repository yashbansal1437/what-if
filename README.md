# What-If

> **Break your backend before production does.**

What-If is an adversarial backend failure-verification skill for coding agents.

Instead of performing another generic code review, What-If asks:

> **What realistic sequence of events could make this backend violate an important invariant — and can we prove it from the code?**

It scans a backend codebase, reconstructs critical execution paths and invariants, generates bounded production failure scenarios, challenges those scenarios against existing protections, and turns credible failures into reproducible tests and practical guardrails.

## Why What-If?

Most coding agents are optimized for making code work.

Production systems fail because of what happens **after** the happy path:

- a client retries after a timeout
- two workers process the same job
- a database commit succeeds but an external call fails
- a webhook arrives twice
- old application code runs against a new schema
- stale cache survives a state change
- authorization is correct in one path but missing in another
- a rollback leaves workers on mixed versions
- a failure occurs silently and nobody notices

What-If focuses on these failure sequences.

## What It Does

```text
Codebase
   ↓
System Model
   ↓
Critical Invariants
   ↓
Bounded Failure Scenarios
   ↓
Code-Path Tracing
   ↓
Adversarial Verification
   ↓
Risk Assessment
   ↓
Proof / Test
   ↓
Minimal Fix + Guardrail
```

### Core capabilities

- **Architecture understanding** — APIs, services, databases, caches, queues, workers, external dependencies, auth boundaries and state transitions.
- **Invariant discovery** — identifies rules the system must preserve.
- **Failure-sequence analysis** — retries, concurrency, partial success, duplicate events, stale state, dependency failures, deployments and security boundaries.
- **Evidence tracing** — serious findings must map to actual files, functions, constraints, tests or configuration.
- **Self-verification** — actively searches for locks, transactions, uniqueness constraints, idempotency, authorization, deduplication and other mitigations.
- **Risk assessment** — Severity, Blast Radius, Likelihood, Confidence, Priority, Detectability and Recoverability.
- **Proof generation** — reproduction steps and targeted unit, integration, concurrency or failure-injection tests.
- **Observability analysis** — determines whether important failures would actually be detected and diagnosed.
- **Minimal guardrails** — recommends the smallest practical fix instead of automatically proposing architectural rewrites.
- **PR-first analysis** — focuses on failure modes introduced or worsened by a code change.

## Example

Instead of:

> “You should consider adding idempotency to the payment API.”

What-If should produce something closer to:

```text
P0 — Duplicate payment after ambiguous provider response

Verdict: CONFIRMED

Trigger:
The payment provider accepts the charge but the response is lost.

Failure sequence:
1. Provider charges the customer.
2. Backend does not persist successful payment state.
3. Client retries the same operation.
4. Backend sends another charge request.

Invariant:
One logical payment must produce at most one charge.

Evidence:
- payments/service.py:61-84
- no persisted idempotency identity
- no uniqueness constraint protecting the operation

Proof:
Replay the same payment identity after forcing an ambiguous provider response.

Guardrail:
Persist an idempotency record and enforce uniqueness at the database boundary.

Regression:
Add an integration test asserting one logical payment produces one provider charge.
```

## Trust Model

What-If is deliberately conservative.

### It must not:

- invent runtime topology
- treat generic best practices as findings
- report a scenario without a relevant code path
- inflate confidence because a scenario sounds plausible
- ignore existing protections
- produce dozens of low-value warnings
- use fake numerical precision

### Its core rules are:

> **No evidence → no strong claim.**

> **No traceable path → no Confirmed verdict.**

> **No mitigation check → no high-confidence finding.**

> **Unknown is better than invented certainty.**

## Initial Scope

The first implementation is intentionally focused on:

- Python
- FastAPI / Django / Flask
- PostgreSQL
- Redis
- Celery or comparable workers
- HTTP APIs
- webhooks
- background jobs
- transactional business workflows

The goal is to become **deeply useful for a narrow backend stack** before expanding to other ecosystems.

## Analysis Modes

| Mode | Purpose |
|---|---|
| `quick` | Analyze a PR or changed files for high-confidence new risks |
| `deep` | Analyze the full repository |
| `critical` | Attack payments, auth, tenant isolation and data integrity |
| `concurrency` | Focus on races, transactions, locks and idempotency |
| `deploy` | Analyze migrations, rollbacks, version skew and rollout safety |
| `observability` | Analyze detection, diagnosis, logs, metrics and alerts |

## Output

A good run should produce **few, high-value findings**, not a wall of AI-generated concerns.

Each serious finding contains:

- Trigger
- Invariant
- Failure sequence
- Evidence
- Verdict
- Risk profile
- Reproduction / proof
- Suggested test
- Minimal fix
- Observability impact

## What-If vs Code Review

Traditional review asks:

> “Does this code look correct?”

What-If asks:

> **“What realistic sequence of events breaks the assumptions this code relies on?”**

It is not intended to replace tests, static analysis, security scanners, observability or human review.

It complements them by focusing on **production failure paths and invariant violations**.

## Status

Early-stage / experimental.

The most important goal is not maximizing the number of scenarios found. It is maximizing the ratio of:

**verified, actionable failures / total findings**

## License

Add your preferred license here.
