# Agent Setup For adsKit

This is the procedure for an AI agent configuring adsKit for a new user. The
human owns Meta identity, permissions, billing, secrets, budgets, and approval
of live changes. The agent owns local configuration, read-only verification,
planning, and approved execution.

## 1. Load The adsKit Operating Skill

The compiled runtime contains the complete adsKit skill. Install it into the
working directory:

```sh
mkdir -p ~/adskit-workspaces/account
adskit init-skill --target ~/adskit-workspaces/account
```

Agents that discover Claude-style project skills will load:

```text
~/adskit-workspaces/account/.claude/skills/adskit/SKILL.md
```

For another agent harness, explicitly give it that file or copy it into the
harness's supported project-skill directory. The agent must read the whole
skill before operating adsKit.

## 2. Establish The Human/Agent Boundary

Ask the human to complete [`HUMAN_SETUP.md`](HUMAN_SETUP.md). Do not automate
Facebook identity creation, billing, two-factor authentication, Business
Portfolio ownership, or token generation.

Never ask the human to paste a token into chat or put one on a command line.
The human should store it through the hidden prompt:

```sh
adskit auth set-token --profile main
```

## 3. Run Read-Only Orientation

```sh
pwd
adskit --version
meta --version
adskit auth list
adskit accounts list --format json
```

Do not run a live write during orientation.

## 4. Choose One Bootstrap Path

### Existing adsKit collaborator profile

Use this when another operator already manages the same live account:

```sh
adskit profile import account.adskit-profile.zip \
  --workspace ~/adskit-workspaces/account
```

The profile should include `adskit.lock`. That preserves the mapping to the
existing Meta objects and prevents the imported workspace from treating them as
new creates.

### Existing Meta account without an adsKit profile

Start from live reality:

```sh
adskit adopt --account account \
  --account-id act_1234567890 \
  --business-id 1234567890 \
  --workspace ~/adskit-workspaces/account
```

### New empty adsKit workspace

Create `~/adskit-workspaces/account/ads.yaml` with the real account and
Business IDs:

```yaml
version: 1
accounts:
  account:
    meta_account_id: act_1234567890
    meta_business_id: "1234567890"
    campaigns: {}
```

Keep new campaign resources paused until the human explicitly approves launch.

## 5. Verify The Bootstrap

```sh
adskit doctor --workspace ~/adskit-workspaces/account
adskit pages list --account account --workspace ~/adskit-workspaces/account
adskit plan --account account --workspace ~/adskit-workspaces/account --format json
```

Expected for an imported same-account profile or clean adoption: every tracked
object is `NOOP`. Stop and explain any `DRIFT`, unexpected `CREATE`, missing
parent, missing Page, or permission error.

## 6. Configure From Human Intent

Before editing `ads.yaml`, confirm:

- campaign objective;
- account currency and budget in integer cents;
- CBO or ABO budget ownership;
- targeting geography and audience;
- start/end times with explicit time-zone offsets;
- Facebook Page and optional Instagram identity;
- creative media and copy;
- destination URL and tracking parameters;
- whether resources should remain paused or be scheduled active.

Prefer a new creative slug for new copy, media, or destination tracking. Never
edit `adskit.lock` by hand during normal setup.

## 7. Plan, Explain, Then Ask

Run:

```sh
adskit plan --account account \
  --workspace ~/adskit-workspaces/account \
  --format json
```

Explain every `CREATE`, `UPDATE`, `ARCHIVE`, and `DRIFT`. Identify each
`spends: true` row and the exact budget or activation effect.

Do not run `sync --apply`, activate delivery, raise a budget, connect tracking
infrastructure, or archive objects without explicit approval in the current
conversation.

## 8. Apply And Verify Only After Approval

After approval:

```sh
adskit sync --account account \
  --workspace ~/adskit-workspaces/account \
  --apply

adskit plan --account account \
  --workspace ~/adskit-workspaces/account \
  --format json
```

The final plan should be all `NOOP`. Report what changed, what can spend, the
schedule, and any remaining data gaps.

## Agent Completion Check

- Skill loaded.
- Runtime, Meta CLI, and auth healthy.
- Workspace is private and outside the release files.
- Account and Page access verified.
- First plan is understood and free of unexplained drift.
- No live mutation occurred without current human approval.

## Cross-references

- Human prerequisites: [`HUMAN_SETUP.md`](HUMAN_SETUP.md)
- Profile import/export: [`PROFILE_HANDOFF.md`](PROFILE_HANDOFF.md)
- Manifest and command reference: [`USAGE.md`](USAGE.md)
