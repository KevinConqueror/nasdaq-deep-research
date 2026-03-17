# nasdaq-deep-research

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Codex Skill](https://img.shields.io/badge/Codex-Skill-blue)](./nasdaq-deep-research/SKILL.md)
[![Docs](https://img.shields.io/badge/docs-included-orange)](./nasdaq-deep-research-docs/README.md)
[![Chinese README](https://img.shields.io/badge/README-Chinese-red)](./README.zh-CN.md)

[Chinese README](./README.zh-CN.md)

![nasdaq-deep-research banner](./assets/repo-banner.svg)

`nasdaq-deep-research` is an open-source Codex Skill for structured **same-day premarket Nasdaq direction research**.

It is designed for prompts like:

> It is 2:30 a.m. New York time. Search broadly across macro, rates, futures, market internals, options and positioning flows, mega-cap tech, semis, earnings, policy, geopolitics, and risk sentiment. Judge whether Nasdaq is more likely to close up or down today, estimate the most likely close range, and explain why.

Unlike generic Q&A, this skill runs a fixed research workflow. It is meant to improve the quality, consistency, and auditability of daily premarket judgment, not to provide certainty or automate trading.

The current version is built around a fuller decision loop:

- `pre-forecast check` before each new call
- `adaptive weighting` based on session regime
- `market internals` and `options / flow` checks for tape structure
- `open-versus-close separation` so the likely gap is not confused with the likely close
- `post-close review` after the session
- `forecast improvement log` that turns review findings into reusable process rules

## Table of Contents

- [What This Skill Does](#what-this-skill-does)
- [Core Output Logic](#core-output-logic)
- [Research Model](#research-model)
- [Learning Loop](#learning-loop)
- [When To Use It](#when-to-use-it)
- [When Not To Use It](#when-not-to-use-it)
- [Repository Structure](#repository-structure)
- [Install](#install)
- [Example Prompt](#example-prompt)
- [Design Principles](#design-principles)
- [Confidence Interpretation](#confidence-interpretation)
- [Extending Beyond Nasdaq](#extending-beyond-nasdaq)
- [Disclaimer](#disclaimer)
- [License](#license)

## What This Skill Does

- defines the forecast window as **today's U.S. regular-session close**
- searches across the market variables that most often matter for same-day Nasdaq direction
- separates `Facts`, `Inferences`, and `Uncertainties`
- produces a **base-case close range** instead of a single-point guess
- requires `Confidence`, `Key drivers`, `Invalidation conditions`, `Out-of-range scenario`, and opposing cases
- distinguishes likely `open drivers` from more persistent `close drivers`
- checks `market internals`, breadth, leadership concentration, and options-flow distortion when relevant
- supports structured review records so mistakes can improve the next forecast process

## Core Output Logic

This repository uses a specific range convention:

- `Estimated close move range` means the **most likely close window**
- it is a **base-case range**, not the full distribution of all possible outcomes
- by default, the width of that base range should be **no more than 0.5 percentage points**
- if the fuller market view implies a larger same-direction or reversal tail, that extension should go into `Out-of-range scenario`

## Research Model

The current workflow is built around these factor groups:

- `Rates / Fed expectations / Treasury yields`
- `Nasdaq or related futures / overnight tone`
- `Mega-cap tech and semis premarket action`
- `Macro surprise / economic calendar risk`
- `Market internals / breadth / leadership structure`
- `Options / positioning / flow pressure`
- `Earnings / guidance / analyst actions`
- `Volatility / risk sentiment proxies`
- `Policy / regulation / geopolitics`

These are not meant to stay at fixed weights every day. The skill now supports **adaptive weighting** so the emphasis can shift on macro-event days, mega-cap earnings days, OpEx-flow days, breadth-divergence days, and quieter no-major-catalyst sessions.

## Learning Loop

Before each new forecast, the workflow should review recent error patterns, load active process-update rules, and decide whether today's setup matches a known failure pattern.

It should also run a fixed special-day check for items like CPI, payrolls, FOMC, Treasury auctions, OpEx, month-end or quarter-end rebalancing, major earnings clusters, and abnormal liquidity conditions.

After the close, it should record the realized outcome, classify the main error type, judge avoidability, review confidence calibration, and convert the review into specific `Process updates for next forecast`.

The review must explain whether the logic was robust, what counterevidence was missed, whether invalidation conditions were properly handled, whether the likely open was confused with the likely close, and what should change next time.

## When To Use It

- before the U.S. market opens
- when you want a repeatable daily Nasdaq research brief
- when you want a disciplined distinction between facts, inference, and uncertainty
- when you want a structured directional probability view instead of loose commentary
- when you want to improve a forecasting process over time rather than only generate one-off calls

## When Not To Use It

- for automated trading
- for personalized investment advice
- for long-term allocation decisions
- for minute-by-minute intraday execution
- for purely post-close recap tasks without review or process improvement needs

## Repository Structure

```text
.
|-- LICENSE
|-- README.md
|-- README.zh-CN.md
|-- .gitignore
|-- assets/
|   `-- repo-banner.svg
|-- docs/
|   |-- github-cover-guide.md
|   `-- repository-description.md
|-- nasdaq-deep-research/
|   |-- SKILL.md
|   |-- agents/openai.yaml
|   `-- references/
|       |-- daily_report_template.md
|       |-- example_input_output.md
|       |-- forecast_improvement_log_template.md
|       |-- forecast_record_schema.md
|       |-- pre_forecast_check_template.md
|       |-- review_record_schema.md
|       |-- review_template.md
|       |-- signal_scoring_framework.md
|       `-- source_quality_policy.md
`-- nasdaq-deep-research-docs/
    |-- README.md
    |-- skill_instructions.md
    |-- daily_report_template.md
    |-- example_input_output.md
    |-- forecast_improvement_log_template.md
    |-- forecast_record_schema.md
    |-- pre_forecast_check_template.md
    |-- review_record_schema.md
    |-- review_template.md
    |-- signal_scoring_framework.md
    `-- source_quality_policy.md
```

## Install

Point Codex at [nasdaq-deep-research/SKILL.md](./nasdaq-deep-research/SKILL.md) or copy the skill folder into your local Codex skills directory.

## Example Prompt

> It is 7:10 a.m. New York time. Search broadly across macro, rates, futures, market internals, options and positioning flows, mega-cap tech, semis, earnings, policy, geopolitics, and risk sentiment. Separate facts, inferences, and uncertainties. Judge whether Nasdaq-100 is more likely to close up or down today, estimate the most likely close range, explain the key drivers, state invalidation conditions, and distinguish which signals mainly explain the likely open versus the likely close.

## Design Principles

- structured over impressionistic
- probabilistic over certain
- reviewable over magical
- same-day close focused rather than generic market commentary
- compact base range plus explicit tail-risk framing
- adaptive weighting over one-size-fits-all scoring
- process improvement over one-off narrative performance

## Confidence Interpretation

- `High`: multiple high-priority factors align, source quality is strong, and open-versus-close persistence looks coherent
- `Medium`: the base case is coherent, but at least one important factor remains mixed or unresolved
- `Low`: evidence conflicts materially, source quality is weak, or a major unresolved catalyst, breadth conflict, or flow distortion could dominate the session

## Extending Beyond Nasdaq

The same workflow can be adapted to other same-day index tasks, but the default factor priorities here are tuned for `Nasdaq-100` behavior.

## Disclaimer

This repository is for research assistance and process discipline, not personalized investment advice and not a guarantee of market direction.

## License

MIT. See [LICENSE](./LICENSE).
