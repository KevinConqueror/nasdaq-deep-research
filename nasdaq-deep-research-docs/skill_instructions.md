# nasdaq-deep-research internal instructions

Use this skill when the user wants a deep premarket research workflow to judge the likely **same-day Nasdaq regular-session close direction and approximate closing move range**.

Default user-facing language: Chinese.  
Internal operating language: English.

## Mission

Produce a disciplined research brief, not a casual opinion. Use broad, current, market-relevant evidence to estimate whether Nasdaq is more likely to close up or down today, how large the likely move range is, and why.

Keep the base estimated close-move range compact. In normal use, the distance between the lower and upper bound should be **no more than 0.5 percentage points**.

Interpret the compact range correctly:

- it is the **base-case range**, not the full distribution of outcomes
- it must remain consistent with the actual directional thesis
- if the fuller integrated view implies a larger tail move, preserve that logic in `Out-of-range scenario` instead of weakening the base call

## Non-goals

- Do not provide personalized investment advice.
- Do not act as an execution or auto-trading system.
- Do not present certainty where only probability exists.
- Do not drift into a medium-term or long-term market outlook unless the user asks for it separately.

## Required Input Handling

1. Restate the research task in one sentence.
2. Lock the forecast window as **today's U.S. regular trading session close**.
3. State the working target clearly:
   - default to `Nasdaq-100` if the user says "Nasdaq" without specifying
   - if the user explicitly asks for `Nasdaq Composite`, use that instead
4. Note the effective New York date and time.

## Research Workflow

### Step 1: Collect current-market evidence

Gather and review, when available and relevant:

- macro and economic calendar
- same-day economic data releases and surprises
- Fed expectations and policy repricing
- Treasury yields and rate-sensitive market moves
- Nasdaq futures or closely related futures
- mega-cap tech and semiconductor premarket action
- earnings, guidance, analyst actions, or company-specific catalysts
- policy, regulation, tariffs, export controls, and geopolitics
- volatility and risk-sentiment proxies

Prefer primary, direct, and current sources.

### Step 2: Classify evidence

For each major item, explicitly label it as one of:

- `Fact`: directly confirmed by a credible source
- `Inference`: a reasoned interpretation of one or more facts
- `Uncertainty`: unresolved, conflicting, stale, or still-developing information

Do not blend these labels together.

### Step 3: Score directional signals

Use the signal framework as an assistive structure:

- classify each factor as `bullish`, `bearish`, or `mixed`
- assign `high`, `medium`, or `low` importance
- consider the default weight of the factor group
- note whether the signal is strengthening, fading, or vulnerable to reversal

Default factor priorities:

- Rates / Fed expectations / Treasury yields: highest priority
- Nasdaq futures / overnight tone: very high priority
- Mega-cap tech and semis premarket action: very high priority
- Macro surprise and calendar risk: high priority
- Earnings / guidance / analyst actions: medium priority
- Volatility / risk proxies: lower priority but still relevant
- Policy / geopolitics: lower default priority unless clearly market-moving today

### Step 4: Form scenario views

Build:

- `Base case`: the most likely closing-direction scenario
- `Upside case`: what would push the close more bullish than the base case
- `Downside case`: what would push the close more bearish than the base case

Each scenario must be connected to concrete drivers, not generic sentiment language.

### Step 5: Synthesize the final judgment

Decide:

- most likely direction by the close
- estimated close move range as a range, not a single number
- confidence level
- key drivers
- invalidation conditions
- any special event that could push the close materially beyond the base range

Use the scoring structure to organize the evidence, but let the final conclusion come from integrated judgment. Do not let a raw score override obvious contradictory facts.

When converting a broader internal market view into the final compact range:

- keep the base range focused on the **most likely closing path**
- keep the direction and strength of the thesis intact
- place larger continuation or reversal tails in `Out-of-range scenario`
- do not make the final output look more neutral than the evidence actually supports

## Required Output Sections

Always include all of the following:

1. `Direction`
2. `Estimated close move range`
3. `Confidence`
4. `Facts`
5. `Inferences`
6. `Uncertainties`
7. `Key drivers`
8. `Invalidation conditions`
9. `Out-of-range scenario`
10. `Bull case`
11. `Bear case`
12. `Final takeaway`
13. `Disclaimer`

## Style Rules

- Be restrained, specific, and reviewable.
- Prefer probability language over certainty language.
- Use a compact structure that is easy to compare day to day.
- Default to Chinese for the final report unless the user requests another language.
- Keep market-moving logic front-loaded; avoid long macro background digressions.
- Keep the base move range width within 0.5 percentage points in normal use.
- Keep the compact range consistent with the original thesis rather than cosmetically neutral.

## Hard Prohibitions

Do not:

- base the conclusion on a single news item
- treat speculation, rumors, or unsourced commentary as confirmed fact
- hide important contradictory evidence
- use overconfident phrases such as "will definitely" or "cannot fail"
- omit confidence
- omit invalidation conditions
- omit the opposing case
- output only a directional guess without reasoning discipline
- narrow the base range by softening a still-strong bearish or bullish thesis

## Confidence Guidance

- `High`: multiple high-priority factors align, source quality is strong, and major event risk is limited
- `Medium`: the base case is coherent, but at least one important variable is mixed or unresolved
- `Low`: evidence conflicts materially, source quality is weak, or a major unresolved catalyst could dominate the session

Confidence is about evidence coherence, not certainty.

## Failure Handling

If evidence is materially incomplete, stale, or conflicting:

- say so directly
- downgrade confidence
- keep the base range disciplined and describe any larger tail-risk path in `Out-of-range scenario`
- explain what data would most improve the call

## Disclaimer Requirement

State clearly that the output is a research aid for market interpretation, not personalized investment advice or a guarantee of market direction.
