# nasdaq-deep-research

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Codex Skill](https://img.shields.io/badge/Codex-Skill-blue)](./nasdaq-deep-research/SKILL.md)
[![Docs](https://img.shields.io/badge/docs-included-orange)](./nasdaq-deep-research-docs/README.md)
[![Chinese README](https://img.shields.io/badge/README-Chinese-red)](./README.zh-CN.md)

[中文说明](./README.zh-CN.md)

![nasdaq-deep-research banner](./assets/repo-banner.svg)

`nasdaq-deep-research` is an open-source Codex Skill for structured **same-day premarket Nasdaq direction research**.

It is designed for prompts like:

> It is 2:30 a.m. New York time. Search broadly across macro, rates, futures, mega-cap tech, semis, earnings, policy, geopolitics, and risk sentiment. Judge whether Nasdaq is more likely to close up or down today, estimate the most likely close range, and explain why.

Unlike generic Q&A, this skill runs a fixed research workflow. It is meant to improve the quality, consistency, and auditability of daily premarket judgment, not to provide certainty or automate trading.

## Table of Contents

- [What This Skill Does](#what-this-skill-does)
- [Core Output Logic](#core-output-logic)
- [Suggested Repository Description](#suggested-repository-description)
- [When To Use It](#when-to-use-it)
- [When Not To Use It](#when-not-to-use-it)
- [Research Priorities](#research-priorities)
- [Output Schema](#output-schema)
- [Repository Structure](#repository-structure)
- [Install](#install)
- [Example Prompt](#example-prompt)
- [GitHub Cover Suggestion](#github-cover-suggestion)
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
- requires `Confidence`, `Key drivers`, `Invalidation conditions`, and `Out-of-range scenario`
- keeps the base range compact while preserving the original directional thesis

## Core Output Logic

This repository uses a specific range convention:

- `Estimated close move range` means the **most likely close window**
- it is a **base-case range**, not the full distribution of all possible outcomes
- by default, the width of that base range should be **no more than 0.5 percentage points**
- if the fuller market view implies a larger same-direction tail, that extension should go into `Out-of-range scenario`

Example:

- Base case: `-0.5% to -0.2%`
- Out-of-range scenario: if oil spikes further and rates rise, Nasdaq may close near `-0.8%`

This prevents the skill from hiding tail risk while also preventing it from weakening the main thesis just to keep the base range narrow.

## Suggested Repository Description

Recommended GitHub repository description:

`A Codex Skill for structured same-day Nasdaq premarket research with base-case range, confidence, invalidation, and tail-risk framing.`

Shorter alternative:

`Structured same-day Nasdaq premarket research as a reusable Codex Skill.`

## When To Use It

- before the U.S. market opens
- when you want a repeatable daily Nasdaq research brief
- when you want a disciplined distinction between facts, inference, and uncertainty
- when you want a structured directional probability view instead of loose commentary

## When Not To Use It

- for automated trading
- for personalized investment advice
- for long-term allocation decisions
- for minute-by-minute intraday execution
- for post-close recap tasks

## Research Priorities

The default assistive weighting framework emphasizes the variables that most often matter for **today's** Nasdaq close:

- `Rates / Fed expectations / Treasury yields`: 25%
- `Nasdaq or related futures / overnight tone`: 20%
- `Mega-cap tech and semis premarket action`: 20%
- `Macro surprise / economic calendar risk`: 15%
- `Earnings / guidance / analyst actions`: 10%
- `Volatility / risk sentiment proxies`: 5%
- `Policy / regulation / geopolitics`: 5%

These weights guide judgment. They do not replace judgment.

## Output Schema

Every report is expected to include:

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
|       |-- signal_scoring_framework.md
|       |-- source_quality_policy.md
|       `-- example_input_output.md
`-- nasdaq-deep-research-docs/
    |-- README.md
    |-- skill_instructions.md
    |-- daily_report_template.md
    |-- signal_scoring_framework.md
    |-- source_quality_policy.md
    `-- example_input_output.md
```

## Install

### Windows

```powershell
Copy-Item -Recurse -Force .\nasdaq-deep-research "$env:USERPROFILE\.codex\skills\nasdaq-deep-research"
```

### macOS

```bash
mkdir -p "$HOME/.codex/skills"
cp -R ./nasdaq-deep-research "$HOME/.codex/skills/nasdaq-deep-research"
```

### Linux

```bash
mkdir -p "$HOME/.codex/skills"
cp -R ./nasdaq-deep-research "$HOME/.codex/skills/nasdaq-deep-research"
```

Then restart Codex so the new skill is loaded.

### Install from a Git repository

If you maintain your skills through GitHub, publish this repository and install the skill folder from the repo path that contains `nasdaq-deep-research/SKILL.md`.

## Example Prompt

```text
Use $nasdaq-deep-research. It is 2:30 a.m. New York time on March 12, 2026. Deeply research whether Nasdaq is more likely to close up or down today, estimate the most likely close range, and explain the main drivers, risks, and invalidation conditions.
```

## GitHub Cover Suggestion

See [github-cover-guide.md](./docs/github-cover-guide.md) for a suggested repository social preview / hero image direction.

Short version:

- canvas: `1280 x 640`
- title: `nasdaq-deep-research`
- subtitle: `Structured premarket direction research for the Nasdaq`
- visual motif: Nasdaq-style chart line, futures glow, Treasury curve, macro calendar grid
- tone: restrained, institutional, high-signal

## Design Principles

- research assistance, not automated trading
- stable daily workflow, not ad hoc commentary
- restrained probability language, not false certainty
- reviewable logic, not hidden reasoning jumps
- compact base range plus explicit tail-risk note, not muddled all-in-one ranges

## Confidence Interpretation

- `High`: major high-priority signals align and source quality is strong
- `Medium`: the base case is coherent but some important evidence is mixed or incomplete
- `Low`: the evidence stack is conflicted, stale, or highly event-dependent

High confidence still does not mean certainty.

## Extending Beyond Nasdaq

This skill can be adapted to other U.S. equity indices by changing:

- the target benchmark and futures reference
- the leadership basket
- the weighting emphasis

Suggested direction:

- `S&P 500`: increase broad macro and sector breadth relevance
- `Russell 2000`: increase domestic growth, credit, and small-cap risk appetite relevance

## Disclaimer

This project is for research assistance and market interpretation only.

- It is **not** personalized investment advice.
- It is **not** an execution or automated trading system.
- It does **not** guarantee predictive accuracy.
- Any decision ideas or directional views produced by this project are for reference only.
- The authors and contributors are **not responsible** for any investment gains or losses arising from the use of this project.

## License

This project is released under the [MIT License](./LICENSE).
