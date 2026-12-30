# Daily Usage Pace

Owner: **grok-clock**. Skill: `check-usage-pace`. Cadence: day 07:00 in the owner's timezone, including weekends.

Official shape from [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations). Confirm: owning Bot, schedule and timezone, input source, expected result, approval boundary, missing-source policy.

## Prompt to paste

> Run check-usage-pace from the owner's Grok Bot subscription usage report. Lead with hours or days ahead or behind an even 7-day pace. Include percent used, projected end-of-week percent, and reset time in the owner's timezone. If the usage report cannot be read, say so in one line and stop. Do not change the plan or message anyone but the owner.


## Expected result

One or two short friendly sentences on hours or days ahead or behind an even weekly pace, plus percent used, projected end-of-week percent, and reset time in the owner's timezone. Plan and settings unchanged.


## Approval boundary

Do not change the plan, on-demand usage, spend limits, or data-sharing settings. Do not message anyone but the owner. Do not invent a usage number or reset time that is not in the report.


## Missing source

If the usage report cannot be read, say so in one line and stop. Do not invent a usage number or reset time, and do not reuse yesterday's percent as if it were current.


## Test first

**Test run is mandatory.** A test run performs real work. It can navigate websites, change files, and call connected tools. Use safe inputs. Keep write actions behind approval.

Then open the Bot → **View conversation details** → **Routines**.
