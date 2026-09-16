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

## Reproducible runtime in v0.7.0

MiniCISO remains an overlay. Hermes is neither vendored into this repository nor modified through a local patchset. The runtime for v0.7.0 comes from [`icidade/hermes-agent`](https://github.com/icidade/hermes-agent) at exact commit `489c6f2103ccca0ac1fc4f6249c71924ec8f024c`; that SHA, rather than a floating branch, is authoritative.

Bootstrap verifies the configured repository, checked-out `HEAD`, Hermes executable, Python module provenance, `sys.path`, and `HERMES_HOME`. A divergent runtime fails closed instead of silently continuing with another checkout.

For a clean v0.7.0 installation, use the canonical commands above from `INSTALL.md`. When updating an existing deployment specifically to v0.7.0, update the checkout with `git pull --ff-only`, then run the platform bootstrap **without** `--skip-hermes-install` or `-SkipHermesInstall`, so the pinned runtime is installed and verified. `--skip-provider-setup` / `-SkipProviderSetup` remains appropriate when provider credentials are already configured.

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

After deploying v0.7.0 or changing governance mode, restart the gateway and any long-running Hermes processes, then begin a new session. A merge or tag updates repository state only; it does not replace an already running Telegram process.

## Telegram operations

Telegram remains a normal interface to `chief-of-staff`. After the v0.7.0 deployment and process restart, run `/new` once to start a session with the new runtime and configuration. `/new` is not required for every message.

Budget authorization callbacks are handled without calling the LLM. Failed, ambiguous, expired, replayed, or scope-mismatched decisions deny access and do not fall back to allow-all, pairing, or another profile's authorization. DM, group, and forum traffic retain their appropriate profile, chat, topic, and task identity.

See [Cost & Context Governance](Cost-and-Context-Governance) for the complete authorization and accounting model.

## Limits to keep in mind

MiniCISO is an overlay. Some runtime dependencies, provider support, and isolation properties are inherited from Hermes and the host environment.

## Troubleshooting pointers

If bootstrap or validation fails, start with:
- [Troubleshooting and FAQ](Troubleshooting-and-FAQ)
- [`INSTALL.md`](https://github.com/icidade/miniCISO/blob/main/INSTALL.md)
- [`docs/dependencies-and-configuration.md`](https://github.com/icidade/miniCISO/blob/main/docs/dependencies-and-configuration.md)
