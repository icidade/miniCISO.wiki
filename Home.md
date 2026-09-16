# MiniCISO

MiniCISO is a public, reproducible security overlay for [Hermes Agent](https://github.com/NousResearch/hermes-agent). It packages a security-focused operating model, a coordinator profile, specialized SMEs, templates, and guardrails for evidence-driven engagements.

> This page is explanatory. The canonical project files are maintained in the main repository: [README.md](https://github.com/icidade/miniCISO/blob/main/README.md) and [`docs/`](https://github.com/icidade/miniCISO/tree/main/docs).

## What MiniCISO is

MiniCISO is:
- a reproducible overlay, not a fork of Hermes;
- a public profile set for structured security work;
- an operating model with explicit delegation, evidence discipline, and QA gates;
- a documentation layer that explains how the overlay is meant to be used.

## What problem it solves

MiniCISO is designed for security work that would otherwise drift into:
- incomplete scoping;
- weak separation between evidence and inference;
- overconfident claims from scanner output or partial recon;
- inconsistent handoffs between specialists.

Its workflow makes those checks explicit through intake, evidence review, SME delegation, and a mandatory QA gate.

## What it is not

MiniCISO is not:
- a replacement for human authorization or accountable judgment;
- a blanket license for offensive activity;
- a promise that scanner output is automatically a finding;
- a Hermes core fork.

## Relationship to Hermes Agent

MiniCISO runs on top of Hermes Agent. The runtime is pinned by version and commit, and the overlay adds:
- profile definitions;
- prompts and policies;
- templates and playbooks;
- public documentation and safe export patterns.

## Key capabilities

- coordinated security assessments through `chief-of-staff`
- specialized SMEs for threat modeling, architecture, code review, AppSec, compliance, recon, offensive validation, and QA
- KAG-oriented pre-submission finding validation
- post-submission follow-up workflow
- Headroom/KAG selective retrieval for structured artifact handling
- Cost & Context Governance with bounded execution, protected QA reserve, and fail-closed enforcement
- safe public self-update of selected non-secret artifacts

## Security staff at a glance

MiniCISO uses this high-level flow:

```text
User -> chief-of-staff -> specialized SME(s) -> security-qa -> chief-of-staff -> user
```

See [Meet the Staff](Meet-the-Staff) for the public profile catalog.

## Start here

- [Understand the MiniCISO](Core-Concepts)
- [Install the MiniCISO](Installation-and-Operations)
- [Meet the Security Staff](Meet-the-Staff)
- [Run a First Assessment](First-Assessment)
- [Understand the Architecture](Architecture)
- [Operate Cost & Context Governance](Cost-and-Context-Governance)
- [Review the Playbooks](Engagement-Playbooks)
- [Contribute to the Project](Contribute-to-the-Project)

## Reader paths

- **I want to understand the model first:** start with [Core Concepts](Core-Concepts), then [Architecture](Architecture).
- **I want to install and try it:** go to [Installation and Operations](Installation-and-Operations), then [First Assessment](First-Assessment).
- **I want to control cost, context, tools, and delegation:** go to [Cost & Context Governance](Cost-and-Context-Governance).
- **I want to understand team roles:** go to [Meet the Staff](Meet-the-Staff) and [Engagement Lifecycle](Engagement-Lifecycle).
- **I want to run a specific kind of review:** start at [Engagement Playbooks](Engagement-Playbooks).
