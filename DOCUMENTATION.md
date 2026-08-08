# adsKit Documentation

Use the shortest path that matches what you are doing.

| Goal | Start here |
|---|---|
| Understand what the binary release contains | [`README.md`](README.md) |
| Install adsKit and reach the first read-only plan | [`GETTING_STARTED.md`](GETTING_STARTED.md) |
| Complete the Meta-side steps that require a person | [`HUMAN_SETUP.md`](HUMAN_SETUP.md) |
| Give an AI agent the operating procedure for a new setup | [`AGENT_SETUP.md`](AGENT_SETUP.md) |
| Hand an existing configured account to a collaborator | [`PROFILE_HANDOFF.md`](PROFILE_HANDOFF.md) |
| Configure campaigns and use the complete command surface | [`USAGE.md`](USAGE.md) |

## Responsibility Boundary

- The human creates or grants access to Meta business assets, adds payment,
  obtains their own token, approves live writes, and decides budgets.
- The agent installs its adsKit skill, prepares the private workspace, runs
  read-only checks, explains plans, and applies only approved changes.
- The profile package transfers configuration, lock mappings, and referenced
  creative assets. It never transfers Meta access or credentials.

## Supported Release

The current public binary supports macOS on Apple Silicon (`arm64`). The
release repo contains source-free runtime artifacts and documentation; adsKit
source code is maintained separately.

## Cross-references

- New installation: [`GETTING_STARTED.md`](GETTING_STARTED.md)
- Human checklist: [`HUMAN_SETUP.md`](HUMAN_SETUP.md)
- Existing-account handoff: [`PROFILE_HANDOFF.md`](PROFILE_HANDOFF.md)
