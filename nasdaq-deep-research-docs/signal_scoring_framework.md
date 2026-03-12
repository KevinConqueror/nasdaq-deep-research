# Signal Scoring Framework

This framework is an **assistive scoring model**. It is meant to improve consistency, not to replace final judgment. Codex should use it to organize evidence and then make an integrated decision.

## Core Principle

The question is not "what matters in general?" The question is "what is most likely to move Nasdaq **today by the close**?"

That means:

- same-day rates repricing matters more than broad macro storytelling
- current futures tone matters more than stale overnight commentary
- mega-cap tech and semis often matter more than generic market breadth for Nasdaq
- a fresh, direct catalyst matters more than an old, second-hand interpretation

## Default Weights

| Category | Default Weight | Why it matters for same-day Nasdaq |
|---|---:|---|
| Rates / Fed expectations / Treasury yields | 25% | Nasdaq is highly duration-sensitive and often reacts strongly to rate repricing. |
| Nasdaq or related futures / overnight market tone | 20% | Futures frequently summarize the market's immediate reaction before the cash open. |
| Mega-cap tech and semis premarket action | 20% | Index concentration makes leadership in large tech and semis especially important. |
| Macro surprise / economic calendar risk | 15% | Same-day data can quickly reshape yields, risk sentiment, and the open-to-close path. |
| Earnings / guidance / analyst actions | 10% | Stock-specific catalysts can materially affect heavyweight constituents and sector mood. |
| Volatility / risk sentiment proxies | 5% | VIX, credit stress, and cross-asset risk tone can confirm or challenge the base case. |
| Policy / regulation / geopolitics | 5% | Usually secondary unless a clear same-day catalyst directly hits tech or risk appetite. |

## Step 1: Classify Each Category

For each category, assign:

- `Signal`: `Bullish`, `Bearish`, or `Mixed`
- `Importance`: `High`, `Medium`, or `Low`
- `Evidence quality`: `Strong`, `Moderate`, or `Weak`
- `Timing relevance`: `Immediate today`, `Relevant but indirect`, or `Background only`

## Step 2: Apply Directional Contribution Guidance

Use this matrix as a guide, not as a deterministic formula.

| Signal | Importance | Typical contribution |
|---|---|---|
| Bullish | High | Strongly supportive of an up-close scenario |
| Bullish | Medium | Moderately supportive |
| Bullish | Low | Slightly supportive |
| Bearish | High | Strongly supportive of a down-close scenario |
| Bearish | Medium | Moderately supportive |
| Bearish | Low | Slightly supportive |
| Mixed | High | Important uncertainty; reduce confidence even if direction remains clear |
| Mixed | Medium | Secondary uncertainty |
| Mixed | Low | Minor uncertainty |

## Step 3: Let Codex Synthesize, Not Obey the Sheet

After scoring:

- look for alignment among the top three weighted categories
- check whether lower-weight categories materially challenge the base case
- avoid letting one low-quality bullish or bearish signal overpower multiple stronger signals
- treat the scorecard as a structured prompt to think, not as a fixed algorithm

## Conflict Resolution Rules

When major categories conflict:

1. Prioritize direct same-day market signals over broad narrative.
2. Prioritize stronger source quality over noisier commentary.
3. Prioritize immediate Nasdaq sensitivity over generic equity-market relevance.
4. If conflict remains unresolved, lower confidence first and keep any larger breakout risk in a separate exception note.

## Range Translation Rules

When translating the integrated view into the final compact output:

- keep the default base range width at 0.5 percentage points or less
- treat the base range as the **most likely close window**
- do not make the base range artificially milder than the actual thesis
- if the evidence suggests a meaningful tail extension in the same direction, preserve that in `Out-of-range scenario`
- if the market is mixed, a modest directional lean with a compact range is appropriate
- avoid single-point predictions

## What The Framework Must Not Become

Do not turn the framework into:

- a fake-precision numerical model
- a hidden black-box formula
- an excuse to ignore contradictory evidence
- a substitute for clear facts / inferences / uncertainties labeling
- a formatting rule that weakens the true market view
