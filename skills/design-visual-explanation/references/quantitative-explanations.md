# Quantitative explanations

Use this reference when quantities, comparisons, distributions, or uncertainty determine the reader's conclusion. Establish what the numbers mean before selecting their visual encoding.

## Define the comparison before the chart

For each consequential quantity, identify the measure, unit, population, time basis, aggregation, and denominator where applicable. Record whether it is an observation, estimate, forecast, target, or example. These distinctions need not become a verbose data dictionary in the output, but they must survive the handoff.

Check that compared values answer the same question. Total activity and activity per participant are both legitimate measures; neither is interchangeable with the other. A change in total can reflect a changed population as well as a changed rate. Different periods or measurement definitions may prevent a direct ranking.

If the task asks for a derived quantity, compute it only from compatible inputs and label the derivation. Do not infer missing counts from rounded percentages when several counts could fit. A source's approximation should not become a more precise label because the chart has room for decimals.

## Keep the direction of conditional percentages

Restate a consequential conditional percentage as “Among [reference group], what share [has the property]?” Match that reference group to the reader's question and the proposed headline. “Among faulty parts, the share flagged” and “among flagged parts, the share faulty” refer to the same intersection but different denominators; one percentage does not in general answer both questions.

When the requested direction differs from a supplied percentage, identify the intersection that forms the numerator and the complete reference group that forms the denominator. Use compatible joint counts or rates with enough information to determine that ratio. A count table with explicit row and column totals, or a subset view that brings the required groups together, can make the operation visible. Do not force a particular form or a complete table when a labeled fraction already answers the question.

If the supplied information does not determine the requested ratio, name the missing information rather than reusing the reverse percentage. Do not combine incompatible populations, periods, or category definitions to fill the gap. When rates support an illustrative “per 1,000” explanation, label that population as hypothetical, preserve source precision, and do not present it as an observed sample size. A zero denominator makes the conditional share undefined, not zero.

## Keep odds ratios distinct from risk ratios

For a binary event, risk is the proportion with the event, **p**; odds are **p / (1 − p)**. A risk ratio (RR) compares probabilities, while an odds ratio (OR) compares odds. An OR of 2 does not generally mean “twice as likely” or “100% higher risk.” Keep the source's measure, event, comparison direction, period, adjustment and uncertainty explicit in headlines, labels and estimate rows. An odds-only forest plot can be valid; do not replace its measure merely because risks may be more familiar.

If the reader needs event probabilities, use supported group risks or an applicable conversion. For a simple two-group comparison with an estimable OR and a compatible comparator risk **0 < p₀ < 1**, use **p₁ = OR × p₀ / (1 − p₀ + OR × p₀)**; **RR = p₁ / p₀** when p₀ is nonzero. Preserve whether the baseline is observed or assumed, and its population and time horizon. An adjusted OR and an overall event rate are not automatically compatible. Do not infer population risks from sampled case/control fractions; retain the source's study-design and model-based interpretation. Missing baseline or method leaves that probability view unresolved, not permission to invent one. Transforming interval endpoints with a fixed baseline does not include uncertainty in that baseline.

## Worked example: larger odds are not the same risk multiplier

An invented same-month record reports delays on **20 of 100 A deliveries** and **40 of 100 B deliveries**. The observed risks are **A: 20%, B: 40%**, and the corresponding odds are **20/80 = 1/4** and **40/60 = 2/3**. For B versus A, **OR = (2/3) / (1/4) = 8/3 ≈ 2.67**. The observed **RR is 2**, and the risk difference is **20 percentage points**. “B deliveries were 2.67 times as likely to be delayed” misreads the OR.

For the probability question, show **40% versus 20%**, with the corresponding groups and period. For the odds question, “B had about 2.67 times A's odds of recorded delay” preserves the measure. Retain supplied uncertainty and use **1** as the no-difference reference on a ratio-valued axis; do not put an OR on a percentage-probability scale. Neither description establishes that choosing B causes delays.

## Choose an encoding for the required judgment

| Reader needs to see | Candidate structure | Preserve or check |
| --- | --- | --- |
| Rank or compare magnitudes | Aligned dots or bars | Shared units and scale; sort only when meaningful order is not lost. |
| Retrieve exact values | Table or directly labeled marks | Appropriate precision and enough context to interpret each value. |
| Follow change over time | Lines, points, or interval summaries | Actual time spacing, gaps, changing definitions, and observed versus projected segments. |
| Compare variation | Raw points, distributions, quantiles, interval summaries | What each mark summarizes and what detail aggregation removes. |
| Compare paired observations | Connected pairs or change values | Which observations belong together; marginal summaries alone may hide individual change. |
| Show parts of a whole | Partitioned bars, fractions, table | A defined whole, compatible units, and exclusive parts if the display implies a partition. |

Aligned positions often suit precise comparisons. That does not make every other form a defect: a part-to-whole view can answer a different question, and a small table may serve exact lookup better than a chart.

When bar length encodes magnitude, define a meaningful zero baseline. A truncated bar silently changes the represented ratio. A dot plot or line chart may use a restricted range when clearly labeled and appropriate to the task; “all axes start at zero” is not a general rule. Logarithmic scales need explicit labeling and a reason tied to relative or multiplicative differences.

Do not use area, volume, or width casually for emphasis when it also appears to encode a number. If area carries value, doubling a symbol's radius quadruples its area. A qualitative flow should not acquire unsupported quantitative widths. Keep decorative emphasis separate from measured magnitude.

## Match entities before drawing change

For “How did the same entities change?”, match on a source-backed identifier and compare the two values for each matched entity. Connect only verified pairs, never equal ranks or row positions. Label the number of matched pairs and keep unmatched observations apart if they matter. Equal sample sizes do not establish matching, and complete pairs need not represent everyone measured. If pairing is unavailable, show each period's observed summary without calling its difference individual change.

In an invented machine-score record, **A: 60 → 65**, **B: 70 → 74**, **C: 95 before only**, and **D: 50 after only**. The means of the three available scores per period fall **75 → 63**, but the average change for matched machines **A and B** is **+4.5 points**. Use two connected pairs or two change marks for the matched question. A period-summary view may keep 75 and 63, with the changing roster explicit. Neither result attributes the change to an intervention.

## Read stacked components between their boundaries

In an ordinary nonnegative additive stack, a component's amount is the difference between its upper and lower boundaries in axis units, not its upper boundary's value. An upper edge can rise while that component shrinks because the components below it grew. Identify the layer and both boundaries before describing its trend. For a zero-based stack covering the whole, the outer top edge represents the total; an interior boundary represents only the subtotal below it. Do not transfer either reading to one component.

For an invented two-period count, **A: 30 → 80** and **B: 50 → 40**, with A below B, B's upper edge rises **80 → 120**. Yet B falls **50 → 40**, or **20%**. “The total grew 50%” is true; “B grew 50%” is not. To explain B's change, use its component values, with associated labels, a separate series view, or another suitable comparison. Keep the stack when total and composition are the task; a shared baseline for every layer is not mandatory.

Preserve what thickness represents: a 100% stack shows shares, not original amounts, and cannot recover those amounts without totals. Centered or diverging stacks need their own stated offset and sign conventions; do not assume their top edge is the net total. Read calibrated values rather than treating raw pixel distances on a transformed axis as amounts. When source values or boundaries are unavailable, retain that limit instead of inventing a component change.

## Keep independent axes from implying a common comparison

Before overlaying quantities, identify each series' unit and axis. Independently chosen ranges can change which line appears higher, where connecting segments cross, and their apparent slopes without changing the data. Do not use those screen relationships to establish equality, overtaking, relative magnitude, or faster growth. Define whether growth means an absolute change or a relative change over the same period, and calculate it from compatible values.

Match the repair to the question: a shared scale for comparable magnitudes, aligned separate panels for distinct quantities, or a stated common-base index for relative change. An index removes original magnitude information; retain the base period and do not index a zero baseline or a measure for which ratios have no useful meaning. Do not silently change the question to make the lines comparable.

A secondary axis can be legitimate. A fixed unit conversion of one measure, such as Celsius to Fahrenheit, must map corresponding values to the same positions across the displayed range. For independent quantities retained to show timing, make series-to-axis association and units explicit and keep the conclusion within that task. Merely adding axis labels does not repair a false magnitude headline. Visual alignment alone establishes neither a statistical association nor causation; changing a positive linear display scale does not change the data's correlation coefficient.

## Worked example: a crossover made by the scale

An invented record gives **A: 40 then 60 orders** and **B: 900 then 700 orders**, over the same two months. With linear ranges **0–100 for A** and **0–1,000 for B**, their fractional heights above the bottom are **0.40 → 0.60** and **0.90 → 0.70**. Change only B's range to **0–2,000** and its heights become **0.45 → 0.35**: the connecting segments now cross, although A has fewer orders at both observations. Do not headline this “A overtook B.” A shared order scale or an explicit value comparison preserves the magnitude question; “A rose while B fell” describes the recorded changes. The segments do not establish what happened between the observations.

As a control, one temperature series with matched **0–100°C** and **32–212°F** axes has a fixed conversion, **°F = 1.8 × °C + 32**. Corresponding ticks, including **50°C = 122°F**, occupy the same positions. This is not two independently scaled series and does not need to be rejected for having a second axis.

## Match a log scale to a ratio question

Prefer a linear display when readers need differences in the original units. A clearly labeled ordinary positive log axis can be useful when readers need to compare proportional changes across different magnitudes. Equal vertical distances represent equal ratios, not equal additions. Label ticks in the original units and state the comparison in words rather than assuming the reader will infer it from the grid.

An invented record gives comparable counts in three equally spaced months: **10 → 20 → 40**, the two rises are equally tall on a log axis because both are doublings. For “How many more than in the previous month?”, show **+10 and +20** with a linear difference display or direct labels, not equal additions inferred from the line. An observed zero or negative value does not fit a positive log axis; preserve it in a linear view or a companion table when relevant. Do not replace it with a convenient positive number or let a positive-only subset masquerade as the whole record.

## Keep a base-100 comparison about change

For comparable counts or other quantities with a meaningful zero and a positive base value, a base-100 value is 100 times the observation divided by that series' value in the stated base period. Use the same base period for cross-series comparisons; retain each denominator in the handoff, and label the display with the period and “= 100.” Do not quietly use each series' first available date when they differ. If data do not support a shared base, show original units or state the different windows rather than treating them as equivalent.

For invented monthly visits, Oak goes from **100 to 150** and Pine from **400 to 480**. With January = 100, their February indices are **150 and 120**. “Oak grew more in percentage terms” is supported (**+50% vs +20%**); “Oak had more visits” and “Oak added more visits” are not. If the reader also needs volume or absolute additions, keep raw counts or changes available alongside the index instead of asking the index to answer both questions.

## Keep successive percentage changes on their own bases

For a first-to-last change, distinguish consecutive period growth rates from additive contributions. When each rate describes the same comparable quantity relative to its immediately preceding value, combine the growth factors: **(1 + r₁) × (1 + r₂) × … − 1**, with rates written as fractions. Adding the percentages generally gives the wrong net change because their bases differ. For an ordinary unadjusted series, compatible first and last values also give **last / first − 1**, with a nonzero first value and a meaningful ratio interpretation.

Retain each rate's period and definition. Do not chain overlapping year-over-year rates or treat annualized rates as actual changes over their shorter reporting intervals. Missing periods, changed definitions, and rounded rates can prevent an exact reconstruction. Source-adjusted growth may deliberately differ from raw endpoint change; preserve that distinction rather than overriding the source method.

For an invented comparable activity index, **100 → 120 → 96** gives successive changes of **+20% and −20%**, but the last observation is **4% below the first**, not unchanged. A level view can show those three readings. An additive waterfall can instead use the **+20 and −24 index-point changes**; stacking +20% and −20% as if they shared the original base would give a false endpoint. A chart only comparing the two period rates may keep both correct labels without adding a net summary. Percentage-point changes in a percentage-valued series are additive differences, not these relative growth factors. Explicit contributions on a common reference can also add; retain that definition instead of relabeling them as consecutive growth rates.

## Anchor waterfall changes to adjacent totals

Use a waterfall when the reader needs to follow signed, additive contributions from a start level to an end level in the same unit. Compute the level before and after each contribution. Draw each change between those two levels on one value scale; draw a start, subtotal, or end shown as a magnitude bar from zero, not as another change. If the data don't support a full reconciliation, identify the missing contribution or use a form that doesn't imply one.

An invented stock count starts at **80 boxes**, receives **30**, ships **15**, and receives **5** more. The successive levels are **80 → 110 → 95 → 100 boxes**. The shipment mark spans **110 to 95**, not **100 to 85** or zero to 15. Those intervals have the same size, but only the first shows where the shipment took the count. Any intermediate subtotal should read 95 and anchor at zero if shown as a total bar. When the task is only to compare quantities received and shipped, a signed bar chart can be simpler and need not show the running levels.

## Make close comparisons readable

When close bars and coarse ticks leave needed values or differences to estimation, specify source-backed labels near the relevant bar ends, clearly associated with category and series. Keep the zero baseline for magnitude bars; finer ticks alone may not resolve the task.

Use consistent units and enough supported precision to preserve the relevant distinction. Compute differences before display rounding when underlying values are available. Do not invent digits from rounded sources or call their difference exact. For “by how much?”, consider a signed difference with its direction and unit explicit. Percentage-point differences are not relative percentage changes; a relative change needs an explicit, nonzero reference. A descriptive gap alone establishes neither significance nor practical importance.

At the intended size, reserve room for labels without colliding with neighbors, uncertainty marks, or plot boundaries. For crowded displays, prefer selected comparison labels or an associated value table over tiny text. Preserve needed values in requested static and nonvisual versions. Broad-pattern tasks and displays with adequate associated values do not require every mark labeled.

## Separate subgroup performance from population mix

When a comparison could depend on changing subgroup composition, keep three questions separate: what happened across the observed population, what happened within comparable subgroups, and what a comparison under a specified common mix would show. A higher overall rate need not mean higher rates in each subgroup; a subgroup advantage need not imply a higher observed overall rate.

For compatible, mutually exclusive groups covering the stated population, recover the overall proportion as total events divided by total eligible observations. Retain supplied subgroup numerators and denominators alongside their percentages. The denominator shares are the weights; an unweighted mean of subgroup percentages answers a different question unless the denominators are equal. Check that group definitions and coverage match across the compared periods or options. Compatible subgroup proportions and their denominator shares can also determine the pooled proportion without absolute counts. Overlapping groups, missing weights, or rounded rates alone may prevent reconstructing a precise total.

When the task needs the explanation for an aggregate/subgroup disagreement, align the same subgroup rows across the compared options, retain their counts and rates, and show the overall row separately. Make unequal denominator shares visible with labeled counts, a companion composition view, or another explicit cue. Do not silently replace the reported overall rate with the average subgroup rate. A correctly scoped overall summary remains valid for its own question; do not force subgroup detail into every summary.

A common-mix comparison is optional and requires stated, justified weights applied to the same groups on both sides. Label it as standardized to that mix, distinct from observed totals. Do not invent a missing subgroup rate or give an empty subgroup a zero rate. A numerical reversal does not establish cause, and splitting by more variables is not automatically a better causal analysis. Explain the descriptive pattern; defer causal attribution when the source does not justify the grouping or adjustment.

## Worked example: higher in each group, lower overall

An invented delivery record compares two services during the same period. “On time” uses the same definition, and the two route groups partition each service's deliveries.

| Route group | Service A on time / deliveries | Service B on time / deliveries |
| --- | ---: | ---: |
| Local | 9/10 = 90% | 80/100 = 80% |
| Remote | 60/100 = 60% | 5/10 = 50% |
| Overall | 69/110 ≈ 62.7% | 85/110 ≈ 77.3% |

A has the higher rate in both route groups, but most of A's deliveries are remote while most of B's are local. For “Why do the rankings disagree?”, propose aligned subgroup rows with the counts above, plus an overall row and the contrasting route mix. The overall percentages are weighted by **10/110 and 100/110** for A, in the opposite order for B. Averaging the two subgroup rates would give **75% and 65%**, not the observed overall percentages.

For a specifically requested illustrative 50/50 local/remote mix, those **75% and 65%** are valid standardized comparisons; label the assumed mix rather than claiming either was observed. For “What share of each service's actual deliveries arrived on time?”, **62.7% versus 77.3%** is the relevant descriptive answer. Neither view alone proves that changing service would cause a delivery to be on time.

## Do not pool medians or percentiles by averaging them

Distinguish a percentile of all observations from a summary of group percentiles. A median or 95th percentile is a position in an ordered distribution, not an additive quantity. Neither an unweighted average nor an average weighted by group counts generally recovers the pooled percentile. The denominator-weighting rule for proportions above must not be transferred to percentiles.

For a requested overall percentile, use compatible underlying observations or a distribution representation that supports combining them. Preserve units, coverage, observation weights, and the source's percentile definition; do not double-count overlapping groups. A combined histogram can support an estimate, but its resolution and estimation method limit precision. When only group percentiles and counts are supplied, do not invent a pooled value. Show the available group values with their scope, or identify the distribution data needed for the requested total. A separately supplied overall percentile need not be discarded merely because its raw data is unavailable.

## Worked example: medians do not combine like means

An invented record supplies all waits in minutes from two nonoverlapping desks in the same period: **A: 1, 2, 3** and **B: 10, 20, 30, 40, 50**. Define the median as the middle ordered value, averaging the two central values for an even count. The desk medians are **2 and 30**. Their unweighted average is **16**; weighting by counts gives **(3 × 2 + 5 × 30) / 8 = 19.5**. Neither is the pooled median: the eight ordered waits have central values **10 and 20**, giving **15 minutes**. For an all-waits question, label that pooled value and its population, optionally retaining the desk values separately.

A control chart comparing **each desk's median** can validly show 2 and 30 without an overall value. An explicitly requested average of desk medians is also a different, legitimate summary, not the median across all waits. If B instead had waits **4, 5, 30, 40, 50**, its count and median would be unchanged, but the pooled median would be **4.5 minutes**. Counts and medians alone therefore do not determine the answer. Keep the stated median convention; do not impose it on every source's percentile calculation.

## Preserve histogram bin widths and density

For a histogram on a linear numeric axis, retain the source's bin boundaries and say whether height represents count, share, or density. With unequal bin widths, raw count heights give wider intervals extra area unrelated to their counts. When area is meant to represent count or share, use count divided by bin width, or count divided by both the represented population size and bin width. Label the vertical units accordingly, such as “observations per minute” or “probability density per minute.” Density height is not the probability of that interval; height times width gives its count or share. A probability density can exceed one.

Keep the distinction between “which interval contains more observations?” and “where are observations more concentrated per unit?” A table or equal-width categorical bars labeled with the original intervals can answer the first without claiming a continuous density shape. Equal-width count histograms are also legitimate. Do not prescribe density for every count comparison or treat these alternatives as defective merely because their heights are counts.

Do not split supplied grouped counts into new bins without evidence for the split. Preserve endpoint inclusion, coverage, excluded observations, and the population used for normalization where relevant. Density calculations require positive finite widths, and probability normalization also requires a nonzero represented total; do not invent values for unknown or open-ended widths. The height-times-width check here assumes linear coordinates; transformed axes need an explicit account of which variable the density describes rather than a screen-area shortcut.

## Worked example: equal counts, unequal intervals

An invented record of **40 waits** reports **20 in [0, 10) minutes** and **20 in [10, 30] minutes**. Brackets include an endpoint and parentheses exclude it. For a numeric-axis histogram whose area represents count, use heights **2 and 1 observations per minute**, respectively. Each rectangle then has area 20. Probability-density heights are **0.05 and 0.025 per minute**, giving shares 0.5 and 0.5 after multiplying by widths 10 and 20. Equal count heights across these unequal widths would give the second interval twice the area despite equal counts.

For “How many waits fell in each reported interval?”, a table showing **20 and 20** is sufficient. Do not invent the counts for 10–20 and 20–30 minutes to force equal-width bins. The grouped record does not reveal that split or the individual wait times.

## Preserve variation and uncertainty

Determine whether an interval describes variation among observations, uncertainty about a parameter, or a range of future outcomes. These answer different questions. Name the interval type and level when supplied; otherwise retain the source's wording and flag the missing definition. Do not relabel an unexplained range as a confidence interval.

Show the distribution when its shape, tails, or subgroups are necessary to the question. A mean is not a typical individual in every distribution. Conversely, a simple labeled estimate can suffice when the task only asks for that reported estimate and no stronger inference is invited.

When comparing estimates, a visually larger center is not by itself an established difference in the underlying populations. An interval-overlap shortcut is not a substitute for the relevant comparison or statistical analysis. Keep limitations near a headline that would otherwise imply certainty.

If uncertainty is absent from the source, identify that limitation rather than fabricating error bars or declaring the value false.

## Distinguish an unresolved difference from equality

For an estimated comparison, preserve the direction, units, interval type and level, and the value meaning no difference: usually 0 for a difference and 1 for a ratio. An interval containing that value does not establish exact equality, no effect, or a practically negligible difference. Keep the point estimate and uncertainty visible rather than replacing them with a zero mark or an “equal” badge. A faithful account of equal observed values is different from a claim about the underlying populations.

If practical importance is the question, use a meaningful-difference threshold or band only when the source supplies and justifies it. Show the interval in relation to that band with the same units and comparison direction. Do not invent a threshold, relabel a non-significant result as formal equivalence, or recompute a test from separate error bars. Preserve a supplied equivalence analysis within its stated method and assumptions. Lack of a direction claim must not obscure what the interval does or does not exclude.

## Worked example: an inconclusive queue comparison

An invented analysis estimates **new − old mean waiting time: +2 minutes**, with a **95% confidence interval from −3 to +7 minutes**. A proposed headline “The queues have equal waiting times” goes beyond that result. A difference mark with the reported interval and zero reference can instead say “Estimated wait is 2 minutes longer; the interval spans shorter and longer waits.” This is not a probability statement that the true difference has a 95% chance of lying in this particular interval.

If the source also defines differences within **±1 minute** as practically small, this wide interval extends beyond that band in both directions. It does not support calling the difference negligible. A separate source analysis reporting **+0.1 minute, 95% confidence interval −0.2 to +0.4**, wholly inside the same band, can be described as “The reported interval lies within the source's ±1-minute practical band.” Keep its interval level and method; this geometric statement alone is not a new formal-equivalence test or proof of exact zero. If no practical band is supplied, show the estimate and interval without inventing one.

## Compare effects, not their significance badges

A result crossing a significance threshold in one group or study and not another does not by itself establish that the effects differ. Keep each estimate's own comparison with its null separate from the comparison between estimates. Different precision can produce different significance labels even when the point estimates are identical. Matching significance labels likewise do not establish equal effects or a successful replication.

When a headline claims a stronger effect in one group, a change in the effect, or a contradiction between studies, look for the source's direct contrast or relevant interaction analysis. Preserve its units, direction, uncertainty and scope. Do not construct that analysis from badges, interval overlap, or an unsupported independence assumption: estimates can share participants or a control group. If the needed comparison is absent, show the available estimates and name that limit rather than inventing a between-group conclusion. A descriptive comparison of reported point estimates, or a faithful listing of each source's significance result, need not become a new inferential analysis.

## Worked example: same estimates, different badges

An invented report gives two studies' estimated mean time saved: **A: +6 minutes, 95% confidence interval 2 to 10**, and **B: +6 minutes, 95% confidence interval −2 to 14**. Its stated decision rule labels a result significant when that interval excludes zero. Only A meets the rule. A green “works” badge for A and a grey “no effect” badge for B would imply more than the report supports; “A has the stronger effect” is not established by those labels either.

Use comparable estimate rows or another suitable form retaining both intervals and the same time-saving direction. The reported point estimates match, but that does not establish equal underlying effects. A narrowly worded “Only A met the report's significance criterion” can be accurate without claiming only A has an effect. If the reader asks whether the effects differ, preserve a supplied direct comparison or state that the badges do not answer it. Do not replace this uncertainty with an automatic claim that the studies agree or conflict.

## Separate totals to date from activity in each period

Establish whether a time series records activity during each interval, a running total since a stated start, a rolling-window summary, or a point-in-time balance. Preserve that meaning in labels and the headline. A rising cumulative total does not establish rising daily activity: positive additions can shrink while the total continues upward. Use totals to date for accumulated progress and period amounts or rates for the pace question; neither view is universally preferable.

For a compatible running total, subtract the earlier boundary value from the later one to recover the amount added over that interval. Retain the start boundary, end boundary, and source definition. Do not assume the first displayed value began at zero, add cumulative snapshots together as if they were disjoint periods, or treat a multi-day difference as one day's activity. When the question concerns pace across unequal durations, a supported amount divided by elapsed time gives an interval-average rate, not the unobserved daily pattern.

Check resets, corrections, and changes in coverage before interpreting differences as new events. A negative difference can reflect a revision or a legitimately signed net measure; do not silently clamp it to zero. A changing rolling-window total is not a running total, and a balance change is not necessarily gross inflow. If the definitions or required boundary values are missing, state what cannot be recovered rather than inventing period values.

## Worked example: a rising total with slowing additions

An invented campaign records cumulative registrations since launch at the same daily closing time: **day 0: 0, day 1: 60, day 2: 100, day 3: 120**. The compatible, unrevised record implies **60, 40, and 20 new registrations** in the three daily intervals. For “Is daily registration increasing?”, show those interval values and say it decreased over these days. The fact that the cumulative curve rises does not by itself answer that question. Summing its four snapshots to **280** would count earlier registrations repeatedly, not recover campaign registrations.

For “How many registrations have accumulated by day 3?”, the correctly labeled **120 since launch** is sufficient; do not force a daily view. If only day 1's **60** and day 3's **120** are available, the difference establishes **60 over two days**, averaging **30 per day**, but does not establish **30 on each day**. If the series instead reports current active members or the last seven days' registrations, do not apply the running-total interpretation without the relevant accounting or window definition.

## Preserve missingness as part of the evidence

Keep observed zero, unavailable observations, and source-supplied estimates distinct. Preserve the source’s meaning for blanks or status codes; do not assign one when it is unknown. Establish the relevant categories or expected observation schedule from the source; missing records may omit a category or timestamp altogether, not merely contain an empty value. Retain their place in a requested complete comparison instead of silently closing the gap. Do not infer a failed observation from irregular spacing alone: event-driven sampling and periods outside the stated coverage can be legitimate. Preserve actual time spacing when elapsed time matters.

Make the missingness recoverable in the proposed display or clearly associated text. An absent bar can look like a measured zero; use a clearly associated “not available” label, status row, or another explicit distinction rather than inventing a height. For a line, distinguish observed points from a connector across unobserved time. A gap, an annotated connector, or a separate estimate can suit different tasks; do not mandate breaks everywhere. If the source supplies imputed values, identify them and their method when known without presenting them as observations. Do not fill gaps just to make a smooth chart or invent why data is missing. Keep isolated observations recoverable when no line segment connects them.

Scope conclusions and derived summaries to the available evidence. An average of available observations is not automatically the full-period average; preserve its denominator and coverage when used. Missingness need not invalidate a correctly scoped reported value. Avoid a headline that implies complete coverage when missing observations could change its answer.

## Worked example: a missing reading is not a zero

An invented daily record specifies **Monday: 12 visits, Tuesday: unavailable after a logging failure, Wednesday: 0 visits, Thursday: 18 visits**. A complete daily comparison should retain Tuesday with “not available” and Wednesday with “0”; neither deleting Tuesday nor drawing both as unlabeled zero-height bars preserves that distinction. If a line is chosen, keep the daily spacing and distinguish any bridge over Tuesday from measured values. The available-day mean is **10 visits over three recorded days**, not an established four-day mean.

A control source records only irregular inspection dates and specifies no daily schedule. Keep those dates; do not manufacture missing daily observations or diagnose a logging failure. A captioned line that only joins recorded inspections can be legitimate when it does not claim measurements between them.

## Worked example: rate versus count

Invented survey results show that **18 of 60** visitors used an audio guide in the morning, versus **12 of 20** in the afternoon.

For “When was uptake higher?”, the relevant comparison is **30% versus 60%**, with the counts retained. Recommend two aligned rate marks and labels “18/60 visitors” and “12/20 visitors.” A headline can say “A larger share used the guide in the afternoon in this survey.” The sample does not by itself establish a persistent time-of-day effect.

For “When were more guides used?”, the relevant values are **18 versus 12**. A count chart is correct. It becomes misleading only if the explanation uses that count comparison to claim a higher uptake rate. The form follows the question, not a blanket preference for normalization.

## Worked example: close test and control bars

An invented report gives comparable rates of **42.1% for control** and **42.4% for test**. With zero-based bars and 10-point ticks, label those reported values near the bar ends; if the task asks for the gap, add “Reported test − control difference: +0.3 percentage points.” Whole-percent labels would hide it. No uncertainty analysis is supplied, so do not claim a proven improvement.

## Worked example: which group does the percentage describe?

In an invented inspection of **1,000 parts**, **100 are faulty** and **900 are sound**. The inspection flags **90 faulty** and **90 sound** parts. These categories cover the same inspected batch.

| Actual condition | Flagged | Not flagged | Total |
| --- | ---: | ---: | ---: |
| Faulty | 90 | 10 | 100 |
| Sound | 90 | 810 | 900 |
| Total | 180 | 820 | 1,000 |

For “What share of faulty parts were flagged?”, use **90/100 = 90%**. For “What share of flagged parts were faulty?”, bring both flagged groups into the denominator: **90/(90 + 90) = 50%**. A brief for the second question can highlight the flagged column and label “90 of 180 flagged parts were faulty in this batch.” Showing only the 90 faulty parts as the reference group would omit half the denominator.

A correctly labeled explanation of the first question need not also teach the second. If only “90% of faulty parts were flagged” were supplied, it would not establish the share faulty among all flagged parts. Preserve that limit rather than inventing the sound-part counts.

## Basis and limits

- [D3 log-scale documentation](https://d3js.org/d3-scale/log) describes the logarithmic position transform and its domain restriction. [ONS axis guidance](https://service-manual.ons.gov.uk/data-visualisation/guidance/axes-and-gridlines) explains why linear scales are usually easier to read. The monthly-count contrast checks the arithmetic, not reader performance.

- [NIST's analysis of paired observations](https://www.itl.nist.gov/div898/handbook/prc/section3/prc311.htm) defines a paired difference using corresponding measurements. The machine scores are invented; they do not establish causal effects or reader comprehension.

- [BLS CPI concepts](https://www.bls.gov/opub/hom/cpi/concepts.htm) distinguishes a change since the base period from a comparison of absolute price levels. [BLS rebasing guidance](https://www.bls.gov/cpi/factsheets/rebasing.htm) explains what changing the reference period preserves. These sources motivate the distinction; the visit counts are invented and do not measure reader comprehension.

- [Diagram Design’s waterfall reference](https://github.com/cathrynlavery/diagram-design/blob/d74d8c2d0c78a9e1efd43137f6a9a51182a8b5f0/skills/diagram-design/references/type-waterfall.md) inspired checking a floating change against its before-and-after totals. The example here is original and does not adopt the upstream renderer, markup, or layout rules.
- [Cochrane Handbook chapter 6](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-06), sections 6.4.1.1–3, distinguishes risks, odds and their ratios. [Chapter 15](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-15), section 15.4.4, requires comparator risk for conversion and identifies baseline-uncertainty limits. [A Most Odd Ratio](https://pmc.ncbi.nlm.nih.gov/articles/PMC5253299/) discusses design-dependent interpretation and model-based probabilities. These support preserving measure and scope, not a universal conversion rule or measured benefit of this skill. The delay examples are original arithmetic controls.

- [Gelman and Stern, The Difference Between “Significant” and “Not Significant” Is Not Itself Statistically Significant](https://sites.stat.columbia.edu/gelman/research/published/signif4.pdf) distinguishes separate significance decisions from the comparison between effects. [Coulson et al.'s two interpretation studies](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2010.00026/full) found that displaying confidence intervals alone did not reliably prevent this mistake; low survey response rates limit generalization. These motivate preserving the comparison's meaning, not a prescribed threshold or a measured improvement in this skill. The time-saving examples are original teaching controls.

- [U.S. Census reporting standard E2](https://www.census.gov/about/policies/quality/standards/standarde2.html) distinguishes an inconclusive comparison from equality of estimated population quantities. [Greenland et al.'s interpretation guide](https://pmc.ncbi.nlm.nih.gov/articles/PMC4877414/) distinguishes null compatibility, effect size, and uncertainty under the analysis assumptions. These support careful claim wording, not a universal confidence level, equivalence procedure, or measured benefit of this skill. The queue examples and proposed display are original teaching material.

- [D3 stack documentation](https://d3js.org/d3-shape/stack) defines layer boundaries and distinguishes stack offsets. [Datawrapper's area-chart guidance](https://www.datawrapper.de/academy/what-to-consider-when-creating-area-charts) discusses total/composition and individual-series tasks. The two-period example is original arithmetic, not measured model behavior or reader comprehension; neither tool is required.

- [BLS percent-change guidance](https://www.bls.gov/cpi/factsheets/calculating-percent-changes.htm) distinguishes endpoint change from the sum of monthly rates. [Bank of England growth-rate documentation](https://www.bankofengland.co.uk/statistics/details/further-details-about-changes-flows-growth-rates-data) compounds successive rates and explains why adjusted growth can differ from raw endpoint changes. The activity-index example is original arithmetic, not a model or reader-comprehension evaluation.

- [Prometheus histogram and summary guidance](https://prometheus.io/docs/practices/histograms/) documents why averaging precomputed quantiles does not generally recover a service-wide percentile and distinguishes histogram estimates. [NIST's percentile reference](https://www.itl.nist.gov/div898/handbook/prc/section2/prc262.htm) describes ordered observations and differing percentile conventions. The desk-wait counterexamples are original arithmetic controls, not a model-behavior or reader-comprehension evaluation.

- [ONS's December 2025 public-finance bulletin](https://www.ons.gov.uk/economy/governmentpublicsectorandtaxes/publicsectorfinance/bulletins/publicsectorfinances/december2025) distinguishes a month's borrowing from the cumulative financial-year amount and compares matched periods. [WHO's case-dashboard notes](https://data.who.int/dashboards/COVID19/cases?n=c) document reporting intervals and retrospective corrections that can produce spikes or negative values. These are real reporting examples motivating the distinction, not evaluations of this skill or a requirement to use either domain's chart format.

- [ONS's dual-axis examples](https://digitalblog.ons.gov.uk/2019/07/03/dueling-with-axis-the-problems-with-dual-axis-charts/) demonstrate misleading magnitude and growth readings. [Datawrapper's dual-axis guide](https://www.datawrapper.de/blog/dual-axis-charts-guide) discusses task-sensitive alternatives and legitimate uses. [Matplotlib's secondary-axis documentation](https://matplotlib.org/stable/gallery/subplots_axes_and_figures/secondary_axis.html) distinguishes linked conversions from independent scales. These motivate the checks; they do not evaluate this skill or require a plotting library.

- [Pearl, Understanding Simpson's Paradox](https://ftp.cs.ucla.edu/pub/stat_ser/r414.pdf) separates association reversal from causal interpretation; it does not license automatic subgroup adjustment. [CDC's age-adjustment definition](https://www.cdc.gov/nchs/hus/sources-definitions/age-adjustment.htm) illustrates a common reference distribution and why standardized rates must be distinguished from observed rates. The delivery example is an original arithmetic illustration, not a causal or reader-comprehension study.

- [NIST's histogram guidance](https://www.itl.nist.gov/div898/handbook/eda/section3/eda33e.htm) distinguishes count, relative-frequency, and area-normalized displays. [Matplotlib's histogram normalization examples](https://matplotlib.org/stable/gallery/statistics/histogram_normalization.html) illustrate the unequal-bin-width problem. These support the arithmetic and encoding distinction, not a measured improvement in this skill or a required renderer.

- [Song and Szafir, Where’s My Data?](https://cmci.colorado.edu/visualab/papers/song_VIS_2018.pdf) studies missing-data and imputation displays in synthetic time-series averaging and trend tasks. It shows tradeoffs between interpretation and perceived data quality, not a universally best gap treatment or validation of these skills.
- [Matplotlib’s missing-value example](https://matplotlib.org/stable/gallery/lines_bars_and_markers/masked_demo.html) illustrates that deleting points can leave a continuous line while masked values can break it. This implementation example motivates an explicit semantic handoff; it does not require that renderer or prove reader comprehension.

- [data.europa.eu, Grids versus data labels](https://data.europa.eu/apps/data-visualisation-guide/grids-versus-data-labels-in-bar-charts) recommends end-of-bar values for direct lookup. [ONS rounding guidance](https://service-manual.ons.gov.uk/content/numbers/rounding) balances readability with task-relevant precision. These are authored guidance, not tests of this skill or rules to label every mark.
- [Srinivasan et al., What's the Difference?](https://www.microsoft.com/en-us/research/wp-content/uploads/2018/01/paper2869-camera-ready.pdf) evaluates explicit difference encodings in two-series bar comparisons. It motivates reducing mental subtraction, but did not compare textual annotations; a signed difference label here is a local application, not a proven best format.
- [Heer and Bostock, Crowdsourcing Graphical Perception](https://idl.uw.edu/papers/crowdsourcing-graphical-perception) studies specific perceptual judgments. Use its results to inform comparable tasks, not to certify whole-chart understanding.
- [Wilke, Proportional ink](https://clauswilke.com/dataviz/proportional-ink.html) discusses how filled marks imply magnitude. [Visualizing uncertainty](https://clauswilke.com/dataviz/visualizing-uncertainty.html) distinguishes uncertainty displays and their interpretation. These are authored textbook guidance, not evaluations of this skill.
- [Hullman, Why Authors Don't Visualize Uncertainty](https://mucollective.northwestern.edu/project/2019-value-of-uncertainty-vis) investigates practitioner reasoning and barriers; it does not establish that every chart needs the same uncertainty display.
- [Böcherer-Linder and Eichler, How to Improve Performance in Bayesian Inference Tasks](https://pmc.ncbi.nlm.nih.gov/articles/PMC6401595/) compares five visualizations in calculation tasks with undergraduate students. It motivates exposing the relevant sets and subsets; it does not establish a universally best format or validate this skill.

The survey, close-bar, inspection, delivery, wait-interval, daily-record, campaign-registration, order-series, and temperature examples, and decision procedures are original teaching material. They do not replace statistical analysis when a requested inference requires it.
