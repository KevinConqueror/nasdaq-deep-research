# Signal Scoring Framework

This framework is an assistive scoring model. Use it to structure evidence, then make the final call through integrated judgment.

## Baseline Default Weights

| Category | Baseline Weight |
|---|---:|
| Rates / Fed expectations / Treasury yields | 20% |
| Nasdaq or related futures / overnight market tone | 15% |
| Mega-cap tech and semis premarket action | 15% |
| Macro surprise / economic calendar risk | 10% |
| Market internals / breadth / leadership structure | 15% |
| Options / positioning / flow pressure | 10% |
| Earnings / guidance / analyst actions | 7.5% |
| Volatility / risk sentiment proxies | 5% |
| Policy / regulation / geopolitics | 2.5% |

Total baseline weight: 100%

## Category definitions

- `Rates / Fed / Yields`: front-end and long-end Treasury moves, Fed repricing, real yields, and rate-sensitivity of growth equities
- `Futures / Overnight Tone`: Nasdaq futures, U.S. index futures leadership, and cross-asset risk tone overnight
- `Mega-cap Tech / Semis`: index-heavy leaders, semis leadership, and whether the strongest names are confirming each other
- `Macro Surprise / Calendar Risk`: same-day releases, surprise magnitude, and the timing of unresolved catalysts
- `Market Internals / Breadth / Leadership Structure`: breadth, equal-weight participation, sector dispersion, weight-concentration risk, and whether the index move is broad or narrow
- `Options / Positioning / Flow Pressure`: options expiry effects, dealer gamma, pin risk, squeeze risk, CTA or systematic-flow sensitivity, and buyback blackout or rebalance effects when relevant
- `Earnings / Guidance / Analysts`: earnings reactions, guidance, preannouncements, and analyst target or rating changes
- `Volatility / Risk Proxies`: VIX-style risk proxies, credit tone, FX pressure, commodity shock spillover, and general risk appetite
- `Policy / Geopolitics`: tariffs, export controls, regulation, legislative surprises, and geopolitical escalation

## Adaptive weighting rules

Do not keep the baseline weights static when today's setup is clearly atypical.

### Event-heavy macro day

Examples: CPI, PPI, payrolls, FOMC, major Treasury auction, dense Fed-speaker day.

- Raise `Rates / Fed / Yields` to 25-30%
- Raise `Macro Surprise / Calendar Risk` to 15-20%
- Reduce lower-relevance categories proportionally

### Mega-cap earnings day

Examples: major reports from top Nasdaq weights or semis leaders.

- Raise `Mega-cap Tech / Semis` to 20-25%
- Raise `Earnings / Guidance / Analysts` to 10-15%
- Lower categories that are not the likely session driver

### OpEx or flow-dominated day

Examples: monthly expiration, quarterly expiration, 0DTE-heavy setup, obvious pinning behavior.

- Raise `Options / Positioning / Flow Pressure` to 15-20%
- Raise `Market Internals / Breadth / Leadership Structure` if tape behavior matters more than headlines

### Breadth-divergence day

Examples: futures green but internals weak, or one-name leadership dominates the index.

- Raise `Market Internals / Breadth / Leadership Structure` to 20%
- Downgrade confidence if breadth and cap-weight leadership disagree

### Quiet no-major-catalyst day

- Raise `Futures / Overnight Tone`
- Raise `Market Internals / Breadth / Leadership Structure`
- Put extra emphasis on whether the expected opening tone is likely to persist into the close

## Use

For each category:

- classify `Bullish`, `Bearish`, or `Mixed`
- assign `High`, `Medium`, or `Low` importance
- note whether the signal is likely an `Open driver`, a `Close driver`, or `Both`
- consider evidence quality and timing relevance
- note what could reverse the read

## Synthesis rules

- prioritize same-day rates, futures, market internals, and mega-cap tech leadership
- do not let a single heavy-weight category dominate if it lacks market confirmation
- treat `Mixed` in a high-weight category as a confidence reducer
- if breadth conflicts with futures or a single-stock-led tape, downgrade confidence and mention concentration risk explicitly
- if options structure suggests pinning or squeeze behavior, do not over-extrapolate a clean macro narrative
- separate `gap-open logic` from `close-persistence logic`
- do not let one weak signal overrule several stronger, fresher signals
- if major categories conflict, lower confidence before widening the base move range
- keep the base move range width at 0.5 percentage points or less in normal use
- translate the final compact range as the most likely close window, not as the whole distribution
- preserve larger same-direction or reversal tails in `Out-of-range scenario`
- never let the scorecard replace explicit facts / inferences / uncertainties
