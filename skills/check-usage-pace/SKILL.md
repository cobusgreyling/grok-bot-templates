# Check Usage Pace

Paste this into Grok Bot after a successful run:

> Save the process we just used as a skill called “Check Usage Pace”.

A useful skill states the six fields from [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations).

## 1. When to use it

The owner wants to know how they are pacing against their Grok Bot weekly usage limit, as if they spread that limit evenly over 7 days.


## 2. Required inputs and access

- Owner's Grok Bot subscription usage report (percent of weekly limit used, next reset time)
- Note in that report when the weekly limit is shared with other apps on the plan
- Owner timezone, or ask once if Settings → Agent has none

## 3. Sequence of work

1. Read the owner's usage report. If it cannot be read, say so in one line and stop. Do not invent a percent or reset time.
2. Treat the week as starting 7 days before the next reset. Convert percent used into usage-equivalent hours (percent used times 168) and compare with hours actually elapsed.
3. Lead with hours ahead or behind when the gap is under 36 hours, otherwise days. Also give percent used, projected end-of-week percent (percent used divided by fraction of week elapsed), and reset time in the owner's timezone.
4. If more than 10 points over pace, warn roughly which day they would run out and suggest easing off. If more than 10 points under, say how much capacity will go unused at reset and encourage using it. Otherwise say they are on track. If the limit is used up, say so and when it resets.
5. Keep the reply to one or two short friendly sentences. Do not change the plan, on-demand usage, spend limits, or data-sharing settings. Do not message anyone but the owner.

## 4. How to validate the result

Percent used and next reset match the usage report. The ahead/behind figure follows from percent used times 168 hours versus hours elapsed since the week started. No plan, spend, or data-sharing setting was changed. Nobody but the owner was messaged.


## 5. What to return

One or two short friendly sentences: hours or days ahead or behind, percent used, projected end-of-week percent, and reset time in the owner's timezone. Over-pace, under-pace, on-track, or used-up as the math requires.


## 6. What requires approval

Do not change the plan, on-demand usage, spend limits, or data-sharing settings. Create a daily routine only after the owner agrees. Do not message anyone but the owner.


Type `/` in the composer to reference a saved skill. If it does not appear, open **Settings → Plugins → Yours** and enable it for this Bot.
