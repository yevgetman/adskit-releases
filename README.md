# adsKit Releases

Public, source-free binary release channel for **adsKit**.

This repo ships compiled runtime artifacts and install metadata only. The source
code is not distributed through this channel.

Current version: **0.1.2** for macOS Apple Silicon (`arm64`).

Start with the **[`documentation map`](DOCUMENTATION.md)** or go directly to:

- **[`GETTING_STARTED.md`](GETTING_STARTED.md)** — binary installation and first plan.
- **[`HUMAN_SETUP.md`](HUMAN_SETUP.md)** — Meta, billing, permissions, and token steps.
- **[`AGENT_SETUP.md`](AGENT_SETUP.md)** — safe agent-led configuration.
- **[`PROFILE_HANDOFF.md`](PROFILE_HANDOFF.md)** — collaborator export/import.
- **[`USAGE.md`](USAGE.md)** — manifest and command reference.

## What You Get

`adsKit` is a command-line control layer for Meta ads. It keeps ad account
configuration in local workspaces, plans changes before applying them, and keeps
spend-affecting actions behind explicit confirmation.

adsKit is meant to be used by and with an agent. Direct CLI use is supported,
but the intended workflow is for an agent to edit the workspace, run dry-run
plans, explain changes, request approval for live writes, apply, and verify.

This release installs a compiled `adskit` command. It does not include:

- adsKit source code
- user workspaces
- `ads.yaml` / `adskit.lock`
- creative assets
- Meta access tokens
- Keychain state
- Meta's Ads CLI

## Supported Platform

This release publishes one runtime artifact:

- macOS Apple Silicon (`arm64`)

Intel/Rosetta artifacts are not published in this release channel yet.

## Prerequisites

- macOS on Apple Silicon (`arm64`)
- Meta's `meta` CLI available on `PATH`
- macOS `security` CLI, included with macOS
- A Meta ad account you have permission to manage
- A Meta system-user token stored locally by the operator

## Install

From the
[latest release](https://github.com/yevgetman/adskit-releases/releases/latest),
download these files into one folder. All files must come from the same release
version:

- `install.sh`
- `VERSION`
- `SHA256SUMS`
- `adskit-runtime-<version>-macos-arm64.tar.gz`

Then run:

```sh
sh install.sh
```

The installer verifies the checksum, installs the compiled runtime under
`~/.adskit-runtime/<version>/`, and points `~/.local/bin/adskit` at the compiled
binary.

Verify:

```sh
adskit --version
```

Then follow **[`GETTING_STARTED.md`](GETTING_STARTED.md)** to install Meta's
CLI, store your Meta token, create/import a workspace, and run `adskit doctor`.

## Sharing Workspaces

The runtime and workspace are separate. To share an ad account configuration
without sharing source code or tokens, use adsKit profile export/import from a
machine that already has access:

```sh
adskit profile export --account <account-key> --workspace <workspace-dir> --out <account-key>.adskit-profile.zip
```

The profile package contains shareable account configuration and referenced
creative assets. It must not contain Meta tokens, Keychain entries, or local
auth state. The recipient imports the profile and stores their own Meta token.
Follow the tested sender/recipient procedure in
**[`PROFILE_HANDOFF.md`](PROFILE_HANDOFF.md)**.

## Safety Model

adsKit is designed around dry-runs and explicit confirmation:

- `plan`, `preview`, and `report` are read-only.
- `sync` is a dry-run unless `--apply` is passed.
- Spend-affecting changes still require confirmation.
- New Meta resources are created paused.
- Live drift blocks blind overwrite.

## Support

This is an early macOS-only runtime release. Report install/runtime issues to
the adsKit maintainers with:

```sh
adskit --version
adskit doctor --workspace <path-to-workspace>
```
