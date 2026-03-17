# Post-Close Review Template

Use this template after the U.S. regular session closes. The review is part of the forecast process, not an optional appendix.

```markdown
# Nasdaq Forecast Review

## Review Context
- Forecast date (New York): {forecast_date_ny}
- Target index: {target_index}
- Forecast timestamp: {forecast_timestamp}

## Realized Outcome
- Actual close return: {actual_close_return_pct}
- Direction hit: {Yes / No / Partly}
- Base range hit: {Yes / No}
- Out-of-range scenario triggered: {Yes / No / Partly}

## Prediction Quality Tier
- Tier: {Robustly correct / Directionally correct but weak logic / Mixed quality / Wrong but understandable / Wrong and avoidable}
- Why: {1-3 sentences}

## Reasoning Path Review
- Preliminary thesis: {saved thesis}
- Dominant factors used: {factor 1, factor 2, factor 3}
- Thesis break point: {which branch made the call lean up or down}
- Which premise later failed: {short explanation}
- Which counterevidence should have been elevated earlier: {short explanation}
- Did the forecast lock direction too early? {Yes / No / Partly}
- Was any inference overstated as fact? {Yes / No; if yes, explain}
- Did the analysis confuse the likely open with the likely close? {Yes / No / Partly}

## Error Diagnosis
- Primary error type: {Data miss / Signal misread / Weighting error / Narrative bias / Timing error / Range error / Confidence error / Unavoidable event}
- Secondary error type: {same options or None}
- Avoidable level: {avoidable / partly avoidable / unavoidable}
- Main error explanation: {1-3 sentences}
- Missed counterevidence:
  - {item 1}
  - {item 2}
- Most underweighted factor group: {rates / futures / internals / flows / earnings / policy / other}

## Invalidation Review
- Status: {listed and respected / listed but underweighted / not listed but should have been}
- Explanation: {1-3 sentences}

## Calibration Review
- Confidence level used: {High / Medium / Low}
- Was that confidence calibrated well? {Yes / No / Partly}
- Was the adaptive weighting appropriate for the regime? {Yes / No / Partly}
- Was the base range too narrow, too wide, or appropriate? {Too narrow / Too wide / Appropriate}

## Regime Review
- Session regime in hindsight: {Macro-driven / Flow-driven / Breadth-driven / Earnings-driven / Mixed}
- Did breadth confirm the index move? {Yes / No / Partly}
- Did options or positioning distort price action? {Yes / No / Partly}
- Was there a gap-and-fade or gap-and-go dynamic? {Yes / No / Partly}

## Process Updates For Next Forecast
- {Executable rule 1}
- {Executable rule 2}
- {Executable rule 3}

Rule quality test:
- each rule must be specific and reusable
- each rule must change what gets checked, weighted, or downgraded next time
- do not write vague reminders such as "be more careful"

## Improvement Log Entry
- Source forecast date: {forecast_date_ny}
- Trigger pattern: {short label}
- Applies when: {condition}
- New rule: {single executable rule}
- Keep active? {Yes / No}
```
