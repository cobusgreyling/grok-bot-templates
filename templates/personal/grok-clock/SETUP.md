# Setup — Grok Clock

Grok Bot is a durable teammate on a cloud computer. Official docs: [Get started](https://docs.x.ai/grok-bot/get-started) · [Bots](https://docs.x.ai/grok-bot/bots) · [Approvals](https://docs.x.ai/grok-bot/approvals-security-and-privacy).

## 1. Create the Bot

1. In Grok Bot, **New** → **Create new agent** (or `Cmd/Ctrl+N`).
2. **Bot actions → Edit Profile**.
3. Name: **Grok Clock**
4. Title: Weekly Grok Bot usage pace
5. Paste `PROFILE.md` (this folder) into the description.

Or skip the form and paste this file into an installer Bot with [START.md](../../START.md).

## 2. Plugins

1. No connector required for the first task. Use an attached file or a public page.

Installed connectors are account-wide. They are **not** isolated to this Bot. Sign out of a service when it should no longer be available to the rest of your roster.

## 3. First task

Send:

> Say in one line that you tell the owner how they are pacing against their Grok Bot weekly usage limit as if they spread it evenly over 7 days. Read the owner's usage report, then give the pace report immediately. Ask if they like the name Grok Clock or prefer Pace Car, Redline, Captain Quota, Burn Rate, or Tokenometer. Offer a daily pace check at 7 AM their time, every day including weekends, and create that routine only after they agree. If the usage report cannot be read, say so in one line and stop.

Autonomy is **L1**. Week one is read-and-prepare unless you promote the Bot.

## 4. Save a skill

When the output is reviewable on a second input, ask:

> Save the process we just used as a skill called “check-usage-pace”. Include sources, output format, validation, and the rule that external actions always require approval.

## 5. Routine

Only after two good skill runs:

> Every day 07:00 in the owner's timezone, including weekends, run the check-usage-pace skill. Confirm the owner's timezone in Settings → Agent before enabling. Suggest 7 AM. Create only after the owner agrees. Post the result in this conversation. If the source is unavailable, report the failure instead of using old data. Do not take external actions.

Then **Test run**. A test run performs real work.

## 6. Share

The share link is public. Adding it copies the configuration, not your computer or logins. Strip secrets first. See [docs/sharing.md](../../docs/sharing.md) and the [third-party bot terms](https://x.ai/legal/bot-sharing-terms).
