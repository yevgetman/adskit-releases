# Human Setup For adsKit

This guide covers the Meta-side actions that adsKit and an AI agent cannot do
for you. Complete it once for a new organization, or use the collaborator
section when joining an existing one.

Meta changes its navigation labels periodically. Use the current Business
Portfolio or Business Settings screen when a label differs slightly.

## What The Human Must Own

You are responsible for:

- a genuine Facebook identity with two-factor authentication;
- a Meta Business Portfolio;
- an ad account with the intended currency and time zone;
- a payment method;
- a Facebook Page used as the ad identity;
- an optional Instagram account connected to that Page;
- a Meta developer app and system-user token with access to those assets;
- approval of budgets and live changes.

Do not share a Facebook login or reuse another person's token. Each operator
or collaborator should receive appropriate Meta asset access and use their own
credential.

## 1. Create Or Select The Business Portfolio

Open [Meta Business Suite](https://business.facebook.com/) and select or create
the Business Portfolio that will own the advertising assets.

Record the Business ID from Business Settings or Business Info. adsKit stores
it as `meta_business_id`.

## 2. Create Or Select The Ad Account

In Business Settings, open the ad-account assets and create or attach the ad
account.

Confirm before continuing:

- currency;
- time zone;
- business ownership;
- your administrative access.

Changing currency or time zone can require Meta to create a replacement ad
account, so treat those selections as durable.

Record the account ID. adsKit uses the `act_1234567890` form as
`meta_account_id`.

## 3. Add Billing

In Ads Manager, open Billing and payments, then Payment settings. Add and
verify a payment method. Meta requires ad-account administrator access for
billing changes.

adsKit cannot add, view, or transfer payment credentials.

## 4. Assign The Ad Identity

Add the Facebook Page to the Business Portfolio and grant the operator access
to create and manage ads for it. If an Instagram identity will appear on ads,
connect it to the Page and assign it to the same business.

Record the Page ID and, when applicable, the Instagram user ID. An adsKit agent
can verify visible Pages later with `adskit pages list`.

## 5. Prepare API Access

In Meta for Developers and Business Settings:

1. Create or select a Meta developer app with Marketing API access.
2. Create a system user for adsKit automation.
3. Assign the ad account, Facebook Page, and optional Instagram identity to
   that system user.
4. Grant the least access needed to manage campaigns and read performance.
5. Generate a system-user access token for the app.

The core Marketing API permissions are `ads_read` and `ads_management`.
Business/Page discovery may also require `business_management` and the
Page-related permissions offered by the current Meta app configuration.
Validate access with the CLI checks below instead of assuming the token is
complete.

Treat the token like a password. Do not paste it into a manifest, lockfile,
document, chat transcript, command argument, or profile package.

## 6. Install Meta's CLI

The adsKit binary delegates Meta reads and writes to the `meta` CLI. adsKit
currently targets `meta-ads` 1.1.0, which requires Python 3.12 or newer.

One isolated installation path is:

```sh
brew install uv
uv tool install "meta-ads==1.1.0"
meta --version
```

Expected: `meta, version 1.1.0`.

## 7. Store The Token Locally

After installing adsKit, use its hidden prompt to store the token in the macOS
Keychain:

```sh
adskit auth set-token --profile main
```

Then verify the credential and visible accounts:

```sh
adskit auth list
adskit accounts list
```

## 8. Hand Off To The Agent

Give the agent only the non-secret setup facts:

- local workspace path;
- account key, such as `account`;
- Meta ad account ID;
- Business ID;
- Facebook Page and optional Instagram identity to use;
- campaign goal, audience, budget, schedule, creative, and destination URL;
- whether it should import a profile, adopt live state, or start empty.

Do not give the agent the token value. It can use adsKit after the token has
been stored in Keychain.

## Adding A Collaborator

Before sending a profile package, add the collaborator or their business to
the Business Portfolio and grant the ad account, Page, Instagram, and reporting
permissions required for their role. Meta distinguishes administrator,
advertiser, and analyst access; give only what the collaborator needs.

The collaborator stores their own token on their own Mac. The exported adsKit
profile does not grant Meta access.

## Human Completion Check

Setup is complete when all of these succeed:

```sh
meta --version
adskit --version
adskit auth list
adskit accounts list
adskit doctor --workspace <workspace>
adskit pages list --account <account-key> --workspace <workspace>
```

## Cross-references

- Runtime installation: [`GETTING_STARTED.md`](GETTING_STARTED.md)
- Agent procedure: [`AGENT_SETUP.md`](AGENT_SETUP.md)
- Collaborator handoff: [`PROFILE_HANDOFF.md`](PROFILE_HANDOFF.md)
