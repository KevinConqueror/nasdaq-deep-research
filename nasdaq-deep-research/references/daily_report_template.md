# Daily Nasdaq Premarket Research Template

Use the following fixed template for each report. Default output language: Chinese.

```markdown
# Nasdaq Daily Deep Research

## Task
- New York time: {new_york_time}
- Forecast window: Today's U.S. regular trading session close
- Target index: {target_index}

## Top-line Conclusion
- Direction: {Up / Down}
- Predicted close move range: {Base-case window; keep width <= 0.5 percentage points}
- Confidence: {High / Medium / Low}

## Pre-Forecast Check
- Review status: {Cold start / Completed with history}
- Known failure pattern match today: {Yes / No / Partly}
- Special-day regime: {Macro event / OpEx-flow day / Mega-cap earnings day / Quiet session / Other}
- Active process updates constraining today's call:
  - {rule 1}
  - {rule 2}

## Facts
- {Confirmed fact 1}
- {Confirmed fact 2}
- {Confirmed fact 3}

## Inferences
- {Inference 1}
- {Inference 2}
- {Inference 3}

## Uncertainties
- {Uncertainty 1}
- {Uncertainty 2}
- {Uncertainty 3}

## Signal Scorecard
| Category | Signal | Importance | Weight | Driver Type | Notes |
|---|---|---:|---:|---|---|
| Rates / Fed / Yields | {Bullish/Bearish/Mixed} | {High/Medium/Low} | {Adaptive %} | {Open/Close/Both} | {Short note} |
| Futures / Overnight Tone | {Bullish/Bearish/Mixed} | {High/Medium/Low} | {Adaptive %} | {Open/Close/Both} | {Short note} |
| Mega-cap Tech / Semis | {Bullish/Bearish/Mixed} | {High/Medium/Low} | {Adaptive %} | {Open/Close/Both} | {Short note} |
| Macro Surprise / Calendar Risk | {Bullish/Bearish/Mixed} | {High/Medium/Low} | {Adaptive %} | {Open/Close/Both} | {Short note} |
| Market Internals / Breadth / Leadership | {Bullish/Bearish/Mixed} | {High/Medium/Low} | {Adaptive %} | {Open/Close/Both} | {Short note} |
| Options / Positioning / Flow Pressure | {Bullish/Bearish/Mixed} | {High/Medium/Low} | {Adaptive %} | {Open/Close/Both} | {Short note} |
| Earnings / Guidance / Analysts | {Bullish/Bearish/Mixed} | {High/Medium/Low} | {Adaptive %} | {Open/Close/Both} | {Short note} |
| Volatility / Risk Proxies | {Bullish/Bearish/Mixed} | {High/Medium/Low} | {Adaptive %} | {Open/Close/Both} | {Short note} |
| Policy / Geopolitics | {Bullish/Bearish/Mixed} | {High/Medium/Low} | {Adaptive %} | {Open/Close/Both} | {Short note} |

## Market Internals Check
- Index concentration read: {Broad / Narrow / Mixed}
- Breadth read: {Supportive / Weak / Divergent}
- Leadership confirmation: {Mega-cap leadership confirmed / Semis diverging / Defensive rotation / Other}
- Notes: {1-3 lines}

## Options And Flow Check
- Gamma / pin / squeeze read: {Supportive / Restrictive / Distorting / Unclear}
- OpEx / 0DTE / dealer-positioning relevance: {High / Medium / Low}
- Rebalance / blackout / systematic-flow relevance: {High / Medium / Low}
- Notes: {1-3 lines}

## Open-Versus-Close Read
- Signals mainly explaining the likely open:
  - {item 1}
  - {item 2}
- Signals more likely to persist into the close:
  - {item 1}
  - {item 2}
- Gap-and-fade risk: {Low / Medium / High}
- Gap-and-go risk: {Low / Medium / High}

## Key Drivers
- {Driver 1}
- {Driver 2}
- {Driver 3}

## Reasoning Trace
- Preliminary thesis: {Initial working view}
- Dominant factors: {Factor 1, Factor 2, Factor 3}
- Ignored or underweighted counterevidence: {Short list}
- Thesis break point: {What ultimately made the call lean up or down}

## Base Case
- {Most likely explanation for the expected close direction and range}

## Bull Case
- Trigger(s): {What would make the session stronger than base case}
- Market implication: {How upside could extend}

## Bear Case
- Trigger(s): {What would make the session weaker than base case}
- Market implication: {How downside could extend}

## Invalidation Conditions
- {Condition 1}
- {Condition 2}
- {Condition 3}

## Out-of-range Scenario
- Trigger(s): {What specific event could push the actual close materially beyond the base range}
- Market implication: {How and why the move could break the compact base range while still remaining consistent with the original thesis}

## Final Takeaway
- {Two to four sentences summarizing the disciplined conclusion. If needed, explicitly say that the compact base range reflects the main path while the out-of-range section captures tail extension.}

## Disclaimer
- This is a research-assistance view for market interpretation, not personalized investment advice and not a guarantee of market direction.
```
