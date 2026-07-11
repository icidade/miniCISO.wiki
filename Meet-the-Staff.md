# Meet the Staff

> This page is explanatory. The canonical public profile contract is maintained in [`docs/profile-setup.md`](https://github.com/icidade/miniCISO/blob/main/docs/profile-setup.md).

## Overview

MiniCISO exposes a coordinator plus public security SMEs. Each profile has a bounded role, expected inputs, and explicit limits.

## `chief-of-staff`
- **Mission:** coordinate intake, routing, handoffs, QA enforcement, and final synthesis.
- **Questions it answers:** who should work on this, what is missing, what is the current decision, what should happen next.
- **Expected inputs:** objective, scope, artifacts, constraints, desired output.
- **Deliverables:** routed plan, consolidated synthesis, final answer after QA when required.
- **Limits:** should not bypass evidence discipline or QA requirements.
- **Relationship to others:** orchestrates all SMEs.
- **Sanitized example:** convert a vague “review this app” request into scoped AppSec + architecture + QA work.

## `security-threat-modeling`
- **Mission:** model assets, trust boundaries, abuse cases, and likely control priorities.
- **Questions it answers:** what can go wrong, where are the trust boundaries, which controls matter most.
- **Expected inputs:** architecture notes, data flows, system description, assumptions.
- **Deliverables:** threat model, abuse cases, control guidance.
- **Limits:** does not replace code-level validation or runtime testing.
- **Relationship to others:** often feeds architecture and AppSec work.
- **Sanitized example:** derive abuse cases for a multi-tenant admin workflow.

## `security-architecture`
- **Mission:** review design choices involving IAM, secrets, logging, segmentation, crypto, and resilience.
- **Questions it answers:** is this design defensible, where are the structural weaknesses, what should be changed first.
- **Expected inputs:** diagrams, architecture docs, config snippets, trust assumptions.
- **Deliverables:** architecture findings, risks, tradeoffs, and remediation guidance.
- **Limits:** does not assert implementation behavior without evidence.
- **Relationship to others:** works closely with threat modeling and AppSec.
- **Sanitized example:** review token handling and boundary separation for a platform service.

## `security-code-review`
- **Mission:** inspect code or diffs for security-relevant defects with file/line evidence.
- **Questions it answers:** where is the bug, how severe is it, what fix and regression test are needed.
- **Expected inputs:** repo path, diff, files, threat context.
- **Deliverables:** code findings, severity rationale, remediation, test guidance.
- **Limits:** no claims about runtime exploitability without supporting evidence.
- **Relationship to others:** often feeds AppSec, QA, and external finding validation.
- **Sanitized example:** review an authz-sensitive PR for missing tenant checks.

## `security-appsec-assessment`
- **Mission:** assess application security posture across authn/authz, APIs, web flows, and abuse paths.
- **Questions it answers:** what is the practical risk, what evidence supports it, what remediation matters most.
- **Expected inputs:** app context, endpoints, code, configs, user flows, authorized targets.
- **Deliverables:** AppSec findings, observations, missing evidence, remediation.
- **Limits:** external testing still requires explicit authorization.
- **Relationship to others:** often correlates with code review, recon, and offensive validation.
- **Sanitized example:** analyze whether a shared-resource workflow creates an authz boundary failure.

## `security-compliance-mapper`
- **Mission:** map technical findings to governance, audit, and control frameworks.
- **Questions it answers:** how does this map to a framework, what evidence supports compliance claims, what gaps remain.
- **Expected inputs:** findings, controls, framework target, existing evidence.
- **Deliverables:** control mapping, audit-oriented narrative, evidence gaps.
- **Limits:** does not convert weak technical evidence into strong compliance claims.
- **Relationship to others:** consumes outputs from the analysis SMEs.
- **Sanitized example:** map a secrets-management gap to control expectations.

## `security-offensive-security`
- **Mission:** perform authorized offensive validation within defined scope and limits.
- **Questions it answers:** can this be safely validated, what is the smallest authorized proof, what did the validation show.
- **Expected inputs:** explicit authorization, scope, boundaries, targets, safety limits.
- **Deliverables:** safe validation plan, PoC results, remediation-oriented findings.
- **Limits:** no unauthorized testing or third-party abuse.
- **Relationship to others:** often validates candidates surfaced by AppSec or recon.
- **Sanitized example:** safely verify an authz bypass in a lab or explicitly authorized environment.

## `security-recon-attack-surface-strategist`
- **Mission:** perform authorized passive or low-noise discovery and prioritize hypotheses for deeper review.
- **Questions it answers:** what is exposed, where are the likely seams, which paths deserve SME attention.
- **Expected inputs:** authorized target definition, program scope, public surface, constraints.
- **Deliverables:** surface map, candidate hypothesis list, triage notes.
- **Limits:** recon signals are not findings by themselves.
- **Relationship to others:** hands candidates to AppSec, architecture, or offensive validation.
- **Sanitized example:** prioritize externally exposed admin and file-processing surfaces for follow-up.

## `security-qa`
- **Mission:** apply the final quality gate for scope, evidence, severity, clarity, safety, and actionability.
- **Questions it answers:** is this ready to ship, what is unsupported, what needs to be blocked or rewritten.
- **Expected inputs:** draft report, evidence chain, assumptions, severity rationale.
- **Deliverables:** QA pass/fail, required corrections, residual risk notes.
- **Limits:** QA improves and filters outputs; it does not invent missing evidence.
- **Relationship to others:** mandatory final gate for reports.
- **Sanitized example:** reject a draft that overclaims impact without validated behavior.
