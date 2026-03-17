# Pre-Forecast Check Template

Use this short check before each new same-day forecast when historical review data exists.

```markdown
## Pre-Forecast Check
- New York time: {new_york_time}
- Review window: {last_5_to_20_forecasts}

### Recent Error Pattern Summary
- Most common recent error type: {error_type}
- Secondary recent error type: {error_type}
- Most repeated forecast weakness: {short description}
- Most repeated open-versus-close mismatch: {short description}
- Most repeated factor group failure: {rates / breadth / flows / earnings / other}

### Today's Risk Match
- Does today's setup resemble a known failure pattern? {Yes / No / Partly}
- Matching pattern(s): {event day / factor conflict / leadership divergence / range compression / timing shift / open fade / flow distortion / other}
- Why it matters today: {1-2 sentences}

### Special-Day Checklist
- Macro event risk present? {Yes / No}
- Major earnings-cluster risk present? {Yes / No}
- OpEx / 0DTE / pin-risk relevance? {High / Medium / Low}
- Month-end / quarter-end / rebalance relevance? {High / Medium / Low}
- Holiday or abnormal liquidity condition? {Yes / No}

### Active Process Updates For Today
- {Executable rule 1}
- {Executable rule 2}
- {Executable rule 3}

### Extra Checks Required Today
- {Specific thing to verify before finalizing the call}
- {Specific thing to verify before assigning confidence}
- {Specific thing to verify before locking the base range}
```
