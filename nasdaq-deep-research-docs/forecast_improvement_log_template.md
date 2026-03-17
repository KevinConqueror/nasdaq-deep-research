# Forecast Improvement Log Template

Use this running log to turn review conclusions into constraints on future forecasts.

```markdown
# Forecast Improvement Log

## Active Rules
- Rule ID: {rule_id}
  - Source forecast date: {forecast_date_ny}
  - Trigger pattern: {short label}
  - Applies when: {condition}
  - Required action: {executable process rule}
  - Status: {Active / Retired}
  - Retirement condition: {when to deactivate it}

## Recently Added Rules
- {date}: {rule summary}

## Pattern Summary
- Most common recent error type: {error_type}
- Most common avoidable error type: {error_type}
- Most frequent missed counterevidence: {short description}
- Most frequent confidence weakness: {short description}
- Most frequent range weakness: {short description}
- Most frequent open-versus-close mismatch: {short description}
- Most frequent underweighted factor group: {short description}

## Calibration Snapshot
- High-confidence hit rate: {percent or n/a}
- Medium-confidence hit rate: {percent or n/a}
- Low-confidence hit rate: {percent or n/a}
- Event-day hit rate: {percent or n/a}
- Non-event-day hit rate: {percent or n/a}
- Range-hit rate: {percent or n/a}
```
