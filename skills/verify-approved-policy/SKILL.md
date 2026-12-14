# Verify Approved Policy

Paste this into Grok Bot after a successful run:

> Save the process we just used as a skill called “Verify Approved Policy”.

A useful skill states the six fields from [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations).

## 1. When to use it

Use before quoting any price, discount, refund boundary, dispatch fee, or operational SOP to a customer or team member, and whenever a queued workflow references a cached rule revision.


## 2. Required inputs and access

- Customer question, quote request, or cached rule topic and revision number
- Connected Teleion Org Brain remote MCP endpoint (https://app.teleionlabs.com/mcp/v1)

## 3. Sequence of work

1. Call record_lookup with the policy topic or customer question against the isolated tenant vault
2. If a workflow carries a cached revision number, also call record_verify_revision to detect STALE_REVISION_QUOTED
3. Check hold_required and verdict; if APPROVED_CURRENT, extract exact wording, revision_number, and source_ref
4. If any HOLD_* or NO_APPROVED_RECORD verdict returns, suppress any customer quote and log the blocker for owner sign-off

## 4. How to validate the result

Confirm every stated price, threshold, or policy cites a live revision_number and source_ref from record_lookup, and confirm zero customer quotes were drafted for any topic where hold_required is true.


## 5. What to return

A structured verification memo containing Verdict, Cited Rule, Safe Unsent Draft Reply (only when hold_required is false), and Action Log.


## 6. What requires approval

Read-only verification runs at L1 automatically; staging a draft policy change via record_stage_draft or sending any external message requires explicit human approval.


Type `/` in the composer to reference a saved skill. If it does not appear, open **Settings → Plugins → Yours** and enable it for this Bot.
