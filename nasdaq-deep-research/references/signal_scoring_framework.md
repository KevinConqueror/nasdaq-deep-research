# Signal Scoring Framework

This framework is an assistive scoring model. Use it to structure evidence, then make the final call through integrated judgment.

## Default Weights

| Category | Default Weight |
|---|---:|
| Rates / Fed expectations / Treasury yields | 25% |
| Nasdaq or related futures / overnight market tone | 20% |
| Mega-cap tech and semis premarket action | 20% |
| Macro surprise / economic calendar risk | 15% |
| Earnings / guidance / analyst actions | 10% |
| Volatility / risk sentiment proxies | 5% |
| Policy / regulation / geopolitics | 5% |

## Use

For each category:

- classify `Bullish`, `Bearish`, or `Mixed`
- assign `High`, `Medium`, or `Low` importance
- consider evidence quality and timing relevance
- note what could reverse the read

## Synthesis rules

- prioritize same-day rates, futures, and mega-cap tech leadership
- treat `Mixed` in a high-weight category as a confidence reducer
- do not let one weak signal overrule several stronger, fresher signals
- if major categories conflict, lower confidence before widening the base move range
- keep the base move range width at 0.5 percentage points or less in normal use
- translate the final compact range as the most likely close window, not as the whole distribution
- preserve larger same-direction tails in `Out-of-range scenario`
- never let the scorecard replace explicit facts / inferences / uncertainties
