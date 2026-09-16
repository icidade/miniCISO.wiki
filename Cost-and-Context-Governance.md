# Cost & Context Governance

> This page documents the MiniCISO v0.7.0 operating contract. Canonical references are the [`v0.7.0` README](https://github.com/icidade/miniCISO/blob/v0.7.0/README.md), the [governance design](https://github.com/icidade/miniCISO/blob/v0.7.0/docs/cost-context-governance-design.md), the [governance skill](https://github.com/icidade/miniCISO/blob/v0.7.0/skills/cost-context-governance/SKILL.md), and the runtime pinned in [`config/hermes-version.env`](https://github.com/icidade/miniCISO/blob/v0.7.0/config/hermes-version.env).

## Goal and operational threat model

Cost & Context Governance bounds model calls, context growth, tool use, delegation, retries, and elapsed work while preserving evidence quality and independent QA. It addresses runaway consumption, repeated no-progress work, excessive delegation, oversized tool surfaces, late context pressure, and loss of useful partial work at a stop boundary.

It is not provider billing, a general policy engine, or a replacement for normal context compression. Human authorization and accountable judgment remain mandatory.

## Modes

| Mode | Behavior |
| --- | --- |
| `disabled` | No active envelope is created. A small status artifact records the operator's choice. |
| `observe` | The lifecycle, artifacts, and telemetry run, while enforcement decisions remain informational where the implementation permits continuation. |
| `enforce` | Invalid or untrusted accounting, identity, decisions, schemas, or persistence fail closed before further provider or tool execution. |

The mode is read when the agent is constructed. Restart the relevant processes and begin a new session after changing deployment configuration.

## Request classes, identity, and budgets

Every governed request is classified as exactly one of:

- `conversational` for normal chat and lightweight triage;
- `bounded` for a contained implementation, review, or short investigation;
- `engagement` for multi-step security work, longer research, or multi-lane delegation.

The selected budget profile can limit total model calls, calls per agent, calls per delegated task, input/output/total tokens, per-request context, wall-clock time, tool invocations, retries, delegation count, and iterations without progress. Delegated tasks receive bounded child envelopes instead of inheriting the full root budget.

A protected QA reserve is calculated separately for model calls and total tokens. Non-QA work cannot consume that reserve in `enforce`; a trusted QA lane can use its allocation but must stop when that allocation is exhausted.

The persisted identity chain is:

```text
profile -> engagement -> task -> logical call -> attempt -> request
```

A retry or compaction attempt keeps the logical-call identity but receives new attempt and request identifiers. Profile, chat, engagement, and task scope are not interchangeable.

## Controlled lifecycle and accounting latch

Each outbound model or tool operation crosses the same boundary:

1. **Preflight:** resolve identity, classification, envelope, projected usage, and progress.
2. **Reserve:** atomically reserve a conservative estimate from the shared budget.
3. **Persisted dispatch:** record the dispatch transition durably before invoking the provider or tool.
4. **Reconcile/finalize:** normalize actual usage, reconcile once by request ID, release a reservation if dispatch never occurred, and write a terminal state.

Reconciliation is idempotent for a known request ID. An unknown request ID is an error, not a new accounting record.

If dispatch, reconciliation, or related persistence cannot be trusted, the accounting latch remains visible across controller reconstruction. In `enforce`, the latch blocks new outbound work until the incomplete operation is reconciled. Provider calls are blocked before dispatch, tool schemas are filtered before a provider can see them, and tool bodies are blocked before execution when their decision is invalid. Schema-filtering failure never falls back to an unfiltered tool set.

## Context pressure and compaction

Governance checks context pressure before the next provider call. One continuous pressure episode receives at most one compaction attempt. Recovery rearms compaction for a later episode; loop iterations inside the same episode do not create new opportunities.

Before retrying, the original preflight reservation is released. The retry uses a new attempt and request ID while preserving the logical call. A review fork retains the initial brief and protected fields such as scope, decisions, evidence and claim IDs, QA obligations, artifact references, and open questions.

A compaction persistence failure produces a governed stop and accounting error. An unavailable auxiliary provider does not create a fictional provider call; the pre-dispatch reservation is released.

## Human authorization and Telegram callbacks

When `enforce` reaches `approval` or `hard_stop`, it creates a request-scoped authorization record before any additional LLM call. An ordinary chat message is not an authorization channel.

Telegram approval and denial callbacks:

- use an opaque value within Telegram's callback-data limit;
- are bound server-side to profile, engagement, logical call, owner, chat, and request context;
- expire, can be superseded, and are consumed atomically only once;
- derive the decision from the stored envelope instead of accepting a client-supplied replacement;
- are processed without an LLM call.

Unauthenticated, ambiguous, failed, expired, replayed, or mismatched callbacks deny access. An authorization error does not fall through to allow-all settings, pairing, or another profile's configuration. This preserves isolation across profiles, chats, and tasks, including Telegram DM, group, and forum contexts.

## Artifacts and data minimization

Governance stores operational artifacts below the active profile's canonical Hermes home and the configured relative workspace, normally:

```text
<profile Hermes home>/engagements/<engagement_id>/
```

The principal artifacts are:

- `brief.json` for request metadata, selected agents, the envelope, QA reserve, and preserved review fields;
- `budget.json` for the shared budget, reservations, request states, child allocations, authorizations, and accounting latch;
- `governance_status.json` for active/disabled state and identity;
- `checkpoints/` and `partial_handoffs/` for bounded, resumable state;
- `telemetry.jsonl` for append-only lifecycle events;
- `governance_artifact_errors.jsonl` for sanitized invalid/unreadable artifact records.

Persisted governance payloads intentionally omit prompts, tool arguments and results, capability values, callback tokens, authorization headers, and raw exception text. Context and exception details are represented with bounded metadata such as hashes, counts, sizes, categories, fingerprints, and stable internal IDs.

An absent artifact may be created during legitimate initialization. An existing decision-bearing artifact that fails validation is not treated as a fresh default: the error is recorded in sanitized form and the affected provider/tool path fails closed in `enforce`. In `observe`, the condition remains visible without being presented as canonical accounting.

## Rollout, diagnosis, and rollback

Recommended rollout:

1. Start in `observe`.
2. Validate the profile home, artifacts, telemetry, usage, reservations, child allocations, and QA reserve.
3. Exercise a bounded delegated task and one context-pressure episode; verify narrowed child toolsets and rearming only after recovery.
4. Move to `enforce` after the artifact lifecycle and accounting behavior are understood.

If the accounting latch is active, inspect the sanitized checkpoint, partial handoff, affected request state in `budget.json`, and its telemetry transition. Reconcile or discard the incomplete operation before resuming; do not manually mark a provider call successful.

Operational rollback is configuration-only: return to `observe` for diagnostic continuation or to `disabled` to turn off the active controller, then restart the affected runtime processes and begin a new session. v0.7.0 does not define a governance schema migration or a separate rollback command.