# Sensitive integration harness proposal

Status: proposed architecture. This document does not describe implemented behavior.

## Goal

Give agents and bots a predictable, auditable way to inspect and change systems that
handle money or sensitive data. The harness owns execution boundaries and evidence
collection. It does not make business authorization decisions on behalf of the product.

## Operating model

```text
task + project adapter
        |
        v
planner -> scoped plan -> human approval (existing Maverick checkpoint)
        |
        v
isolated worktree / least-privilege tools -> implementation -> tests and reviews
        |                                      |
        +---------------- run events ----------+
                                               v
                                      observer (read-only)
                                               |
                                               v
                                      evidence-backed report
```

Keep the existing project-agnostic workflow and language packs. Add a reusable
`sensitive_systems` capability and shared principles; consuming repositories declare
their data classes, money invariants, allowed test environments, and commands in their
project adapter. Do not put organization-specific facts or credentials in Maverick.

## Execution contract

- Every run has a unique `run_id`, task scope, repository and revision, actor, start/end
  times, cancellation signal, deadline, and bounded resource budget.
- Tools are allowlisted per phase. Read-only inspection is the default. A write tool is
  unavailable unless the approved plan names its target and effect. Production access,
  payments, refunds, transfers, credential rotation, deploys, and destructive commands
  are denied by default.
- Each task uses its own worktree and branch. No detached background work: children
  inherit cancellation and have explicit timeout, output limit, and shutdown handling.
- Secrets are injected only into the process that needs them, never copied into prompts,
  fixtures, diffs, telemetry, or logs. Prefer short-lived, scoped credentials and test
  accounts. Redact sensitive fields before persistence.
- A proposed action is checked against the plan and tool policy immediately before
  dispatch. Human approval is required for consequential external effects. Approval is
  specific to the action and target, not a blanket grant.

## Integration contract

Represent each external system as a versioned adapter manifest containing:

- owned capabilities and explicitly denied operations;
- authentication mode and secret references, never secret values;
- request/response schemas, data classification, and fields safe to log;
- timeout, rate limit, retry classification, idempotency support, and circuit-breaker
  behavior;
- test/sandbox endpoint and deterministic fixtures;
- business invariants and reconciliation checks owned by the consuming project.

Writes require an idempotency key when the provider supports one. Retry only when the
operation is known safe or the same provider idempotency key is reused. Never blindly
retry a charge, refund, payout, transfer, or other money movement after an ambiguous
timeout. Mark it `outcome_unknown`, reconcile against the provider, and require review
before another attempt. Use a saga or explicit compensating action for multi-system
changes; compensation is not assumed to erase an external effect.

## Financial safety invariants

The project adapter declares relevant invariants; the harness requires their tests for
the affected change. Typical examples:

- amount is represented in integer minor units or a decimal type with an explicit scale;
  currency is mandatory and conversions name the rate source and timestamp;
- account, tenant, customer, and payment-object identifiers are scoped and cross-checked;
- state transitions are explicit; terminal or settled states cannot silently regress;
- duplicate delivery cannot apply a money movement twice;
- ledger entries balance and are immutable; corrections are new entries;
- webhook authenticity and event age are checked before processing;
- ambiguous outcomes are reconciled, never guessed.

The harness can enforce presence of declared checks and collect their results. It cannot
invent product-specific accounting rules.

## Event and evidence model

Emit structured, versioned facts such as `RunStarted`, `ToolCallCompleted`,
`InvariantCheckFailed`, `TestSuiteCompleted`, `ReviewFindingRaised`, and `RunFinished`.
Events are immutable and include `event_id`, `event_type`, schema version, UTC timestamp,
`run_id`, repository revision, and correlation/causation IDs. Payloads contain only
necessary identifiers and redacted summaries, never credentials or full payment data.

Persist evidence with provenance: command/tool, exit status, bounded output or artifact
reference, timestamp, and revision. Hash artifacts where integrity matters. Preserve
failure evidence and link it to findings; do not treat model-generated summaries as
source evidence. Event publication should use a durable queue/outbox when losing a run
event would hide a safety failure. Consumers must tolerate duplicate and out-of-order
delivery.

## Observer boundary

The observer receives only validated events and approved, redacted evidence. It has no
write-capable tools, shell, deploy, payment, ticket mutation, or outbound messaging
permission. It may classify, correlate, summarize, and recommend a human review. Findings
must include evidence references, confidence, and unknowns. The observer cannot approve
its own recommendation or trigger the action it recommends.

Prevent loops by separating producer and observer event types, excluding observer output
from its own input subscription, enforcing hop/depth limits, deduplicating by event ID,
and rate-limiting alerts per incident fingerprint. If the event stream or evidence store
is unhealthy, fail closed for automated writes and report degraded observability.

## Test strategy

Tests should be layered and deterministic; no live financial account is needed for the
default suite.

1. **Unit tests:** policy evaluation, scope matching, redaction, adapter manifest parsing,
   event schemas, retry classification, money invariants, and observer permissions.
2. **Contract tests:** adapter request/response schemas, signature validation, timestamp
   freshness, idempotency behavior, and compatibility of event versions.
3. **Integration tests with fakes/sandboxes:** timeout after provider acceptance,
   duplicate and out-of-order webhooks, transient errors, rate limiting, partial failure,
   cancellation, and reconciliation of unknown outcomes.
4. **Adversarial tests:** forged signatures, replayed events, cross-tenant IDs, prompt
   injection in logs/webhook payloads, secret leakage, tool escalation, observer loop
   attempts, and attempts to reach production or a denied operation.
5. **Workflow tests:** every run emits a terminal event, evidence links to the correct
   revision, cancellation reaches child work, retries stay within policy, and the final
   report distinguishes passed, failed, skipped, and unknown checks.

Any money-moving integration change should fail its gate if the relevant idempotency,
duplicate-delivery, state-transition, and reconciliation tests are absent or failing.
Tests must not use real charges or refunds by default; any separately authorized live
verification needs an explicit, narrow plan and a dedicated approval.

## Rollout decisions

- **Baseline:** keep the first implementation provider-neutral. Emit local structured
  events and evidence artifacts; add a read-only observer behind an opt-in setting.
- **Error backend:** Sentry is a reasonable initial destination for application crashes
  and exceptions. Keep financial audit evidence in an access-controlled store with its
  own retention policy; error tracking is not the ledger or audit system.
- **Metrics backend:** add Grafana when self-hosted metrics, dashboards, and alert rules
  are needed. Consider Datadog if a managed unified platform is worth its cost and data
  processing footprint. Decide only after measuring event volume, retention, access
  controls, and budget.
- **Rollout:** begin with synthetic fixtures and sandbox integrations, then read-only
  observation on a limited repository set. Enable write workflows only after policy,
  audit, cancellation, and adversarial tests pass and a human approves the specific plan.

## Open decisions before implementation

- Which runtimes and harness entry points need first-class execution policy?
- What durable event/evidence store is available, and what are its retention and access
  requirements?
- Which financial invariants should be standardized in shared principles versus declared
  by each consuming project?
- Which initial integration should serve as the sandbox reference adapter?
- What data residency and privacy constraints apply to any hosted observability provider?

