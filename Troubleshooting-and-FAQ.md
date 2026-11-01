# Troubleshooting and FAQ

> This page is explanatory. Canonical operational details live in [`INSTALL.md`](https://github.com/icidade/miniCISO/blob/main/INSTALL.md), [`SECURITY.md`](https://github.com/icidade/miniCISO/blob/main/SECURITY.md), and the relevant documents under [`docs/`](https://github.com/icidade/miniCISO/tree/main/docs).

## Bootstrap completed, but a profile does not respond

Start with offline validation and then run the smoke test. If only online mode fails, the likely issue is provider/model configuration rather than repo structure.

## What is the difference between offline validation and online smoke test?

Offline validation checks repository structure and expected public artifacts. Online smoke testing sends a real question to each profile and therefore depends on provider/model credentials.

## Provider/model is not configured

Run the bootstrap/setup flow again or configure Hermes separately, then repeat the smoke test.

## An optional dependency is missing

Consult [`docs/dependencies-and-configuration.md`](https://github.com/icidade/miniCISO/blob/main/docs/dependencies-and-configuration.md) to decide whether the missing tool is required for your engagement type.

## Headroom became a noop

If selective retrieval stops producing useful packs, fall back to raw-authoritative review and verify whether the current artifact type or hypothesis still benefits from selection-first retrieval.

The Phase 1 execution-output optimizer is intentionally `shadow` mode in v0.7.6. Confirm its kill switch, allowlist, and exclusions before investigating further; reduced output is derivative and never authoritative. Headroom Phase 2 is outside this release.

## Governance stopped further provider or tool work

In `enforce`, invalid identity, decisions, accounting, schema filtering, or persistence fail closed. Check the sanitized checkpoint, partial handoff, affected request in `budget.json`, and the corresponding telemetry transition. If the accounting latch is active, reconcile or discard the incomplete operation before resuming; never mark an unverified provider call successful.

Also inspect `governance_artifact_errors.jsonl` and the workspace-level `.session-engagement-index.json`. Malformed governance artifacts, conflicting session mappings, invalid engagement paths, untrusted authorization commands, and authorization scope mismatches must be corrected; do not delete or replace decision-bearing state merely to obtain a fresh default.

For diagnostic continuation, return the configured governance mode to `observe`. To disable the active controller, use `disabled`. Restart the affected gateway/process and begin a new session after a mode change. See [Cost & Context Governance](Cost-and-Context-Governance).

## Telegram still appears to use the previous release

Merging or tagging the repository does not update a running Telegram gateway. Deploy with the pinned runtime verification enabled, restart the gateway and other long-running processes, then run `/new` once. The command is recommended after deployment/restart, not before every message.

## KAG did not return enough evidence

Lack of evidence in a retrieval pack is not proof of absence in the source artifact. Escalate to raw review when the decision depends on missing slices.

## An engagement ended in RESEARCH

That means the current evidence is not sufficient for a stronger conclusion. The correct next step is an evidence-collection or impact-validation plan, not a forced final claim.

## A finding was blocked by QA

That is a feature of the workflow, not necessarily a failure of the engagement. QA may reject a claim because scope is unclear, impact is inferred, evidence is weak, or the narrative overstates what was shown.

## How do I update without publishing private state?

Use the safe self-update path only for allowlisted, non-secret artifacts and review the diff before commit and push.
