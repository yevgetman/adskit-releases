# Share An adsKit Profile With A Collaborator

An adsKit profile package bootstraps a collaborator onto the same configured
Meta ad account without sharing adsKit source code or rebuilding the manifest.

The handoff has two independent layers:

1. Meta grants the collaborator access to the Business Portfolio and assets.
2. adsKit transfers the local configuration and live-object mappings.

Neither layer replaces the other.

## What The Package Contains

By default, a profile export contains one account slice:

- `ads.yaml` with account, identity, creative, campaign, ad-set, ad, and
  tracking configuration;
- `adskit.lock` with local slug-to-Meta-ID mappings and drift fingerprints;
- creative files referenced under `assets/`;
- `adskit-profile.json` metadata;
- `SETUP.md` with a recipient checklist.

It does not contain:

- Meta access tokens;
- macOS Keychain entries;
- local auth profiles;
- payment credentials;
- Meta permissions or Business access;
- adsKit source code.

## Sender: Prepare Meta Access

Before exporting, add the collaborator or their business to the Meta Business
Portfolio. Assign the ad account, Facebook Page, optional Instagram identity,
and reporting permissions required for their role.

Do not send your token. The recipient creates or receives their own Meta access
and stores their own token.

## Sender: Export The Profile

Run from the configured machine:

```sh
adskit doctor --workspace ~/adskit-workspaces/account
adskit plan --account account --workspace ~/adskit-workspaces/account

adskit profile export \
  --account account \
  --workspace ~/adskit-workspaces/account \
  --out account.adskit-profile.zip
```

The default export includes the lockfile and referenced assets. Keep the
lockfile when the recipient will manage the same live Meta objects. Omitting it
can make existing objects appear unmapped and is appropriate only for an
intentional template-style handoff.

Inspect the package inventory before transferring it:

```sh
unzip -l account.adskit-profile.zip
```

Transfer it through an approved private channel. Do not commit a real account
profile to a public repository.

## Recipient: Install The Tools

Install the adsKit binary and Meta CLI, then verify:

```sh
adskit --version
meta --version
```

See [`GETTING_STARTED.md`](GETTING_STARTED.md) for the binary installation and
[`HUMAN_SETUP.md`](HUMAN_SETUP.md) for Meta access.

## Recipient: Import Into A Fresh Workspace

```sh
mkdir -p ~/adskit-workspaces/account

adskit profile import account.adskit-profile.zip \
  --workspace ~/adskit-workspaces/account
```

Import refuses to replace an account already present in the destination. Use a
fresh workspace unless replacement is deliberate. Treat `--force` as an
explicit repair/replace operation, not a normal collaborator setup step.

## Recipient: Store Their Own Token

```sh
adskit auth set-token --profile main
adskit auth list
adskit accounts list
```

The visible account list must include the account named by the imported
profile. If it does not, fix Meta-side access before continuing.

## Recipient: Verify The Imported State

```sh
adskit doctor --workspace ~/adskit-workspaces/account

adskit pages list \
  --account account \
  --workspace ~/adskit-workspaces/account

adskit plan \
  --account account \
  --workspace ~/adskit-workspaces/account \
  --format json
```

For a same-account handoff with the lockfile included, the expected plan is all
`NOOP`. Do not apply if the plan contains unexplained `CREATE` or `DRIFT` rows.

## Optional: Install The Agent Skill

```sh
adskit init-skill --target ~/adskit-workspaces/account
```

Then give the agent [`AGENT_SETUP.md`](AGENT_SETUP.md) and the installed
`.claude/skills/adskit/SKILL.md` before it operates the workspace.

## Handoff Completion Check

- Recipient has their own Meta access and token.
- Profile imported into the intended private workspace.
- Lockfile is present for a same-account handoff.
- Referenced assets exist under `assets/`.
- Doctor passes.
- Account and Page reads pass.
- Plan is all `NOOP`, or every difference has been explained before any write.

## Cross-references

- Installation: [`GETTING_STARTED.md`](GETTING_STARTED.md)
- Human Meta access: [`HUMAN_SETUP.md`](HUMAN_SETUP.md)
- Agent operating procedure: [`AGENT_SETUP.md`](AGENT_SETUP.md)
