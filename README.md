# Salable Plugin for Claude Code

Monetize any app with [Salable](https://salable.app) directly from Claude Code. This plugin provides MCP tools for catalog provisioning and guided workflows for building pricing pages, entitlement gating, checkout flows, and subscription management into your app.

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI installed
- A [Salable](https://salable.app) account with an API key

## Setup

### 1. Add the marketplace and install the plugin

```bash
claude plugin marketplace add Salable/salable-claude-code-plugin
claude plugin install salable@salable-plugins
```

### 2. Connect a test workspace

Use a [Test Mode](https://salable.app/docs/testing-and-development) secret. Inject `SALABLE_API_KEY` through your secret manager into the process launching Claude Code. Keep it out of chat, commits, shell history, startup files and browser code. Restart Claude Code from that environment. Check the Salable connection in `/mcp` and verify the target workspace and mode before proceeding.

## Usage

Run the `/salable:salable-monetize` skill inside Claude Code:

```
/salable:salable-monetize
```

This launches a guided workflow that:

1. **Discovers your app** — reads your codebase to understand the stack, auth setup, and existing integrations
2. **Plans your monetization** — walks through features, entitlements, plans, pricing, and billing intervals with you
3. **Provisions the catalog** — only after you approve the workspace, currency, amount, cadence and entitlement mapping, creates products, entitlements, plans, and pricing via Salable MCP tools
4. **Builds app integration** — generates pricing pages, entitlement checks, checkout flows, and subscription management views using the Salable REST API

### Try a single feature

In a disposable app with login, ask for Pro at USD 9 per month with only `premium_content`. Stop at the plan table. Decline once and verify no catalogue changes. On a fresh run, approve only after checking Test Mode and the table. Compare the saved plan with it. Check that a signed-out request fails and a free account cannot access premium data. Complete test checkout, then verify the same account gains access and another stays locked. Enforce access on the server even if the UI hides a feature.

### What it builds

- **Public pricing page** with plan comparison and checkout buttons
- **Entitlement-based feature gating** with a client-side React context provider
- **Checkout flow** via Salable cart API and Stripe
- **Subscription management page** with plan status, billing portal, and invoice access
- **API routes** for entitlements, checkout, and subscription management
- **Navigation wiring** and auth protection

### Supported pricing models

| Model | Description |
|---|---|
| Flat-rate | Fixed monthly/yearly subscription fee |
| Per-seat | Price per team member with configurable seat limits |
| Metered | Usage-based billing with graduated or volume tiers |
| Hybrid | Any combination of the above in a single plan |

Multiple billing cadences (monthly, quarterly, yearly) and multi-currency pricing are supported.

## Plugin structure

```
salable-claude-code-plugin/          # repo root
├── .claude-plugin/
│   └── marketplace.json             # Plugin collection manifest
├── plugins/
│   └── salable/
│       ├── .claude-plugin/
│       │   └── plugin.json          # Plugin metadata
│       ├── .mcp.json                # MCP server config
│       ├── skills/
│       │   └── salable-monetize/
│       │       └── SKILL.md         # /salable:salable-monetize skill definition and workflow
│       └── references/
│           ├── auth-options.md          # Auth recommendations by stack
│           ├── mcp-tool-playbook.md     # MCP operation guide
│           ├── openapi-focus.md         # REST API endpoint map
│           └── pricing-model-templates.md  # Ready-to-use pricing payloads
├── README.md
└── .gitignore
```

## How it works

The plugin connects Claude Code to the Salable platform through two channels:

- **MCP tools** on the bundled Salable server for catalog writes — creating products, entitlements, plans, line items, and prices
- **REST API** (`salable.app/api/*`) for app runtime — pricing pages, entitlement checks, checkout, and subscription management

The `/salable:salable-monetize` skill orchestrates both, using MCP for provisioning and REST for the code it generates in your app.

## Requirements

- Your app must have authentication before monetization can be integrated. The plugin checks for this and will recommend auth solutions for your stack if none is found.
- Identity fields (`owner`, `grantee`) must use non-email identifiers (org IDs, user IDs, or deterministic hashed values).

## Links

- [Salable Dashboard](https://salable.app)
- [Salable Docs](https://salable.app/docs)
- [Salable OpenAPI Spec](https://salable.app/openapi.yaml)
