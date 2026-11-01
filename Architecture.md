# Architecture

> This page is explanatory. Canonical references include [`docs/repo-architecture.md`](https://github.com/icidade/miniCISO/blob/main/docs/repo-architecture.md), [`docs/repo-mapping.md`](https://github.com/icidade/miniCISO/blob/main/docs/repo-mapping.md), [`docs/headroom-kag-selective-retrieval.md`](https://github.com/icidade/miniCISO/blob/main/docs/headroom-kag-selective-retrieval.md), and [`docs/self-update-capability.md`](https://github.com/icidade/miniCISO/blob/main/docs/self-update-capability.md).

## Overlay, not fork

MiniCISO is a reproducible overlay on top of Hermes Agent. The project versions MiniCISO prompts, profiles, templates, and policies separately. It does not vendor Hermes or carry a local runtime patchset.

## Pinned runtime

The runtime is pinned through `config/hermes-version.env`, which records the fork repository, tag, resolved commit, and installer hashes used by bootstrap. For MiniCISO v0.7.6 the runtime authority is [`icidade/hermes-agent`](https://github.com/icidade/hermes-agent) tag `v0.7.5-fork-pin` at commit `ef4a0006032cbcacbc4376b76943defb1013c268`, not a floating branch.

Bootstrap verifies repository, `HEAD`, executable, Python modules, `sys.path`, and `HERMES_HOME`; provenance divergence fails closed. The runtime enforcement layer works with the overlay's mandatory governance skill and Chief-of-Staff configuration. See [Cost & Context Governance](Cost-and-Context-Governance).

The v0.7.6 integration includes profile-routed delegation, bounded governance context for each child, persistent session-to-engagement identity, exact textual budget authorization, and independent routing to the protected Security QA role.

## Profiles

The overlay manages a public set of named profiles, including a dedicated `chief-of-staff` coordinator and several specialized SMEs.

## Chief of Staff

`chief-of-staff` is the orchestration layer. It handles intake, assigns or delegates analysis, enforces boundaries, and returns the final user-facing synthesis.

## SME delegation

SMEs focus on narrower domains. Delegation exists to improve analysis quality and avoid overloading one prompt with every responsibility. In v0.7.6, explicit `profile_routes` map the named security SME profiles to the `sme` governance role and `security-qa` to the protected `qa` role before the child is constructed. Each child inherits the validated engagement identity while receiving a bounded budget, context package, and toolset.

## Workspaces and artifacts

The overlay expects a shared workspace for inputs, drafts, QA, reports, and templates. Public repo content remains sanitized; live local artifacts stay out of the repository.

## Orchestration flow

```mermaid
flowchart LR
    U[User] --> C[chief-of-staff]
    C --> E[Evidence collection]
    E --> R[Selective retrieval / Headroom]
    R --> S[Specialized SME analysis]
    S --> X[Cross-SME correlation]
    X --> Q[security-qa]
    Q --> C
    C --> F[Final synthesis]
```

## KAG selective retrieval

MiniCISO uses hypothesis-oriented selection when large structured artifacts would otherwise dominate context cost. The retrieval pack supports reasoning, but raw-authoritative review still governs final claims.

## Headroom

Headroom Phase 1 remains available for structural indexing, query shaping, and deterministic selection-first retrieval. Its execution-output optimizer operates in `shadow` mode: raw output remains authoritative, and a derivative never replaces evidence.

The kill switch, allowlist, and exclusions remain part of the safety boundary. Reports, findings, SARIF, SBOM, proofs of concept, HTTP traces, SME responses, and Security QA responses remain excluded from the optimizer path. Headroom Phase 2 is not part of v0.7.6.

## QA gate

The architecture includes a mandatory QA gate for final MiniCISO outputs and a separate GO / RESEARCH / NO-GO gate for external findings. The QA governance role and its model-call and token reserve are protected from non-QA work; only the trusted QA route can consume that allocation.

## Safe self-update

The repository can publish selected non-secret runtime artifacts back into the public overlay through an allowlisted export flow with diff review.

## Trust boundaries

Key boundaries include:
- public repository content versus private local state;
- evidence versus inference;
- passive recon versus validated findings;
- authorized versus unauthorized offensive activity.

## Secrets and private state

Secrets, sessions, memories, logs, raw evidence, and unsanitized triage material do not belong in the public repo or wiki.
