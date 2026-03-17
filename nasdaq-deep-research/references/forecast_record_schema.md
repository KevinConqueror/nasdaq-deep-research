# Forecast Record Schema

Use this schema to persist each premarket forecast in a structured way so later reviews can analyze not only the output, but also the path that produced it.

## Required fields

```text
forecast_record
- forecast_date_ny
- forecast_timestamp
- target_index
- new_york_time
- special_day_regime
- direction_call
- base_range_low
- base_range_high
- confidence
- facts[]
- inferences[]
- uncertainties[]
- dominant_factors[]
- ignored_counterevidence[]
- preliminary_thesis
- thesis_break_point
- key_drivers[]
- invalidation_conditions[]
- out_of_range_scenario
- bull_case
- bear_case
- final_takeaway
- open_drivers[]
- close_drivers[]
- gap_fade_risk
- gap_go_risk
- market_internals_read
- options_and_flow_read
- adaptive_weights[]
```

## Field guidance

- `dominant_factors[]`: the top 3 factors that most shaped the call
- `ignored_counterevidence[]`: opposing signals that were noted but not given primary weight
- `preliminary_thesis`: the early working view before the final synthesis
- `thesis_break_point`: the decisive branch that made the call lean bullish or bearish
- `special_day_regime`: examples include `Macro event`, `Mega-cap earnings`, `OpEx-flow day`, `Quiet session`, or `Mixed`
- `open_drivers[]`: the factors most likely to shape the opening tone
- `close_drivers[]`: the factors most likely to still matter by the close
- `market_internals_read`: brief summary of breadth, concentration, and leadership confirmation
- `options_and_flow_read`: brief summary of gamma, pin, squeeze, or positioning effects
- `adaptive_weights[]`: save the actual weight mix used on that day rather than only the baseline

Do not save only the final narrative. The reasoning-path fields are required for later diagnosis.
