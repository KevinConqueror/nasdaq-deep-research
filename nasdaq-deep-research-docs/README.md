# nasdaq-deep-research

`nasdaq-deep-research` is a reusable research-assistance skill for forming a disciplined premarket view on the likely **same-day Nasdaq close direction and move range**.

The skill is not ordinary Q&A. It is a fixed deep-research workflow that:

- anchors the forecast window to the current U.S. regular trading session close
- separates confirmed facts from inferences and uncertainties
- prioritizes same-day market-moving variables over generic background commentary
- produces a directional probability judgment plus a range, not a false-precision point estimate
- forces confidence, invalidation conditions, and opposing cases into every answer
- checks market internals, breadth structure, and options-flow distortion when relevant
- separates signals that mainly explain the likely open from those that are more likely to persist into the close
- adds a post-close learning loop so review findings can constrain future forecasts

## Purpose

Provide a repeatable, structured workflow for integrating overnight and premarket information into a restrained, reviewable same-day Nasdaq outlook.

## Non-goals

- It is not an auto-trading system.
- It is not personalized investment advice.
- It does not promise forecast accuracy.

## Inputs

Required:

- `new_york_time`: The current date and time in New York.

Optional:

- `target_index`: `Nasdaq-100`, `Nasdaq Composite`, or a user-specified Nasdaq benchmark. Default: `Nasdaq-100`.
- `user_hypothesis`: A user-provided prior view to test, not to obey.
- `focus_areas`: Extra emphasis areas such as rates, semis, earnings, policy, geopolitics, market internals, or flow.
- `output_language`: Default is Chinese. The internal workflow remains English.

## Workflow Summary

The workflow operates in three stages:

1. `Pre-forecast check`: inspect recent review patterns, active process-update rules, and special-day risk.
2. `Premarket forecast`: produce the same-day directional view, adaptive factor weighting, and reasoning-path snapshot.
3. `Post-close review`: classify the main error type, check confidence calibration, and write `Process updates for next forecast`.

## Current Factor Model

The current version emphasizes these factor groups:

- `Rates / Fed expectations / Treasury yields`
- `Nasdaq or related futures / overnight tone`
- `Mega-cap tech and semis premarket action`
- `Macro surprise / economic calendar risk`
- `Market internals / breadth / leadership structure`
- `Options / positioning / flow pressure`
- `Earnings / guidance / analyst actions`
- `Volatility / risk sentiment proxies`
- `Policy / regulation / geopolitics`

These weights are adaptive rather than permanently fixed. The workflow can shift emphasis on macro-event days, mega-cap earnings days, OpEx-flow sessions, breadth-divergence sessions, and quieter low-catalyst days.

## Output Schema

Every report should include the standard forecast sections. For ongoing use, also maintain:

- `forecast_record`
- `review_record`
- `pre_forecast_check`
- `forecast_improvement_log`

## Reasoning Policy

- Separate `Facts`, `Inferences`, and `Uncertainties`.
- Use the scoring framework to structure evidence, but do not let a raw score override clear contrary facts.
- Review the strongest counterevidence before finalizing.
- Distinguish what mainly explains the likely open from what is more likely to persist into the close.
- After the close, diagnose whether the forecast was robust, lucky, avoidably wrong, or broken by an unavoidable event.

## Learning Loop

The review must not stop at "correct" or "incorrect". It should explain which premise failed, which counterevidence should have been elevated, whether invalidation conditions were properly listed and weighted, whether open logic was confused with close logic, and what reusable rule should change the next forecast.
