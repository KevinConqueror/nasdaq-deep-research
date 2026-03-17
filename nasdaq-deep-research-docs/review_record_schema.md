# Review Record Schema

Use this schema to persist the post-close review for each forecast.

## Required fields

```text
review_record
- forecast_date_ny
- target_index
- actual_close_return_pct
- direction_hit
- range_hit
- out_of_range_triggered
- prediction_quality_tier
- error_primary_type
- error_secondary_type
- avoidable_level
- thesis_break_point
- failed_premise
- missed_counterevidence[]
- invalidation_review_status
- process_updates_for_next_forecast[]
- reviewer_summary
- confidence_level_used
- confidence_calibration_result
- adaptive_weighting_result
- session_regime_hindsight
- most_underweighted_factor_group
- breadth_confirmation_result
- flow_distortion_result
- open_close_mismatch_result
```

## Allowed values

- `error_primary_type` / `error_secondary_type`
  - `Data miss`
  - `Signal misread`
  - `Weighting error`
  - `Narrative bias`
  - `Timing error`
  - `Range error`
  - `Confidence error`
  - `Unavoidable event`
- `avoidable_level`
  - `avoidable`
  - `partly avoidable`
  - `unavoidable`
- `invalidation_review_status`
  - `listed and respected`
  - `listed but underweighted`
  - `not listed but should have been`

## Review rule

Even if `direction_hit = Yes`, still review:

- whether the logic was robust or only lucky
- whether confidence matched evidence quality
- whether range sizing was realistic
- whether the right counterevidence was surfaced early enough
- whether the forecast confused the likely open with the likely close
- whether breadth or options-flow effects should have carried more weight
