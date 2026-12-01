# Plugins for CSAtlas

CSAtlas plugins for Claude, for B2B SaaS Customer Success teams. This repository is their plugin marketplace.

Each skill plugin carries short skill stubs and a connector entry for CSAtlas, and most carry hooks. `atlas-auq-resilience` holds only hooks. A stub doesn't hold the skill's instructions. When you run a skill, Claude fetches its instructions from the CSAtlas connector and follows them. So every skill needs a CSAtlas account and the connector connected. Without the connector, a stub says so and stops.

## What you need

- A csatlas.app account on a plan that includes agent access. The Free plan doesn't include it.
- The CSAtlas connector, `https://mcp.csatlas.app/api/mcp`. You sign in with your csatlas.app account. There's no key to paste.

## Getting started

R1 supports Cowork. In Cowork, you add the CSAtlas connector on its own; no plugin is needed. Then you ask Claude to set up CS Atlas for your practice. [The install guide](https://csatlas.ai/docs/connect-csatlas) has the steps, and [Start here](https://csatlas.ai/docs/start-here) covers what to do first.

These guides cover the rest:

- [Release notes](https://csatlas.ai/docs/release-notes): what's in R1 and what isn't.
- [Known limitations](https://csatlas.ai/docs/known-limitations): where R1 does less than you'd expect, and what to do instead.
- [Troubleshooting](https://csatlas.ai/docs/troubleshooting-guide): sign-in, connector and setup problems.

## The plugins

| Plugin | For | Skills |
|---|---|---|
| `atlas-csm` | Customer Success Managers: account research, call prep, business reviews, success plans, health reviews, risk flags and renewal readiness | 25 |
| `atlas-cs-ops` | CS Operations: workspace setup, portfolio health, segmentation, capacity planning, playbook audits, data quality and dashboards | 15 |
| `atlas-renewals` | Renewals managers and account managers: renewal forecasts, churn risk, expansion signals, negotiation and price increases | 13 |
| `atlas-onboarding` | Onboarding and implementation teams: kickoff prep, onboarding plans, success criteria, milestones, blockers and handoffs | 9 |
| `atlas-rev-ops` | RevOps, CROs and CS Ops: forecasts, pipeline health, annual planning, CRM data quality and deal desk | 36 |
| `atlas-handoff` | The Sales to CS handoff: incoming account checks and kickoff materials | 2 |
| `atlas-vbs` | Value-based selling for AEs, SEs and quota-carrying CSMs | 16 |
| `atlas-vfa` | Value-first acquisition for revenue and go-to-market leaders | 8 |
| `atlas-outcome-catalog` | Building an outcome catalog for a SaaS product | 4 |
| `atlas-auq-resilience` | Hooks that keep Claude's multiple-choice questions working when they fail to display | none |

Not every skill here is an R1 use case. The [Release notes](https://csatlas.ai/docs/release-notes) list the ones that are.

## Licence

The plugins are licensed under the [CSAtlas Plugin License](LICENSE), version 1.0, which is also published at https://csatlas.ai/plugin-license. In short: you may install and run them only with CSAtlas while you hold an account on a plan with agent access. You may view and fork this repository on GitHub, but a fork gives no right to install, run, change or share the plugins. The [LICENSE](LICENSE) file is the full text and the one that applies.

Claude is a trademark of Anthropic, PBC. These are CSAtlas plugins for Claude; Anthropic doesn't sponsor or endorse them.

## Security, conduct and contributing

- To report a security problem, see [SECURITY.md](SECURITY.md). Don't open a public issue.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) says how the plugins treat your customers' data.
- We don't accept code contributions. Issues are welcome; [CONTRIBUTING.md](CONTRIBUTING.md) says how.
- [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) lists third-party material.

Questions: support@successcoaching.co
