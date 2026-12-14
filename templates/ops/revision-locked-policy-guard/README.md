# Policy Guard

> Every quote checked against approved revisions — automatic HOLD on pending drafts.

**ops** · autonomy **L1** · Bot Ready **100/100 (A)**

Verify customer quote terms, callout fees, promo eligibility, refund thresholds, and operational SOPs against a revision-locked MCP vault before any reply is drafted. Return exact approved citations or halt with an explicit HOLD report whenever an unapproved draft, expired promo, withdrawn revision, or missing record blocks answering.


| | |
|--|--|
| **Why** | Plain prompt-stuffed bots silently quote superseded rate sheets or expired promos once company policies pass ~100 records. Separating approved revisions from pending drafts behind a deterministic MCP gate prevents expensive quoting and dispatch mistakes before a message leaves.
 |
| **Plugins** | Teleion Org Brain |
| **Deliverable** | Verification memo with four fixed sections: Verdict (APPROVED_CURRENT or exact HOLD_* code), Cited Rule (topic, revision_number, source_ref), Safe Draft Reply (omitted whenever hold_required is true), and Action Log (MCP tools called and drafts staged). No messages sent. No policies auto-approved. |
| **First task** | Connect to the Teleion Org Brain MCP server at https://app.teleionlabs.com/mcp/v1 (OAuth 2.1 or workspace Bearer key), call record_list_active to confirm the tenant workspace topics, then run record_lookup on one approved pricing policy and one pending draft or expired promo topic. Return the structured verification memo without sending any external message.
 |
| **Never** | send customer emails, SMS, or quotes; auto-approve or publish draft policy revisions; issue refunds, credits, or fee waivers |

## Files

- [PROFILE.md](./PROFILE.md) — paste into the Bot description
- [SETUP.md](./SETUP.md) — plugins, first task, skill, routine
- [template.yaml](./template.yaml) — machine contract (source of truth)

## Install

Paste the raw PROFILE into **Bot actions → Edit Profile**, or send this URL to a Bot named Setup:

https://raw.githubusercontent.com/cobusgreyling/grok-bot-templates/main/templates/ops/revision-locked-policy-guard/PROFILE.md

Installer: https://raw.githubusercontent.com/cobusgreyling/grok-bot-templates/main/START.md

CLI (optional):

```bash
npx --yes github:cobusgreyling/grok-bot-templates init revision-locked-policy-guard --print
npx --yes github:cobusgreyling/grok-bot-templates score revision-locked-policy-guard
```
