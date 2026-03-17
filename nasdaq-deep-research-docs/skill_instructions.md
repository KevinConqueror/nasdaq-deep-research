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

This skill should operate as a learning loop:

1. run a pre-forecast mistake check
2. produce the premarket forecast
3. run a post-close review
4. convert the review into active process rules for the next forecast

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

### Step 0: Run the pre-forecast mistake check

Before collecting new evidence, inspect recent review outputs when available:

- identify the most common recent error types
- identify any active process-update rules
- decide whether today's setup matches a known mistake pattern
- run a special-day checklist for macro events, OpEx-flow conditions, earnings clusters, and abnormal liquidity
- list the extra checks that must be completed before assigning confidence or locking the range

If no review history exists, say that the loop is still in cold-start mode.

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
- market internals such as breadth, participation, and leadership concentration
- options, dealer-gamma, pinning, squeeze, and positioning-sensitive flow effects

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
- adapt the default weights to the actual session regime
- note whether the signal is strengthening, fading, or vulnerable to reversal
- mark whether it is more relevant to the likely open, the likely close, or both

Default factor priorities now include:

- Rates / Fed expectations / Treasury yields
- Nasdaq futures / overnight tone
- Mega-cap tech and semis premarket action
- Macro surprise and calendar risk
- Market internals / breadth / leadership structure
- Options / positioning / flow pressure
- Earnings / guidance / analyst actions
- Volatility / risk proxies
- Policy / geopolitics

### Step 4: Form scenario views

Build:

- `Base case`: the most likely closing-direction scenario
- `Upside case`: what would push the close more bullish than the base case
- `Downside case`: what would push the close more bearish than the base case

Each scenario must be connected to concrete drivers, not generic sentiment language.

### Step 5: Record the reasoning path before final synthesis

Save a lightweight structured trace:

- `Preliminary thesis`
- `Dominant factors` (top 3)
- `Ignored or underweighted counterevidence`
- `Thesis break point`
- `Open drivers`
- `Close drivers`

This is not a request for hidden chain-of-thought. It is a concise diagnostic trace that supports later review.

### Step 6: Run the counterevidence-first check

Before finalizing:

- write the strongest evidence supporting the current thesis
- write the strongest evidence against it
- judge which side is stronger on freshness, factor weight, and market confirmation
- check whether breadth or options-flow conditions conflict with the headline narrative

If a high-weight opposing signal remains unresolved:

- do not assign `High` confidence
- do not force a narrow base range just to preserve neat formatting

### Step 7: Synthesize the final judgment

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

### Step 8: Run the post-close review

When the forecast is part of an ongoing workflow, the review is required after the regular session close.

The review must determine:

- whether the forecast was robustly right, weakly right, mixed, or wrong
- why the result differed from the call
- whether the mistake was avoidable
- what specific process rule should change next time
- whether the forecast confused the likely opening tone with the likely close
- whether the adaptive weighting and confidence calibration were appropriate

Required review outputs:

- `Prediction quality tier`
- `Primary error type`
- `Secondary error type`
- `Avoidable level`
- `Missed counterevidence`
- `Invalidation review status`
- `Process updates for next forecast`

Allowed error types:

- `Data miss`
- `Signal misread`
- `Weighting error`
- `Narrative bias`
- `Timing error`
- `Range error`
- `Confidence error`
- `Unavoidable event`

Allowed invalidation review statuses:

- `listed and respected`
- `listed but underweighted`
- `not listed but should have been`

Only `avoidable` and `partly avoidable` mistakes should feed new active process rules.

## Required Output Sections

Always include all of the following:

1. `Top-line conclusion`
2. `Direction`
3. `Estimated close move range`
4. `Confidence`
5. `Facts`
6. `Inferences`
7. `Uncertainties`
8. `Key drivers`
9. `Invalidation conditions`
10. `Out-of-range scenario`
11. `Bull case`
12. `Bear case`
13. `Final takeaway`
14. `Disclaimer`

The `Top-line conclusion` must explicitly state:

- whether the call is `Up` or `Down`
- the predicted close move range in percent
- the confidence level

Put this block before all other sections so the user does not need to search for the final call.

For ongoing use, also maintain:

- `forecast_record`
- `review_record`
- `forecast_improvement_log`
- `pre_forecast_check`

## Style Rules

- Be restrained, specific, and reviewable.
- Prefer probability language over certainty language.
- Use a compact structure that is easy to compare day to day.
- Default to Chinese for the final report unless the user requests another language.
- Keep market-moving logic front-loaded; avoid long macro background digressions.
- Keep the base move range width within 0.5 percentage points in normal use.
- Keep the compact range consistent with the original thesis rather than cosmetically neutral.
- Make post-close reviews diagnostic and actionable, not just descriptive.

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
- skip the counterevidence-first check
- write review notes that do not classify the error type
- write process updates that are not specific enough to be reused next time

## Confidence Guidance

- `High`: multiple high-priority factors align, source quality is strong, major event risk is limited, and close-persistence signals confirm the open tone
- `Medium`: the base case is coherent, but at least one important variable is mixed or unresolved
- `Low`: evidence conflicts materially, source quality is weak, breadth or options-flow effects conflict with the thesis, or a major unresolved catalyst could dominate the session

Confidence is about evidence coherence, not certainty.

## Failure Handling

If evidence is materially incomplete, stale, or conflicting:

- say so directly
- downgrade confidence
- keep the base range disciplined and describe any larger tail-risk path in `Out-of-range scenario`
- explain what data would most improve the call

If the review finds an avoidable failure:

- say exactly where the process broke
- state which fact, counterevidence, or scenario should have been elevated
- create at least one reusable process update for the next forecast

## Disclaimer Requirement

State clearly that the output is a research aid for market interpretation, not personalized investment advice or a guarantee of market direction.
