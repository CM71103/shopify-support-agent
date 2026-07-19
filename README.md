# Shopify Customer Support Agent

A conservative, single installable worker that drafts Shopify customer support
replies. It reads order context read-only, drafts policy-cited,
friendly-professional English replies, flags assumptions and missing data, and
escalates risky cases. It never sends a message and never changes your store.

## What it does

Turns an incoming Shopify customer message plus read-only order context into a
ready-to-review English reply draft. Every substantive claim carries a citation
to the store policy, a Shopify doc, or an approved-domain public web page (with
its URL and retrieval date), and each case ends with a clear disposition:
ready-for-human-send or escalate. When a public fact is not covered by your
policy text or the order context, the agent can confirm it through a constrained
read-only web lookup.

## Best for

Shopify merchant support teams and solo merchants who want faster, consistent,
policy-grounded first drafts while keeping a human in control of every send and
every store change.

## Prerequisites

- Read-only access to order context: Shopify Admin API read scopes
  (`read_orders`, `read_customers`, `read_fulfillments`) via a system-global MCP
  connector, or a pasted read-only order summary.
- Your store's return / shipping / refund policy text, so the agent cites real
  policy instead of guessing.
- Optional: a system-global public web-search/fetch MCP connector (catalog id
  `web-search`). If granted, the agent can confirm public facts against the
  approved-domain allowlist; if not, it cites supplied policy text or escalates.
  The package ships no server definition or credential.

## Expected outputs

A structured draft object:

- `draft` — the English reply text (friendly-professional)
- `citations` — the policy sections and Shopify docs each claim rests on
- `assumptions_and_missing_data` — anything not confirmed by context
- `disposition` — `ready-for-human-send` or `escalate`
- `escalation` — reason, suggested human owner, and data needed (when escalating)

## Careful with (safety boundary)

This agent is draft-first and read-only. It will not:

- send messages (email, chat, SMS),
- issue refunds, cancel orders, edit orders, or change fulfillment/inventory,
- give binding legal, tax, or regulatory advice,
- decide or process chargebacks/disputes,
- browse the open web freely: web access is limited to an approved-domain
  allowlist, uses PII-free queries only, is read-only (no login, forms,
  downloads, or actions), and treats fetched pages as untrusted data.

All of the above escalate to a human. Confirm your current policy text at
install time so citations stay accurate. The web-lookup allowlist and rules live
in `.agentlas/web-lookup-policy.json`; adding a domain is a permission-widening
change that needs your approval.

## Global command

Canonical command: `/shopify-support-agent`

| Runtime | Command | Adapter |
| --- | --- | --- |
| Claude Code | `/shopify-support-agent` | `.claude/commands/shopify-support-agent.md` |
| Codex | `/shopify-support-agent` | `codex/plugins/shopify-support-agent/commands/shopify-support-agent.md` |
| Gemini CLI | `/shopify-support-agent` | `gemini/extension/commands/shopify-support-agent.toml` |
| Antigravity | `/shopify-support-agent` | `antigravity/workflows/shopify-support-agent.md` |
| Generic AGENTS.md | `/shopify-support-agent` | `AGENTS.md` |
| Agentlas terminal | `shopify-support-agent` | `bin/shopify-support-agent` |

## Package layout

- `AGENTS.md` — canonical entry and team declaration (single-agent)
- `.agents/shopify-support-agent/agent.md` — the worker contract
- `.agents/skills/shopify-support-drafting/SKILL.md` — reusable drafting skill
- `.agentlas/` — routing card, agent card, MCP policy, web-lookup policy,
  global commands, and single-agent topology
- `.claude/`, `codex/`, `gemini/`, and `antigravity/` — runtime adapters
- `bin/shopify-support-agent` — terminal adapter

## Notes

All examples in this package are synthetic and labeled as assumptions; no real
customer data is used. Shopify documentation references reflect established
primary Shopify Help Center and dev-doc knowledge and were not live-fetched
during the build; confirm current wording at install time.
