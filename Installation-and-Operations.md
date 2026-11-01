# Installation and Operations

> This page is explanatory. The canonical installation guide is [`INSTALL.md`](https://github.com/icidade/miniCISO/blob/main/INSTALL.md).

## Overview

Use the repository bootstrap to restore the pinned Hermes runtime and the MiniCISO overlay. Keep exact flags, limits, and platform-specific edge cases anchored to `INSTALL.md`.

## What this guide covers

This page is the short operator map for:
- prerequisites;
- quick install;
- platform variants;
- provider/model setup;
- bootstrap behavior;
- validation and smoke testing;
- update and rollback;
- common operational issues.

## Quick install

### Windows

```powershell
git clone https://github.com/icidade/miniCISO.git
cd miniCISO
.\scripts\bootstrap.ps1
```

### Linux / macOS / WSL

```bash
git clone https://github.com/icidade/miniCISO.git
cd miniCISO
./scripts/bootstrap.sh
```

## Platform notes

- **Windows:** use the PowerShell bootstrap and validation scripts.
- **Linux/macOS/WSL:** use the Bash scripts.
- **VPS:** keep private state outside the public repository and review diffs carefully before publishing safe exports.

## Provider and model setup

Provider setup is interactive because credentials do not belong in Git. MiniCISO assumes the user keeps those credentials in the Hermes environment rather than in this repo.

## What bootstrap does

Bootstrap restores the pinned runtime, creates the profile set, installs prompts and templates, prepares the workspace, and runs structural checks.

## Reproducible runtime in v0.7.6

MiniCISO remains an overlay. Hermes is neither vendored into this repository nor modified through a local patchset. The runtime for MiniCISO v0.7.6 comes from [`icidade/hermes-agent`](https://github.com/icidade/hermes-agent) tag `v0.7.5-fork-pin` at exact commit `ef4a0006032cbcacbc4376b76943defb1013c268`; that SHA, rather than a floating branch or the tag name alone, is authoritative.

Bootstrap verifies the configured repository, checked-out `HEAD`, Hermes executable, Python module provenance, `sys.path`, and `HERMES_HOME`. A divergent runtime fails closed instead of silently continuing with another checkout.

For a clean v0.7.6 installation, use the canonical commands above from `INSTALL.md`. When updating an existing deployment specifically to v0.7.6, update the checkout with `git pull --ff-only`, then run the platform bootstrap **without** `--skip-hermes-install` or `-SkipHermesInstall`, so the pinned runtime is installed and verified. `--skip-provider-setup` / `-SkipProviderSetup` remains appropriate when provider credentials are already configured.

## Validate after bootstrap

Offline validation:

```bash
./scripts/validate-repo.sh
```

Online smoke test:

```bash
./scripts/smoke-test.sh --online
```

Use online mode only when you want to spend provider tokens to verify profile responses.

## Update and rollback

- Update instructions: [`INSTALL.md#updating-the-overlay`](https://github.com/icidade/miniCISO/blob/main/INSTALL.md#updating-the-overlay)
- Rollback instructions: [`INSTALL.md#rollback`](https://github.com/icidade/miniCISO/blob/main/INSTALL.md#rollback)

After updating the v0.7.6 deployment or profile configuration, restart the gateway and any long-running Hermes processes, then begin a new session. A merge or tag updates repository state only; it does not replace an already running gateway process.

## Gateway and authorization operations

Telegram remains a normal interface to `chief-of-staff`. After the v0.7.6 deployment and process restart, run `/new` once to start a session with the new runtime and configuration. `/new` is not required for every message. During that session, v0.7.6 persistently maps the profile/session identity to its governed engagement.

When governance pauses for a budget decision, the gateway provides an opaque authorization ID. An authenticated textual control channel may make a one-time decision with:

```text
!budget approve auth-<opaque-id>
!budget deny auth-<opaque-id>
```

The gateway intercepts the exact command before the next LLM call; the LLM does not interpret approval or denial. Approval can authorize only the persisted proposed envelope, not an arbitrary replacement budget. The decision is bound to the authenticated principal, profile, engagement, task, chat, logical call, and request, and it expires after a limited period. It is single-use: malformed, expired, replayed, untrusted, or out-of-scope commands are rejected, while denial leaves the paused execution stopped.

Telegram inline callbacks remain supported and follow the same scoped, one-time authorization contract. The textual command path is platform-independent and may be used by any authenticated gateway transport that exposes it.

See [Cost & Context Governance](Cost-and-Context-Governance) for the complete authorization and accounting model.

## Limits to keep in mind

MiniCISO is an overlay. Some runtime dependencies, provider support, and isolation properties are inherited from Hermes and the host environment.

## Troubleshooting pointers

If bootstrap or validation fails, start with:
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
- [`INSTALL.md`](https://github.com/icidade/miniCISO/blob/main/INSTALL.md)
- [`docs/dependencies-and-configuration.md`](https://github.com/icidade/miniCISO/blob/main/docs/dependencies-and-configuration.md)
