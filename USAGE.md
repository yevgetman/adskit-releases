# Using adsKit

For a first installation, begin with [`GETTING_STARTED.md`](GETTING_STARTED.md).
An agent configuring a new user should follow
[`AGENT_SETUP.md`](AGENT_SETUP.md) before using this reference.

adsKit is designed to be operated by an agent with a human approving intent and
spend-affecting changes. A person can run the CLI directly, but the normal
workflow is:

1. The human states the advertising goal.
2. The agent edits the workspace manifest.
3. The agent runs read-only checks and explains the plan.
4. The human approves any live write or spend-bearing change.
5. The agent applies, verifies, and records the result.

This model keeps campaign structure versioned and inspectable while avoiding
manual Ads Manager clicking.

## Core Concepts

- **Runtime:** the installed `adskit` command.
- **Workspace:** a private folder containing `ads.yaml`, `adskit.lock`, and
  optional `assets/`.
- **Manifest (`ads.yaml`):** the desired account/campaign/ad state.
- **Lockfile (`adskit.lock`):** local memory mapping workspace slugs to Meta IDs
  plus drift fingerprints.
- **Assets:** local creative files referenced by the manifest.
- **Account key:** a local nickname such as `account`; it does not need to match
  Meta's account name.

Keep workspaces private. They may contain real account IDs, campaign structure,
creative assets, and business-sensitive copy.

## Agent-First Operating Contract

An agent using adsKit should follow these rules:

- Run `adskit doctor` before troubleshooting or applying changes.
- Run `adskit plan` before every `adskit sync --apply`.
- Clearly summarize each planned `CREATE`, `UPDATE`, `ARCHIVE`, or `DRIFT`.
- Call out every spend-bearing row before asking for approval.
- Never pass tokens as command-line arguments.
- Never edit `adskit.lock` by hand except for an explicit repair task.
- Stop on `DRIFT`; inspect and explain rather than overwriting.
- Remember that new Meta resources are created paused.

## Setup Checklist

1. Install the runtime from the public release.
2. Install Meta's `meta` CLI and confirm it is on `PATH`.
3. Create or identify a Meta Business Portfolio, ad account, payment method, and
   Page identity.
4. Store a Meta system-user token in Keychain:

   ```sh
   adskit auth set-token --profile main
   ```

5. Create, import, or adopt a workspace.
6. Run:

   ```sh
   adskit doctor --workspace ~/adskit-workspaces/account
   adskit plan --account account --workspace ~/adskit-workspaces/account
   ```

## Minimal Workspace

Create `ads.yaml` in your workspace:

```yaml
version: 1
accounts:
  account:
    meta_account_id: act_1234567890
    meta_business_id: "1234567890"
    campaigns: {}
```

Then run:

```sh
adskit doctor --workspace ~/adskit-workspaces/account
adskit pages list --account account --workspace ~/adskit-workspaces/account
```

## Manifest Shape

The main hierarchy is:

```text
accounts
  account
    facebook_pages
    instagram_accounts
    creatives
    campaigns
      campaign-slug
        ad_sets
          ad-set-slug
            ads
              ad-slug
    tracking
      meta
        datasets
```

Use local slugs in `ads.yaml`. adsKit writes live Meta IDs into
`adskit.lock` after adoption or sync.

## Campaign Example

```yaml
version: 1
accounts:
  account:
    meta_account_id: act_1234567890
    meta_business_id: "1234567890"
    facebook_pages:
      brand-page:
        name: Brand Page
        page_id: "1234567890"
    instagram_accounts:
      brand-instagram:
        username: brand
        instagram_user_id: "1234567890"
    creatives:
      launch-creative-v1:
        facebook_page_ref: brand-page
        instagram_account_ref: brand-instagram
        image: ./assets/launch.jpg
        body: New offer available now.
        title: Learn More
        description: Visit the site for details.
        link_url: https://example.com/landing-page
        call_to_action: LEARN_MORE
        url_tags: utm_source=meta&utm_medium=paid_social&utm_campaign=launch
    campaigns:
      launch-traffic:
        objective: OUTCOME_TRAFFIC
        status: paused
        ad_sets:
          local-audience:
            status: paused
            daily_budget: 1000
            optimization_goal: LINK_CLICKS
            billing_event: IMPRESSIONS
            targeting:
              geo_locations:
                countries: [US]
            ads:
              launch-ad-v1:
                status: paused
                creative_ref: launch-creative-v1
```

Budgets are integer cents in the ad account currency. For a USD account,
`1000` means `$10/day`.

## Scheduled Ad Sets

For budget steps over time, use multiple ad sets with `schedule.start_time` and
`schedule.end_time`:

```yaml
ad_sets:
  launch-week:
    status: active
    daily_budget: 500
    schedule:
      start_time: "2026-08-08T00:00:00-0500"
      end_time: "2026-08-13T00:00:00-0500"
    optimization_goal: LINK_CLICKS
    billing_event: IMPRESSIONS
    targeting:
      geo_locations:
        countries: [US]
    ads:
      launch-ad-v1:
        status: active
        creative_ref: launch-creative-v1
```

The schedule is sent when the ad set is created. Later changes should be modeled
as new scheduled ad sets unless the agent has confirmed Meta supports the exact
mutation needed.

## Command Reference

| Command | Purpose | Writes to Meta |
|---|---|---:|
| `adskit --version` | Show installed runtime version | no |
| `adskit doctor --workspace DIR` | Validate local runtime, Meta CLI, auth, manifest, lock | no |
| `adskit auth set-token --profile main` | Store Meta token in Keychain | no |
| `adskit auth list` | Show local auth profiles | no |
| `adskit accounts list` | List Meta ad accounts visible to the token | no |
| `adskit pages list --account KEY --workspace DIR` | List Pages available for creatives | no |
| `adskit adopt --account KEY --account-id act_...` | Import live Meta structure into a workspace | no |
| `adskit plan --account KEY --workspace DIR` | Compare manifest, lockfile, and live Meta | no |
| `adskit sync --account KEY --workspace DIR` | Dry-run reconcile | no |
| `adskit sync --account KEY --workspace DIR --apply` | Apply approved live changes | yes |
| `adskit preview ad --account KEY --workspace DIR ...` | Generate Meta ad previews | no |
| `adskit report performance --account KEY --workspace DIR` | Business-facing performance report | no |
| `adskit report get --account act_...` | Raw Meta Insights read | no |
| `adskit profile export/import` | Share sanitized workspace configuration | local files only |
| `adskit tracking meta datasets plan` | Preview dataset/pixel setup | no |
| `adskit tracking meta datasets sync --apply` | Create/connect datasets | yes |
| `adskit mcp install/status` | Configure/check Meta MCP integration | local config only |

Run `adskit <command> --help` for exact options.

## Common Agent Workflows

### Adopt An Existing Account

```sh
adskit accounts list
adskit adopt --account account --account-id act_1234567890 --business-id 1234567890 --workspace ~/adskit-workspaces/account
adskit plan --account account --workspace ~/adskit-workspaces/account
```

After adoption, the plan should usually be all `NOOP`.

### Add Or Change Campaign Structure

1. Edit `ads.yaml`.
2. Keep new campaigns, ad sets, and ads paused unless the human explicitly wants
   them launched.
3. Run:

   ```sh
   adskit plan --account account --workspace ~/adskit-workspaces/account --format json
   ```

4. Explain the plan.
5. Apply only after approval:

   ```sh
   adskit sync --account account --workspace ~/adskit-workspaces/account --apply
   ```

### Launch Or Pause

Launching means changing `status: paused` to `status: active`; it can spend.
The agent should run a plan and ask for explicit approval before applying.

```sh
adskit plan --account account --workspace ~/adskit-workspaces/account --format json
adskit sync --account account --workspace ~/adskit-workspaces/account --apply
```

### Report Performance

```sh
adskit report performance --account account --workspace ~/adskit-workspaces/account --level campaign --date-preset last_7d
adskit report performance --account account --workspace ~/adskit-workspaces/account --level ad --metrics sales --since 2026-08-01 --until 2026-08-15 --format json
```

Use `report get` when you need raw Meta Insights fields for debugging:

```sh
adskit report get --account act_1234567890 --level campaign --date-preset last_7d --format json
```

### Share A Workspace Profile

```sh
adskit profile export --account account --workspace ~/adskit-workspaces/account --out account.adskit-profile.zip
adskit profile import account.adskit-profile.zip --workspace ~/adskit-workspaces/account
```

Profile exports must not contain Meta tokens, Keychain entries, or local auth
state. Recipients store their own token. For the complete sender/recipient
sequence, including Meta permissions and the expected all-`NOOP` verification,
see [`PROFILE_HANDOFF.md`](PROFILE_HANDOFF.md).

### Manage Tracking Datasets

Declare desired datasets under `tracking.meta.datasets` in `ads.yaml`, then:

```sh
adskit tracking meta datasets list --account account --workspace ~/adskit-workspaces/account
adskit tracking meta datasets plan --account account --workspace ~/adskit-workspaces/account
adskit tracking meta datasets sync --account account --workspace ~/adskit-workspaces/account --apply
adskit tracking meta datasets install-checklist --account account --workspace ~/adskit-workspaces/account --dataset website-events
adskit tracking meta datasets verify --account account --workspace ~/adskit-workspaces/account --dataset website-events
```

Destination-platform installation is workspace-specific. adsKit manages the Meta
dataset side and records operator-visible readiness state; it does not install
website tags for you.

## Drift Handling

`DRIFT` means live Meta state differs from the lockfile and the manifest also
wants a change. The agent should not apply blindly.

Resolution options:

- update the manifest to match live reality and re-plan;
- intentionally repair/adopt the live state;
- manually revert the live Meta change, then re-run `plan`.

## Troubleshooting

- `meta: command not found`: install Meta's CLI and confirm it is on `PATH`.
- `no auth profile`: run `adskit auth set-token --profile main`.
- `pages list` fails: add `meta_business_id` to `ads.yaml` and confirm Business
  asset permissions.
- `creative upload fails`: confirm the asset path is relative to the workspace
  manifest and the Page identity is available to the token.
- `artifact not found`: download `install.sh`, `VERSION`, `SHA256SUMS`, and the
  runtime tarball from the same GitHub release.

## Cross-references

- Documentation map: [`DOCUMENTATION.md`](DOCUMENTATION.md)
- Human Meta setup: [`HUMAN_SETUP.md`](HUMAN_SETUP.md)
- Agent setup procedure: [`AGENT_SETUP.md`](AGENT_SETUP.md)
- Collaborator profile handoff: [`PROFILE_HANDOFF.md`](PROFILE_HANDOFF.md)
