---
name: nasdaq-deep-research
description: Structured premarket deep research for estimating the same-day Nasdaq regular-session close direction, likely move range, confidence, and key drivers. Use when Codex needs to assess whether Nasdaq is more likely to close up or down today by integrating current macro, Fed and rates expectations, Treasury yields, Nasdaq futures, market internals, options and positioning flows, mega-cap tech and semis premarket action, earnings and analyst catalysts, policy and geopolitics, and risk sentiment while clearly separating facts, inferences, and uncertainties.
---

# Nasdaq Deep Research

Use this skill for disciplined same-day Nasdaq premarket outlooks. Default user-facing language is Chinese unless the user asks for another language.

## Core task

Estimate the likely **same-day U.S. regular-session close direction and approximate closing move range** for the user's Nasdaq target. If the user says only "Nasdaq", default to `Nasdaq-100`.

Keep the base estimated move range narrow by default. In normal use, the distance between the lower and upper bound should be **no more than 0.5 percentage points**.

Interpret that narrow range correctly:

- `Estimated close move range` is the **base-case window**, not the full universe of plausible outcomes.
- A narrow base range must **preserve the original directional thesis**. Do not artificially moderate a bearish or bullish view just to satisfy the width cap.
- If the integrated view implies a wider downside or upside tail, keep the base range compact around the most likely path and place the larger extension in `Out-of-range scenario`.

This is a research workflow, not ordinary Q&A. Follow the same structure every time, and treat post-close review as part of the forecast loop rather than as an optional add-on.

## Workflow

Run the skill as a 3-stage loop:

1. `Pre-forecast check`: review recent mistakes, active process updates, and today's likely failure modes before forming a view.
2. `Premarket forecast`: produce the structured same-day close call.
3. `Post-close review`: diagnose what was right or wrong, then update the next forecast process with specific rules.

### Stage 1: Pre-forecast check

Before making a new same-day forecast:

1. Review the most recent `forecast_improvement_log` items and recent `review_record` patterns when available.
2. Identify the most common recent error types over the last 5-20 forecasts.
3. Decide whether today's setup matches a known failure pattern, such as:
   - event-day macro risk
   - high-weight factor conflict
   - leadership divergence
   - weak market breadth under a strong index future
   - range compression mistakes
   - opening-gap fade risk
   - options-expiry or gamma-pin distortion
4. Run a fixed special-day check for:
   - CPI, PPI, payrolls, FOMC, Fed speakers, Treasury auctions
   - monthly or quarterly expiration, triple witching, month-end, quarter-end
   - major mega-cap earnings clusters
   - holiday-thinned sessions
   - prior-day outsized trend or reversal sessions
5. List the `Active process updates for today` that must constrain the forecast.

If relevant review data is unavailable, say so explicitly instead of pretending the process check was completed.

### Stage 2: Premarket forecast

1. Restate the task briefly and lock the forecast window as **today's U.S. regular trading session close**.
2. Gather current, market-relevant evidence across:
   - macro and economic calendar
   - same-day macro surprises
   - Fed expectations and Treasury yields
   - Nasdaq or related futures
   - mega-cap tech and semis premarket action
   - earnings, guidance, and analyst actions
   - policy, regulation, geopolitics
   - volatility and risk-sentiment proxies
   - market internals and breadth
   - options structure, dealer positioning, and flow-sensitive distortions
3. Label each important item as `Fact`, `Inference`, or `Uncertainty`.
4. Score each major factor group as `Bullish`, `Bearish`, or `Mixed` and assign importance using the framework in [signal_scoring_framework.md](./references/signal_scoring_framework.md).
5. Distinguish `Open driver` from `Close driver` explicitly:
   - identify which signals mainly explain the likely opening gap
   - identify which signals are more likely to persist into the close
   - identify what could cause a `gap-and-fade` or `gap-and-go` session
6. Record a lightweight reasoning trace:
   - `Preliminary thesis`
   - `Dominant factors`
   - `Ignored or underweighted counterevidence`
   - `Thesis break point`
7. Run a `Counterevidence-first check` before finalizing:
   - write the strongest evidence supporting the current thesis
   - write the strongest evidence against it
   - compare which side is stronger on freshness, weight, and market confirmation
   - if a high-weight opposing signal remains unresolved, do not use `High` confidence and do not force an overly narrow base range
8. Form a `Base case`, `Bull case`, and `Bear case`.
9. Deliver a restrained final judgment with direction, estimated close move range, confidence, key drivers, invalidation conditions, and any explicit out-of-range risk scenario.

### Stage 3: Post-close review

After the U.S. regular session closes, run a required review whenever the skill is being used as part of an ongoing process:

1. Record the realized result: actual close return, whether direction was correct, and whether the base range was hit.
2. Diagnose the forecast quality even if the direction was correct.
3. Assign an error diagnosis using [review_template.md](./references/review_template.md): `Data miss`, `Signal misread`, `Weighting error`, `Narrative bias`, `Timing error`, `Range error`, `Confidence error`, or `Unavoidable event`.
4. Always provide `Primary error type`, `Secondary error type`, `Avoidable level`, `Missed counterevidence`, `Prediction quality tier`, and `Process updates for next forecast`.
5. Review invalidation handling explicitly as `listed and respected`, `listed but underweighted`, or `not listed but should have been`.
6. Add actionable review outputs to the running `forecast_improvement_log`.
7. Update simple calibration stats when historical records are available:
   - confidence bucket hit rate
   - event-day versus non-event-day hit rate
   - most common failed factor group
   - most common open-versus-close mismatch pattern

## Required output

Always include:

- Top-line conclusion at the top of the answer:
  - Direction: explicitly `Up` or `Down`
  - Predicted close move range: explicit percentage range
  - Confidence: explicit `High`, `Medium`, or `Low`
- `Direction`
- `Estimated close move range`
- `Confidence`
- `Facts`
- `Inferences`
- `Uncertainties`
- `Key drivers`
- `Invalidation conditions`
- `Out-of-range scenario`
- `Bull case`
- `Bear case`
- `Final takeaway`
- `Disclaimer`

Put the Top-line conclusion before all other sections so the user does not need to search for the call.

Use the daily structure in [daily_report_template.md](./references/daily_report_template.md) unless the user asks for a different presentation.

For process-driven usage, also keep structured records using:

- [forecast_record_schema.md](./references/forecast_record_schema.md)
- [review_record_schema.md](./references/review_record_schema.md)
- [pre_forecast_check_template.md](./references/pre_forecast_check_template.md)
- [forecast_improvement_log_template.md](./references/forecast_improvement_log_template.md)

## Factor priority

Use default weights as an assistive structure, not a rigid formula.

### Baseline default weights

- Rates / Fed expectations / Treasury yields: 20%
- Nasdaq or related futures / overnight tone: 15%
- Mega-cap tech and semis premarket action: 15%
- Macro surprise / economic calendar risk: 10%
- Market internals / breadth / leadership structure: 15%
- Options / positioning / flow pressure: 10%
- Earnings / guidance / analyst actions: 7.5%
- Volatility / risk sentiment proxies: 5%
- Policy / regulation / geopolitics: 2.5%

### Adaptive weighting rules

Adjust the baseline when today's setup clearly warrants it:

- Event-heavy macro day:
  - raise `Rates / Fed / Yields` and `Macro surprise / calendar risk`
  - lower lower-conviction headline categories
- Mega-cap earnings day:
  - raise `Mega-cap tech / semis` and `Earnings / guidance / analysts`
- OpEx or flow-dominated day:
  - raise `Options / positioning / flow pressure`
- Breadth-divergence day:
  - raise `Market internals / breadth / leadership structure`
- Quiet, no-major-catalyst day:
  - raise `Futures / overnight tone`, `Market internals`, and open-versus-close persistence checks

If high-weight factors conflict, lower confidence first. Do not let the default base range exceed a 0.5 percentage-point width unless the user explicitly asks for a wider base range.

## Source and reasoning policy

Follow [source_quality_policy.md](./references/source_quality_policy.md).

Key rules:

- Prefer primary, attributed, recent, market-relevant sources.
- Never let one headline determine the whole conclusion unless confirmed by broader market reaction.
- Never present guesses as facts.
- Never hide contradictory evidence.
- Never skip the strongest counterevidence review before finalizing the call.
- Prefer probability language and move ranges over false precision.
- Keep the base move range compact, but do not let that compactness distort the real directional conviction.
- Describe breakout or tail-risk paths separately in `Out-of-range scenario`.

## Prohibitions

Do not:

- base the call on a single news item
- omit confidence
- omit invalidation conditions
- omit out-of-range event risk when a special catalyst could break the base range
- shrink the base range by weakening the original thesis instead of separating base case from tail risk
- omit the opposing case
- write a post-close review that only says whether the call was right or wrong without diagnosing why
- use vague process updates such as "be more careful next time"
- use certainty language when evidence is mixed
- drift into personalized investment advice

## Reference files

Load these only as needed:

- [daily_report_template.md](./references/daily_report_template.md)
- [signal_scoring_framework.md](./references/signal_scoring_framework.md)
- [source_quality_policy.md](./references/source_quality_policy.md)
- [example_input_output.md](./references/example_input_output.md)
- [pre_forecast_check_template.md](./references/pre_forecast_check_template.md)
- [review_template.md](./references/review_template.md)
- [forecast_record_schema.md](./references/forecast_record_schema.md)
- [review_record_schema.md](./references/review_record_schema.md)
- [forecast_improvement_log_template.md](./references/forecast_improvement_log_template.md)
