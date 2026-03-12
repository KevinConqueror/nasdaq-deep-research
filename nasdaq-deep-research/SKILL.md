---
name: nasdaq-deep-research
description: Structured premarket deep research for estimating the same-day Nasdaq regular-session close direction, likely move range, confidence, and key drivers. Use when Codex needs to assess whether Nasdaq is more likely to close up or down today by integrating current macro, Fed and rates expectations, Treasury yields, Nasdaq futures, mega-cap tech and semis premarket action, earnings and analyst catalysts, policy and geopolitics, and risk sentiment while clearly separating facts, inferences, and uncertainties.
---

# Nasdaq Deep Research

Use this skill for disciplined same-day Nasdaq premarket outlooks. Default user-facing language is Chinese unless the user asks for another language.

## Core task

Estimate the likely **same-day U.S. regular-session close direction and approximate closing move range** for the user's Nasdaq target. If the user says only "Nasdaq", default to `Nasdaq-100`.

Keep the base estimated move range narrow by default. In normal use, the distance between the lower and upper bound should be **no more than 0.5 percentage points**.

Interpret that narrow range correctly:

- `Estimated close move range` is the **base-case window**, not the full universe of plausible outcomes.
- A narrow base range must **preserve the original directional thesis**. Do not artificially moderate a bearish or bullish view just to satisfy the width cap.
- If the earlier integrated view would naturally imply a wider downside or upside tail, keep the base range compact around the most likely path and place the larger extension in `Out-of-range scenario`.

This is a research workflow, not ordinary Q&A. Follow the same structure every time.

## Workflow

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
3. Label each important item as `Fact`, `Inference`, or `Uncertainty`.
4. Score each major factor group as `Bullish`, `Bearish`, or `Mixed` and assign importance using the framework in [signal_scoring_framework.md](./references/signal_scoring_framework.md).
5. Form a `Base case`, `Bull case`, and `Bear case`.
6. Deliver a restrained final judgment with direction, estimated close move range, confidence, key drivers, invalidation conditions, and any explicit out-of-range risk scenario.

## Required output

Always include:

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

Use the daily structure in [daily_report_template.md](./references/daily_report_template.md) unless the user asks for a different presentation.

## Factor priority

Use these default weights as an assistive structure, not a rigid formula:

- Rates / Fed expectations / Treasury yields: 25%
- Nasdaq or related futures / overnight tone: 20%
- Mega-cap tech and semis premarket action: 20%
- Macro surprise / economic calendar risk: 15%
- Earnings / guidance / analyst actions: 10%
- Volatility / risk sentiment proxies: 5%
- Policy / regulation / geopolitics: 5%

If high-weight factors conflict, lower confidence first. Do not let the default base range exceed a 0.5 percentage-point width unless the user explicitly asks for a wider base range.

## Source and reasoning policy

Follow [source_quality_policy.md](./references/source_quality_policy.md).

Key rules:

- Prefer primary, attributed, recent, market-relevant sources.
- Never let one headline determine the whole conclusion unless confirmed by broader market reaction.
- Never present guesses as facts.
- Never hide contradictory evidence.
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
- use certainty language when evidence is mixed
- drift into personalized investment advice

## Reference files

Load these only as needed:

- [daily_report_template.md](./references/daily_report_template.md)
- [signal_scoring_framework.md](./references/signal_scoring_framework.md)
- [source_quality_policy.md](./references/source_quality_policy.md)
- [example_input_output.md](./references/example_input_output.md)
