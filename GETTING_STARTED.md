# Getting Started With adsKit

This guide is for installing the compiled adsKit runtime from the public release
channel. It does not require source access.

adsKit helps you manage Meta ads from local configuration files. It does not
create your first Meta Business, ad account, payment method, Page, or access
token. Those remain Meta-side setup steps.

adsKit is intended to be used by and with an agent. Humans can run the CLI
directly, but the preferred workflow is for an agent to edit the workspace,
run dry-run plans, explain what will change, ask for approval, apply, and
verify.

## Choose Your Setup Path

- New organization or missing Meta assets: complete
  [`HUMAN_SETUP.md`](HUMAN_SETUP.md) first.
- Agent-led setup: give the agent [`AGENT_SETUP.md`](AGENT_SETUP.md).
- Existing configured account from a collaborator: follow
  [`PROFILE_HANDOFF.md`](PROFILE_HANDOFF.md).

## 1. Verify Your Mac And Install Meta CLI

This release is for macOS Apple Silicon:

```sh
uname -s
uname -m
```

Expected:

- `Darwin`
- `arm64`

adsKit shells out to Meta's own `meta` CLI for live Meta reads and writes. The
adsKit runtime does not bundle it, and the installer checks that it is present.

```sh
meta --help
```

If that command is missing, install the compatible Meta CLI in an isolated
tool environment:

```sh
brew install uv
uv tool install "meta-ads==1.1.0"
meta --version
```

adsKit currently targets `meta-ads` 1.1.0 and its `meta` command. Do not
substitute the similarly named third-party `meta-ads-cli` package.

## 2. Install The adsKit Runtime

Download these files from the
[latest release](https://github.com/yevgetman/adskit-releases/releases/latest)
into one folder. All files must come from the same release version:

- `install.sh`
- `VERSION`
- `SHA256SUMS`
- `adskit-runtime-<version>-macos-arm64.tar.gz`

Run:

```sh
sh install.sh
```

The installer:

- verifies the runtime checksum;
- installs adsKit under `~/.adskit-runtime/<version>/`;
- links the command to `~/.local/bin/adskit`.

If `~/.local/bin` is not on your `PATH`, the installer prints the line to add to
your shell config.

Verify:

```sh
adskit --version
```

## 3. Prepare Meta Access

You need:

- a Meta Business Portfolio;
- a Meta ad account with a payment method;
- permission to manage that ad account;
- a Meta system-user token with ad account and Business asset permissions;
- a Facebook Page identity if you are creating Page-backed creatives.

Keep the token private. Do not put it in `ads.yaml`, `adskit.lock`, shell
history, shared docs, or profile exports.

## 4. Store Your Meta Token

Store your token in the macOS Keychain:

```sh
adskit auth set-token --profile main
```

The command uses a hidden prompt unless `ADSKIT_TOKEN` is already set in your
environment. Do not pass token values as command-line arguments.

Verify local auth:

```sh
adskit auth list
adskit accounts list
```

## 5. Create Or Import A Workspace

An adsKit workspace is a folder containing:

- `ads.yaml` - desired ad account/campaign/creative state;
- `adskit.lock` - Meta ID mappings and sync memory;
- `assets/` - optional creative files referenced by `ads.yaml`.

Keep workspaces private. They can contain real account IDs, campaign structure,
and creative assets.

### Option A: Import A Shared Profile

If someone gave you an adsKit profile package:

```sh
mkdir -p ~/adskit-workspaces
adskit profile import account.adskit-profile.zip --workspace ~/adskit-workspaces/account
```

Profile packages are meant to include shareable account configuration and
referenced assets. They must not include Meta tokens, Keychain entries, or local
auth state.

### Option B: Adopt An Existing Meta Account

Use this when the ad account already has live campaigns/ad sets/ads and you want
adsKit to start from that reality:

```sh
mkdir -p ~/adskit-workspaces/account
cd ~/adskit-workspaces/account
adskit adopt --account account --account-id act_1234567890 --business-id 1234567890
```

Use your real account key, ad account ID, and Business ID. The account key is a
local nickname; it does not need to match Meta's account name.

### Option C: Start With An Empty Workspace

Create `~/adskit-workspaces/account/ads.yaml`:

```yaml
version: 1
accounts:
  account:
    meta_account_id: act_1234567890
    meta_business_id: "1234567890"
    campaigns: {}
```

Replace the placeholder IDs with your real Meta IDs.

## 6. Run Doctor

Run a health check against your workspace:

```sh
adskit doctor --workspace ~/adskit-workspaces/account
```

This checks the local runtime, Meta CLI, auth profile, manifest, and lockfile.

If your workspace includes a `meta_business_id`, you can also verify Page access:

```sh
adskit pages list --account account --workspace ~/adskit-workspaces/account
```

## 7. Preview Before Applying Anything

Always start with a read-only plan:

```sh
adskit plan --account account --workspace ~/adskit-workspaces/account
```

To view performance:

```sh
adskit report performance --account account --workspace ~/adskit-workspaces/account --level campaign --date-preset last_7d
```

To preview an ad after it has a live Meta ID:

```sh
adskit preview ad --account account --workspace ~/adskit-workspaces/account --campaign campaign-slug --ad-set adset-slug --ad ad-slug
```

## 8. Apply Changes Only When Intended

`adskit sync` is a dry-run by default:

```sh
adskit sync --account account --workspace ~/adskit-workspaces/account
```

Mutating Meta requires `--apply`:

```sh
adskit sync --account account --workspace ~/adskit-workspaces/account --apply
```

Spend-affecting changes still require explicit confirmation. New objects are
created paused, and drift blocks blind overwrite.

## 9. Continue With The Usage Guide

For a fuller agent-oriented guide to configuration, manifest structure,
available commands, reporting, tracking datasets, previews, profile sharing,
and drift handling, read **[`USAGE.md`](USAGE.md)**.

## Cross-references

- Documentation map: [`DOCUMENTATION.md`](DOCUMENTATION.md)
- Human-only Meta setup: [`HUMAN_SETUP.md`](HUMAN_SETUP.md)
- Agent-led setup: [`AGENT_SETUP.md`](AGENT_SETUP.md)
- Collaborator import/export: [`PROFILE_HANDOFF.md`](PROFILE_HANDOFF.md)

## Common Issues

- `adskit: command not found`: add `~/.local/bin` to your `PATH`.
- `meta: command not found`: install Meta's CLI and ensure it is on `PATH`.
- `no auth profile`: run `adskit auth set-token --profile main`.
- Keychain prompt fails in a headless shell: unlock your login keychain in a
  normal macOS session and retry.
- `pages list` cannot find a Page: confirm the Business owns or has access to
  the Page and the system user has asset permissions.
- `artifact not found`: confirm you downloaded the runtime tarball for your
  Mac architecture from the same release as `VERSION` and `SHA256SUMS`.

## What To Send When Asking For Help

Share command output, not secrets:

```sh
adskit --version
adskit doctor --workspace ~/adskit-workspaces/account
adskit plan --account account --workspace ~/adskit-workspaces/account
```

Do not share Meta access tokens, Keychain items, or private workspace files
unless you intentionally export a sanitized profile package.
