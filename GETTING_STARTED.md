# Getting Started With adsKit

This guide is for installing the compiled adsKit runtime from the public release
channel. It does not require access to the private source repository.

adsKit helps you manage Meta ads from local configuration files. It does not
create your first Meta Business, ad account, payment method, or access token for
you. Those remain Meta-side setup steps.

## 1. Verify Meta's CLI

adsKit uses Meta's own `meta` CLI for live Meta reads and writes. The adsKit
runtime does not bundle it, and the installer checks that it is present.

Verify that Meta's CLI is available:

```sh
meta --help
```

If that command is missing, install Meta's Ads CLI using Meta's current
instructions, then return here.

## 2. Install The adsKit Runtime

Download these files from the
[latest release](https://github.com/yevgetman/adskit-releases/releases/latest)
into one folder:

- `install.sh`
- `VERSION`
- `SHA256SUMS`
- `adskit-runtime-0.1.0-macos-arm64.tar.gz`

Run:

```sh
sh install.sh
```

The installer verifies the runtime checksum, installs adsKit under
`~/.adskit-runtime/<version>/`, and links the command to `~/.local/bin/adskit`.

If `~/.local/bin` is not on your `PATH`, the installer prints the line to add to
your shell config.

Verify:

```sh
adskit --version
```

## 3. Prepare Meta Access

You need:

- A Meta Business Portfolio.
- A Meta ad account with a payment method.
- Permission to manage that ad account.
- A Meta system-user token with the required ad account and Business assets.
- A Facebook Page identity if you are creating Page-backed creatives.

Keep the token private. Do not put it in `ads.yaml`, `adskit.lock`, shell
history, shared docs, or profile exports.

## 4. Create Or Import A Workspace

An adsKit workspace is a folder containing:

- `ads.yaml` - desired ad account/campaign/creative state.
- `adskit.lock` - Meta ID mappings and sync memory.
- `assets/` - optional creative files referenced by `ads.yaml`.

If someone gave you an adsKit profile package, import it:

```sh
mkdir -p ~/adskit-workspaces
adskit profile import account.adskit-profile.zip --workspace ~/adskit-workspaces/account
```

If you are starting from an existing live Meta account, create an empty folder
and adopt the live structure:

```sh
mkdir -p ~/adskit-workspaces/account
cd ~/adskit-workspaces/account
adskit adopt --account account --account-id act_123456789 --business-id 123456789
```

Use your real account key, ad account ID, and Business ID.

## 5. Store Your Meta Token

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

## 6. Run Doctor

Run a health check against your workspace:

```sh
adskit doctor --workspace ~/adskit-workspaces/account
```

This checks the local runtime, Meta CLI, auth profile, manifest, and lockfile.

## 7. Preview Before Applying Anything

Always start with a read-only plan:

```sh
adskit plan --account account --workspace ~/adskit-workspaces/account
```

To view performance:

```sh
adskit report performance --account account --workspace ~/adskit-workspaces/account --level campaign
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

## Common Issues

- `adskit: command not found`: add `~/.local/bin` to your `PATH`.
- `meta: command not found`: install Meta's CLI and ensure it is on `PATH`.
- `no auth profile`: run `adskit auth set-token --profile main`.
- Keychain prompt fails in a headless shell: unlock your login keychain in a
  normal macOS session and retry.
- `pages list` cannot find a Page: confirm the Business owns or has access to
  the Page and the system user has asset permissions.

## What To Send When Asking For Help

Share command output, not secrets:

```sh
adskit --version
adskit doctor --workspace ~/adskit-workspaces/account
adskit plan --account account --workspace ~/adskit-workspaces/account
```

Do not share Meta access tokens, Keychain items, or private workspace files
unless you intentionally export a sanitized profile package.
