# nasdaq-deep-research

`nasdaq-deep-research` is a reusable research-assistance skill for forming a disciplined premarket view on the likely **same-day Nasdaq close direction and move range**.

It is designed for prompts such as:

> It is 2:30 a.m. New York time on March 12, 2026. Search broadly across macro, news, rates, futures, mega-cap tech, semis, earnings, policy, geopolitics, and risk sentiment. Judge whether Nasdaq is more likely to close up or down today, estimate the likely closing move range, and explain why.

The skill is not ordinary Q&A. It is a fixed deep-research workflow that:

- anchors the forecast window to the current U.S. regular trading session close
- separates confirmed facts from inferences and uncertainties
- prioritizes same-day market-moving variables over generic background commentary
- produces a directional probability judgment plus a range, not a false-precision point estimate
- forces confidence, invalidation conditions, and opposing cases into every answer

## Purpose

Provide a repeatable, structured workflow for integrating overnight and premarket information into a restrained, reviewable same-day Nasdaq outlook.

## Non-goals

- It is not an auto-trading system.
- It is not a portfolio management agent.
- It is not personalized investment advice.
- It is not meant to predict medium-term or long-term market direction.
- It does not promise forecast accuracy.

## Inputs

Required:

- `new_york_time`: The current date and time in New York.

Optional:

- `target_index`: `Nasdaq-100`, `Nasdaq Composite`, or a user-specified Nasdaq benchmark. Default: `Nasdaq-100`.
- `user_hypothesis`: A user-provided prior view to test, not to obey.
- `focus_areas`: Extra emphasis areas such as rates, semis, earnings, policy, or geopolitics.
- `output_language`: Default is Chinese. The internal workflow remains English.

## Research Scope

The workflow should investigate, when relevant and available:

- macro and economic calendar
- inflation, labor, growth, and other same-day macro catalysts
- Fed communication and policy expectations
- Treasury yields and rate repricing
- Nasdaq futures and related global risk tone
- mega-cap tech and semiconductor premarket performance
- earnings, guidance, analyst actions, and company-specific surprises
- policy, regulation, tariffs, export controls, and geopolitics
- volatility and risk-sentiment proxies

The emphasis is on **today's likely Nasdaq close**, not on writing a broad macro essay.

## Judgment Framework

The skill uses a weighted evidence model as an **assistive framework**, not a mechanical decision engine. Codex uses it to organize evidence, then makes the final integrated judgment.

Recommended default importance weights:

- `Rates / Fed expectations / Treasury yields`: 25%
- `Nasdaq or related futures / overnight market tone`: 20%
- `Mega-cap tech and semis premarket action`: 20%
- `Macro / economic data surprise and calendar risk`: 15%
- `Earnings / guidance / analyst actions`: 10%
- `Volatility / risk sentiment proxies`: 5%
- `Policy / regulation / geopolitics`: 5%

Within each category:

- classify the signal as `bullish`, `bearish`, or `mixed`
- assign `high`, `medium`, or `low` importance
- note whether the signal is confirmed, inferred, or still uncertain
- record what would weaken or reverse the interpretation

## Output Schema

Every report should include:

- `Direction`
- `Estimated close move range`
- `Confidence`
- `Key drivers`
- `Invalidation conditions`
- `Bull case`
- `Bear case`
- `Final takeaway`
- `Disclaimer`

The default output language should be Chinese, unless the user asks otherwise.

## Safeguards

- Never treat an unverified rumor as a fact.
- Never let a single headline determine the final conclusion.
- Never hide important contradictory evidence.
- Never produce a directional call without confidence and invalidation conditions.
- Never imply certainty when the evidence is mixed, stale, or incomplete.
- Always state the forecast window explicitly.

## Source Quality Policy

Preferred sources:

- primary official sources such as government releases, central-bank material, company filings, company press releases, exchange data, and index/futures data providers
- high-quality market data and reputable financial news wires for current market developments
- direct company disclosures and earnings materials for stock-specific catalysts

Lower-priority sources:

- generic opinion pieces
- broad commentary without clear sourcing
- unsourced social chatter

Conflicts should be resolved by favoring:

1. more primary sources
2. more market-relevant sources
3. more recent timestamps
4. direct evidence over commentary

## Reasoning Policy

- Separate `Facts`, `Inferences`, and `Uncertainties`.
- Use the scoring framework to structure evidence, but do not let a raw score override clear contrary facts.
- Prefer range estimates and probability language over false precision.
- Explain the main drivers, then explain why the conclusion might fail.
- Keep the final stance restrained and reviewable.

## Failure Modes

The skill should explicitly acknowledge failure modes such as:

- incomplete or stale premarket data
- conflicting reports from credible sources
- major scheduled events still ahead of the open
- thin evidence outside one dominant signal
- rapidly changing futures or yield moves that invalidate the earlier read

## When To Use This Skill

- before the U.S. equity market opens when you need a same-day Nasdaq directional research brief
- when you want a consistent daily template rather than ad hoc market commentary
- when you need clear distinction between facts, inference, and uncertainty
- when you want a probability-weighted directional view with risk conditions

## When Not To Use This Skill

- for intraday trading execution decisions minute by minute
- for long-term investment allocation
- for personalized financial advice
- when you only need a quick headline summary rather than a structured research workflow
- when the relevant market session has already ended and the user wants a post-mortem instead of a forward view

## Interpreting Confidence

- `High confidence` means multiple high-priority signals align, are recent, and come from strong sources, while major invalidation risks are limited.
- `Medium confidence` means the base case is coherent, but one or more important signals are mixed, incomplete, or event-dependent.
- `Low confidence` means signals conflict, evidence quality is weak, or a major unresolved catalyst could dominate the day.

High confidence does **not** mean high certainty. It means the evidence stack is comparatively more coherent than usual.

## How This Differs From Ordinary Q&A

Ordinary Q&A often summarizes whatever is easiest to find first. `nasdaq-deep-research` instead:

- follows a fixed research checklist
- prioritizes the variables that most often move Nasdaq on the day
- forces source-quality judgment
- forces explicit uncertainty handling
- produces a structured probability view rather than a casual opinion

## How To Extend It To S&P 500 Or Russell

The workflow can be adapted by changing:

- the target index benchmark and futures reference
- the equity leadership basket
- the sensitivity weights by factor

Suggested adjustments:

- For `S&P 500`: increase broad macro, financials, and defensive sector relevance; reduce pure mega-cap tech concentration.
- For `Russell 2000`: increase sensitivity to domestic growth, credit conditions, small-cap risk appetite, and rate pressure; reduce single-name mega-cap influence.

The same facts / inferences / uncertainties discipline should remain unchanged.
