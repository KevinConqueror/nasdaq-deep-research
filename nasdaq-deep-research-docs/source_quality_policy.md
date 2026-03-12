# Source Quality Policy

Use source quality as a first-class part of the workflow. A strong conclusion built on weak sourcing should still receive lower confidence.

## Priority Tiers

### Tier 1: Preferred sources

Use these first whenever available:

- official government releases and economic calendars
- Federal Reserve statements, minutes, speeches, and official communications
- Treasury market data and other direct market data sources
- exchange, index, and futures data providers
- company filings, press releases, investor relations pages, and earnings materials
- direct analyst note summaries from credible institutional or top-tier financial sources when the underlying action is clearly attributed

Tier 1 sources carry the most weight for `Facts`.

### Tier 2: High-quality secondary sources

Useful for context and timely synthesis:

- reputable financial news wires
- major business media with attributed reporting
- market data platforms with clear timestamping and instrument detail

Tier 2 sources are acceptable for `Facts` when they are clearly reporting direct, attributable information and no primary source is readily available in the moment.

### Tier 3: Lower-priority commentary

Use cautiously and mostly for soft context:

- opinion articles
- strategy commentary without direct sourcing
- generalized blog summaries
- unattributed media aggregation

Tier 3 sources should rarely drive any important same-day conclusion.

### Tier 4: Weak or non-reliable sources

Do not rely on these for core judgments:

- unsourced social media claims
- rumor-heavy message boards
- copied commentary with no timestamp or attribution
- stale market summaries presented as current

These can appear only in `Uncertainties`, if at all.

## Freshness Rules

Because this skill is about today's Nasdaq close:

- heavily prefer same-day timestamps
- treat overnight sources as time-sensitive and re-check whether the signal still holds
- downgrade older commentary if futures, yields, or premarket leadership have already moved away from it

Freshness matters most for:

- futures
- Treasury yields
- premarket mega-cap tech and semis
- scheduled macro surprises

## Source Conflict Handling

When sources conflict:

1. prefer the more primary source
2. if both are secondary, prefer the more directly attributed one
3. prefer the more recent timestamp
4. prefer the source with clearer instrument-level evidence
5. if conflict remains unresolved, move the item into `Uncertainties` and lower confidence

## Fact / Inference / Uncertainty Rules

Use these definitions consistently:

- `Fact`: confirmed by a credible and sufficiently current source
- `Inference`: reasoned interpretation that connects facts to likely Nasdaq behavior
- `Uncertainty`: unresolved, stale, disputed, ambiguous, or conditional information

Examples:

- "10-year Treasury yields are up 11 bps from the prior close" can be a `Fact`.
- "Higher yields are likely to pressure duration-sensitive tech multiples today" is an `Inference`.
- "A policy headline may expand export controls, but timing and scope remain unclear" is an `Uncertainty`.

## Downgrade Rules

Lower confidence when:

- the most important factor is only supported by Tier 3 or Tier 4 sources
- a major catalyst is inferred but not confirmed
- price action has diverged from the narrative
- the same claim cannot be cross-checked across at least two credible references when it is central to the thesis

## Single-Headline Protection

Do not let one story dominate the conclusion unless:

- it is from a highly reliable source
- it is clearly same-day market-moving
- it is confirmed by actual market reaction in yields, futures, or key stocks

If those conditions are not met, treat the story as context, not a thesis anchor.

## Reporting Requirement

When the evidence base is mixed:

- say which sources are strongest
- say which items remain uncertain
- explain how the sourcing quality affected confidence

The user should be able to tell not only what the conclusion is, but also how trustworthy the evidence stack is.
