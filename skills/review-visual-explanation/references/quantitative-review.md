# Quantitative review

Use this reference when a finding depends on a number, scale, plotted mark, aggregation, comparison, or expression of uncertainty. Distinguish an incorrect value from an incorrect encoding and an unsupported inference.

## Verify the quantity being compared

Trace consequential values to their source when supplied. Check units, population, denominator, period, aggregation, and whether the value is observed, estimated, projected, or a target. A correct transcription can still support a false comparison if the contexts differ.

Recompute a consequential transformation when the inputs support it. A percentage-point difference and a relative percentage change answer different questions. Averaging group percentages without the required weights may change the total. Do not calculate an apparently precise correction from missing or rounded inputs.

Check whether the headline makes a stronger claim than the values. A higher total need not imply a higher individual rate; a higher sample average need not imply every individual improved. Report the specific unsupported inference rather than demanding a particular replacement chart.

## Check which group a percentage is about

Read a consequential conditional percentage as “Among [reference group], what share [has the property]?” Compare the source's reference group, the artifact's labels and highlighted marks, and the group named in its headline. Reversing the property and reference group generally changes the denominator even when the numerator stays the same.

When supplied joint counts or compatible rates determine the requested ratio, reconstruct its numerator and full denominator. Include every relevant subgroup, not only the successful, selected, or highlighted branch. Check row versus column totals in a table and which parent group a branch percentage refers to. If the denominator is zero, the share is undefined; do not accept or repair it to 0%.

Do not assume that the reverse conditional determines the requested share. If the evidence leaves that share unresolved, identify the missing support and distinguish an unverified value from one the evidence rules out. A known empty intersection can refute a claimed positive share; replacing it with 0% also requires a known nonempty denominator. Otherwise, do not invent a replacement percentage or declare an independently supported label false. An explicitly hypothetical “per 1,000” population is a legitimate explanatory device when the supplied rates support it. It must not be presented as an observed sample or add unsupported precision. A correctly scoped conditional percentage does not need its reverse displayed unless the reader's task requires it.

## Check whether odds have become risk in the headline

Identify whether a displayed estimate is an odds ratio (OR), risk ratio (RR), probability or risk difference. Risk is the event proportion **p**; odds are **p / (1 − p)**. An OR compares odds, not probabilities. Check headlines, captions and scales for an OR relabeled as “times as likely,” a percentage increase in risk, or an event probability. Preserve the source's event, comparator, time horizon, adjustment and uncertainty. A correct odds-only forest plot or estimate table needs no automatic conversion to risk.

When probabilities are requested, check the supplied group risks or the source's conversion and compatible comparator baseline. An assumed baseline makes a scenario, not an observed event rate. Do not combine an adjusted OR with an unrelated overall risk or treat sampled case/control fractions as population risks. Retain a supported design-specific interpretation or model-based probability comparison within its stated population. If required baseline or model information is missing, report that limit rather than inventing a probability or rejecting the OR itself. An interval obtained by transforming endpoints at a fixed baseline does not capture that baseline's uncertainty.

## Worked example: an odds ratio on a probability headline

An invented same-month source records delayed deliveries: **A: 20/100**, **B: 40/100**. A brief reports **B versus A OR = 2.67**, then headlines “B is 2.67 times as likely to be delayed.” The rounded OR is consistent with **(40/60) / (20/80) = 8/3**; the headline is not. The observed probability ratio is **(40/100) / (20/100) = 2**, with a **20-percentage-point** difference. Repair the probability headline or retain the odds interpretation, without changing correct source data or claiming a causal effect.

A control brief stating “B had about 2.67 times A's odds of recorded delay” is valid for these counts. A separately supplied adjusted OR with its interval can also remain an odds-only row when no compatible baseline supports probabilities. Use **1** as the reference for ratio values, or **0** for explicitly plotted log-ratio values. Without a rendering, these are source/claim checks, not measured mark or legibility findings.

## Check identity before accepting a paired change

For a connected before/after display or a claim about within-entity change, trace each pair to the same source identifier. Check matched coverage and separate unmatched records. Equal counts, the same sort order, or period averages alone do not show which observations belong together. Accept a clearly scoped comparison of separate period summaries without requiring any matching.

In an invented machine-score record, **A: 60 → 65**, **B: 70 → 74**, **C: 95 before only**, and **D: 50 after only**. “The observed period means fell from **75 to 63**, three scores per period, with a changed roster” is supported. “The same machines fell by 12 points on average” is not: only **A and B** have pairs and their mean change is **+4.5 points**. Do not link C to D or extend the matched result to all machines. If only the period means and counts are supplied, mark the paired claim unverified instead of inventing a replacement.

## Inspect marks independently of labels

For an actual rendering, compare mark positions and extents with the stated scale. Use a clear view or available geometry when needed. Do not invent exact pixel measurements from a fuzzy screenshot.

| Encoding | Check | Avoid a false alarm |
| --- | --- | --- |
| Bar length | Baseline, direction, proportional extent, negative values | A clearly identified interval or range bar is not necessarily a magnitude-from-zero bar. |
| Points or lines | Axis mapping, time spacing, missing intervals, connections | A clearly labeled restricted range is not inherently misleading. |
| Area or volume | Which dimension represents the number | A categorical icon need not have a quantitative area relationship. |
| Multiple panels | Comparable units, scales, ordering, and time windows | Different scales can be intentional for within-panel shape, provided cross-panel magnitude is not implied. |
| Partitioned or flow displays | Defined whole, overlaps, accounting boundaries, known quantities | A qualitative flow need not have measured widths if it does not claim to encode amounts. |

A nonzero origin can distort magnitude bars even when the tick labels are correct. But a blanket “start every axis at zero” repair can conceal meaningful variation in an appropriate line or dot display. Identify what the encoding asks the reader to compare.

A break, inset, transformation, or schematic view needs enough disclosure to support its intended use. Disclosure is not a universal cure: a small footnote cannot make a prominently false ratio true.

## Check stacked claims against component boundaries

For an ordinary nonnegative additive stack, trace a named component to both its lower and upper boundaries. Their difference in axis units gives that component's amount; the upper edge alone also includes components below it. Check component-change headlines against the component values, not merely the upper edge's slope or height. In a zero-based stack covering the whole, the outer top edge gives the total, while interior boundaries give partial totals. A displaced component baseline is not by itself an invalid truncated bar.

For an invented two-period count, **A: 30 → 80** and **B: 50 → 40**, with A below B, B's upper edge rises **80 → 120**. A headline “B grew 50%” contradicts B's **20% decrease**; “The total grew 50%” remains valid. Correct the component claim without changing correct data. If its values are hard to recover for the requested comparison, suggest associated labels or a separate comparison view. Do not reject a stack whose total/composition task or existing labels already resolves the concern.

Check the encoding before applying this test. A 100% stack carries shares rather than original amounts; centered or diverging stacks have different offset and sign conventions, so their top edge need not be the net total. Convert readable boundaries through the stated scale instead of subtracting screen pixels on a nonlinear axis. If the source or rendering cannot establish the component values, report that inspection limit rather than an invented exact change.

## Check the inference across independent axes

Identify which series uses each axis, its units and range, and whether the axes are independent or linked by a fixed conversion. Correctly plotted points on their own axes can still invite an invalid cross-series comparison. Check a claim of equality, overtaking, relative magnitude, or faster growth against the actual values and intended measure of change, not screen height, crossings, or line angle. Independent ranges can change those visual relationships. Positive linear rescaling does not change the underlying correlation coefficient; visual overlap alone is not a statistical or causal analysis.

Tie a finding to the affected claim or required reader judgment rather than rejecting every second axis. A shared scale may repair comparable magnitudes; separate aligned panels may preserve timing for distinct quantities. A common-base index can answer relative change if its baseline and ratio interpretation are valid, but cannot preserve the original magnitude question. Explicit units and series-to-axis labels help association; they do not make a contradicted headline true.

Accept a correctly linked conversion axis, such as Celsius/Fahrenheit, when corresponding values occupy the same positions. An independent-axis display scoped to timing can also be legitimate without claims about cross-series height or slope. If source values or axis mappings are unavailable, state what cannot be checked; do not invent ranges or report measured geometry from an unrendered brief.

## Worked example: correct points, false overtaking

An invented brief supplies **A: 40 then 60 orders**, **B: 900 then 700 orders**, linear axes **0–100 for A** and **0–2,000 for B**, and the headline “A overtook B.” The specified fractional heights are **0.40 → 0.60** for A and **0.45 → 0.35** for B. Their connecting segments cross, but **40 < 900** and **60 < 700**: the headline is contradicted at the supplied observations. With B's maximum instead **1,000**, its heights are **0.90 → 0.70** and the segments no longer cross. Identify the scale-dependent inference; do not claim the underlying observations or correlation changed.

A repair can use a shared order scale and source-backed values for the magnitude comparison. The control claim “A rose while B fell” is supported by these two observations. Neither version establishes intermediate-month values. Another control is one temperature series with correctly matched **0–100°C** and **32–212°F** scales, including **50°C = 122°F**. Its second axis is a conversion, not an independent-scale defect. With no rendering, these are checks of the supplied specification, not evidence of actual tick placement or legibility.

## Check what distance on a log axis means

Verify the stated scale and, when a rendering is available, its tick values and spacing. On an ordinary positive log scale, equal distances represent equal ratios, not equal changes in the original units. A correctly plotted series can still have an incorrect headline. Check whether observed zeros or negative values were silently dropped or replaced to fit the positive domain. An observed zero is not a missing measurement; ask for a representation that preserves it when it matters to the question.

For an invented series of comparable monthly counts **10 → 20 → 40** at equal time intervals, a log-scale line can legitimately show two equal rises: both intervals doubled. A caption claiming “the same number was added each month” is contradicted by **+10 and +20**. Repair the caption if relative growth is the question, or show the changes in original units if additions are the question. Do not flag the correct doubling caption simply because a linear plot would look different. If an adjacent genuine zero is in scope, a positive-only view can be labeled as such but cannot silently stand in for the full record. With only a brief and values, verify the arithmetic and proposed scale, not the actual position of marks.

## Check what a base-100 index can establish

Identify the base period. When raw values are available, check the plotted values against each series’ own denominator. If the claim compares growth over the same interval, check that the periods actually match; “first observation = 100” may hide different start dates. With invented visits, Oak moves from **100 to 150**, Pine from **400 to 480**. Their correctly plotted January-based February indices are **150 and 120**, respectively. “Oak had more visits” is false even though Oak's index is higher. For a relative-growth task, use “Oak grew more in percentage terms” (**+50% vs +20%**). For a volume task, use the original counts (**Oak 150 vs Pine 480 visits**). Accept the same indexed marks with a correctly scoped percentage-growth headline. If raw levels are unavailable, flag the volume claim as unsupported rather than guessing the other way.

## Check whether a close comparison can be read

For values or small differences the task requires, check whether labels, ticks, or associated content let the reader recover them. Coarse ticks and absent direct labels are not intrinsically defective: broad-pattern reading or an adequate table may need no repair.

If the comparison is left to estimation, suggest source-backed labels near the relevant bar ends or a directed, unit-labeled difference. Check source precision, rounding that hides the gap, and percentage points versus relative percent. Do not infer exact values from pixels or add unsupported digits. Correct labels do not cure truncated magnitude bars or establish significance.

On supplied renderings, check label association, collisions, clipping, and conflicts with uncertainty marks at the intended size. Selective labels or an associated table may avoid crowding. Do not claim placement or legibility defects from an unrendered brief.

## Check subgroup comparisons and the overall mix

When the headline crosses between overall and subgroup rates, compare like-defined groups and recover the reported overall proportions where compatible counts, or subgroup proportions with denominator shares, permit it. For mutually exclusive groups covering the stated population, the overall proportion is the sum of events divided by the sum of eligible observations. Its weights are denominator shares, not equal weights by default. Check excluded groups, overlapping membership, changed definitions, and incompatible periods before declaring a total wrong.

Inspect both subgroup rates and their denominator shares when explaining an aggregate/subgroup reversal. A true overall increase can coexist with decreases in every subgroup; a truthful overall summary is not an arithmetic error just because its subgroup ranking differs. Flag the unsupported leap, such as “each group improved” or “the service caused the improvement,” rather than replacing a correct total or requiring disaggregation for an unrelated lookup task.

For a common-mix comparison, verify that both sides use the same stated, justified weights and that the chart distinguishes standardized values from observed rates. Missing required weights or subgroup rates are verification limits, not permission to invent weights, impute an empty group's rate as zero, or calculate a precise replacement from rounded labels. A reversal alone does not determine which grouping supports a causal claim. Do not prescribe automatic adjustment for every available variable.

## Worked example: an increase that no subgroup shares

An invented support record uses the same two exhaustive request types and the same resolution definition in both weeks:

| Request type | Week 1 resolved / requests | Week 2 resolved / requests |
| --- | ---: | ---: |
| Routine | 9/10 = 90% | 80/100 = 80% |
| Complex | 60/100 = 60% | 5/10 = 50% |
| Overall | 69/110 ≈ 62.7% | 85/110 ≈ 77.3% |

A brief labels the overall rates correctly but headlines them “Resolution improved for both request types.” That headline is contradicted: both type-specific rates fell by **10 percentage points**, while the mix shifted toward routine requests. A repair preserves the actual overall increase, aligns the two request-type rows and their denominators, and states the distinction. Without a rendering, do not claim measured mark or layout defects.

A control headline, “A larger share of this week's actual requests was resolved,” with the correct overall values and no subgroup or causal claim, is supported. If the request is to compare at a stated illustrative 50/50 mix, **75% then 65%** is valid only as a separately labeled standardized comparison. If only the overall rates are supplied, a reversal within subgroups is not established and must not be invented.

## Check successive percentage changes against their bases

If a headline or additive display combines period growth rates, establish whether each rate uses the immediately preceding value of the same comparable quantity. Such relative changes compound through **(1 + r₁) × (1 + r₂) × … − 1**, with fractional rates; their sum generally does not give the first-to-last change. Check compatible endpoints when they measure the same unadjusted change. Preserve source adjustments, precision, and the exact periods: overlapping year-over-year rates and annualized short-period rates are not consecutive actual-period factors.

For an invented comparable activity index **100 → 120 → 96**, correct period labels **+20% and −20%** do not support “back to the starting level.” The last value is **4% below the first**. Repair that headline or a percentage waterfall that adds the rates to zero; a level view or additive **+20 and −24 index-point changes** can preserve the endpoint question. Do not reject a chart that correctly compares only the two period rates. Likewise, percentage-point differences in a percentage-valued series and explicit contributions on a common reference can legitimately add; do not compound them as consecutive relative changes.

When the required rates, compatible endpoints, or source method are unavailable, report the unsupported derivation or verification limit rather than inventing a corrected net figure. An independently reported total is not proven wrong merely because its calculation cannot be reconstructed. Without a rendering, these are arithmetic and claim checks, not measured geometry findings.

## Check where each waterfall change begins and ends

For a waterfall, recompute the running levels from the source rather than inferring them from correctly printed changes. On one value scale, check that each floating change starts at its prior level and ends at the next one, and that any carry lines meet those levels. Verify that total bars use the total-bar baseline and that subtotals are not added a second time. If only a brief is available, verify its specified values and endpoints without claiming to have inspected rendered geometry.

An invented stock count starts at **80 boxes** and changes by **+30, −15, +5**, ending at **100**. The correctly labeled **−15** bar occupies **100 to 85** on the stated axis, so its height and label agree but its location is wrong. The preceding level is **110** and the shipment leaves **95**. Move that bar to **110→95** and reconnect any affected carry lines; the **+5** then starts at 95 and ends at 100. Accept that correctly anchored waterfall. Do not apply the floating-bar rule to a separately labeled zero-based chart that correctly compares only the signed changes.

## Check pooled medians and percentiles

When an overall median or percentile appears beside group values, inspect how it was obtained if that evidence is available. Averaging group percentiles, even with group-count weights, does not generally give the percentile of all observations. This is different from reconstructing a pooled proportion using compatible numerators and denominators. Check the population, units, period, overlap, and percentile definition before comparing or recomputing values.

Use supplied underlying observations or a compatible combined distribution when available; label histogram-derived estimates with appropriate precision rather than treating grouped data as exact individual values. If only group percentiles and counts are known, the pooled value may remain unverified. Do not fabricate a corrected number or declare an independently reported overall value wrong merely because it cannot be reconstructed. A correctly labeled comparison of group medians, or an explicitly requested average of those medians, need not be replaced with a pooled statistic.

## Worked example: an average of medians mislabeled as the overall median

An invented source provides all waits from nonoverlapping desks in one period: **A: 1, 2, 3 minutes** and **B: 10, 20, 30, 40, 50 minutes**. It defines the median as the middle ordered value, averaging the two central values for an even count. A brief headlines **“Median across all eight waits: 19.5 minutes”**, calculated as **(3 × 2 + 5 × 30) / 8** from desk medians. The arithmetic computes a count-weighted average of medians, not the claimed statistic. The pooled ordered observations have central values **10 and 20**, so repair the headline to **15 minutes** for that all-waits question.

A control showing **“Desk medians: A 2 minutes; B 30 minutes”** is supported and needs no pooled-value repair. If only those medians and counts are supplied, 15 is not justified: replacing B's waits with **4, 5, 30, 40, 50** preserves its median and count but changes the pooled median to **4.5**. Flag the unsupported derivation, not a guessed replacement. Coincidental equality between a weighted average and a true pooled percentile does not make averaging a generally valid method. Without a rendering, these are source and arithmetic checks, not measured mark or layout defects.

## Check histogram height against bin width

For a numeric-axis histogram, inspect the bin boundaries, axis units, and stated meaning of height and area together. On linear axes, count density times bin width should recover the bin count; probability density times bin width should recover its share of the stated population. Unequal-width bins with raw count heights can distort an area-based distribution comparison. Distinguish a wrong geometry or density label from a correct count answering a different question.

Do not reject a density merely because its height exceeds one or its heights do not sum to one. Check the areas and normalization population instead. Equal-width count histograms, clearly categorical interval-count bars, and count tables can be valid for their stated tasks. A wider interval can contain more observations while having lower average concentration per unit; neither fact establishes an individual-level pattern within that interval.

When widths, counts, or the normalization population are unavailable, state the verification limit instead of inventing corrected heights. Do not repair grouped data by assuming how observations divide across new boundaries. Check excluded ranges and endpoint conventions where they affect the claim. For transformed axes, establish the variable and measure being represented before applying an area test; the linear-coordinate rule is not a screen-pixel test on logarithmic axes.

## Worked example: more observations, lower concentration

An invented source gives **10 arrivals in [0, 5) minutes** and **15 in [5, 20] minutes**. A brief specifies a linear-axis histogram with those widths, count heights **10 and 15**, and the headline “Arrivals are more concentrated per minute from 5 to 20 minutes.” The headline is contradicted by the grouped rates: **10/5 = 2** versus **15/15 = 1 arrival per minute**. For a density comparison, use those heights and name the vertical unit. Their areas recover counts **10 and 15**; the second interval still contains more arrivals overall.

A control table headed “Arrivals in each interval” with **10 and 15**, and no concentration claim, needs no density repair. If only grouped counts are known without interval widths, the concentration comparison remains unverified. Without a rendering, inspect the specified numbers and mapping rather than claiming measured bar geometry.

## Check uncertainty and aggregation without inventing analysis

Identify what an interval means before judging it: spread among observations, uncertainty about a parameter, or predicted future variation. The label should match the source. An unexplained range is not automatically a confidence interval; missing interval metadata is a verification limit unless the artifact makes a conflicting claim.

Do not infer significance solely from whether two separate error bars overlap. Evaluate the comparison the source actually supplies. If a forecast is displayed as an observed outcome, or a best estimate as a guarantee, identify that overstatement directly.

Check whether aggregation hides information required for the question: changing subgroup composition, paired changes, skew, or a relevant tail. Do not demand raw data on every summary chart. A faithful summary can be sufficient for a summary question; detailed analysis may be needed for a different inference.

## Check “no difference” and “equivalent” claims

When an artifact labels an estimated comparison “equal,” “no effect,” or “negligible,” inspect the source's actual claim and analysis. A difference interval containing 0, or a ratio interval containing 1, does not by itself establish any of those conclusions. Preserve the reported estimate, interval type, level, units and direction when repairing the wording. Do not replace an inconclusive estimate with zero or declare the populations different merely because equality was unsupported.

For a practical-smallness claim, check whether the source supplies a meaningful-difference band and whether the displayed comparison uses its units and direction. Do not invent a band, assume every non-significant finding is small, or perform an equivalence test by visual inspection. A valid supplied equivalence analysis may support a bounded equivalence claim; preserve its criterion, method and assumptions rather than rejecting it just because exact equality is unproved. Equal observed values, or equal rounded labels accurately identified as such, need not imply equal population quantities.

## Worked example: a neutral badge hiding uncertainty

An invented source reports **new − old mean waiting time: +2 minutes**, with a **95% confidence interval of −3 to +7 minutes**. A comparison card replaces these with **“No effect: 0 minutes”**, based only on the interval crossing zero. Restore the source estimate and interval and describe the direction as unresolved under that analysis. The card lost both the observed estimate and potentially consequential changes in either direction; a neutral color alone would not repair it.

If the source defines a practical-smallness band of **±1 minute**, the interval extends outside it, so “negligible difference” is also unsupported. As a control, a source 95% confidence interval **−0.2 to +0.4 minute** lies inside that band: “The reported interval is inside the source's ±1-minute band” is a valid bounded statement, not exact equality. It does not need a contradictory “anything could happen” warning, nor should the reviewer promote it to formal equivalence without the relevant analysis. A ratio example with a reported confidence interval **0.8 to 1.3** must use **1**, not 0, as its no-difference reference. Without a rendering, these are source/claim checks, not measured mark or layout findings.

## Check claims made by comparing significance labels

A significant result in one group or study and a non-significant result in another do not by themselves establish different effects. Check what each label tests: separate comparisons with a null are not the comparison between the effects. Identical significance labels also do not establish equal effects or replication. Inspect conclusions and visual emphasis such as “works here, not there” badges, not only whether the individual labels were transcribed correctly.

For a between-group, changed-effect, or study-conflict claim, look for the source's direct contrast or relevant interaction analysis, retaining its direction, units, uncertainty and scope. Do not manufacture a contrast from significance labels, overlapping intervals, or an assumed independence of estimates that may share observations or controls. Missing comparison evidence leaves that conclusion unsupported; it does not establish equality or prove the source's individual results wrong. Accept a faithful, narrowly scoped listing of the individual results or descriptive point estimates when it makes no stronger claim. Preserve a valid supplied direct comparison even when the separate significance labels match.

## Worked example: a false subgroup winner

An invented report estimates mean time saved in two groups: **A: +6 minutes, 95% confidence interval 2 to 10**, and **B: +6 minutes, 95% confidence interval −2 to 14**. Its stated significance rule is whether the interval excludes zero. A brief faithfully marks A significant and B not significant, then headlines “The improvement is greater in A.” The two significance labels do not support that between-group inference. Retain the estimates and intervals, and use the source's direct comparison if available; otherwise qualify the headline rather than zeroing B or declaring the effects equal.

A control brief saying “Both reported estimates are 6 minutes; only A met the report's significance criterion” makes no population-difference claim and needs no such correction. In a separate source that supplies an **A − B contrast of +4 minutes with a 95% confidence interval of 1 to 7**, a direction claim can be supported by that analysis, within its method and scope; do not reject it merely because the individual results have the same significance status. Without a rendering, these are claim checks, not measured badge prominence or layout findings.

## Check cumulative and period claims separately

Determine what each timestamp means: activity in an interval, a running total from a stated start, a rolling-window summary, or a point-in-time balance. Compare that definition with the headline and requested judgment. A correctly rising running total can accompany falling additions; flag an unsupported daily-growth claim, not the cumulative form itself. A valid total-to-date lookup need not also display daily activity.

When compatible boundary values permit it, subtract consecutive running totals to check the amount added over the intervening interval. Do not sum snapshots as disjoint contributions or assume the first displayed total started at zero. Keep actual interval durations: dividing a multi-day addition by its duration gives an average, not evidence of equal daily amounts. Compare like-defined intervals or supported rates when judging pace, and distinguish a partial period from a complete one.

Check source resets, revisions, and coverage changes before calling a difference new activity. Do not replace a negative change with zero merely because the series is called cumulative; signed net amounts and corrections may be legitimate. Differences between overlapping rolling windows do not directly give new period counts, and a balance change does not identify gross arrivals. Missing definitions or boundaries leave that reconstruction unverified, rather than proving the source's separately reported period values wrong.

## Worked example: higher total, lower daily activity

An invented, unrevised campaign source gives registrations accumulated since launch at the same daily closing time: **Monday: 100, Tuesday: 180, Wednesday: 220**. A brief reproduces those values and headlines them “New registrations increased each day.” That headline is contradicted for Tuesday versus Wednesday: the daily additions are **80 then 40**. Repair the daily comparison with those source-derived values, or retain the cumulative view with a headline scoped to the supported increase in the total. Monday's new registrations cannot be recovered without the preceding boundary value; it is not automatically 100.

The control statement “220 registrations accumulated by Wednesday” needs no daily repair. If Tuesday's snapshot is absent, **120 registrations over the two days** is supported, not a specific Tuesday/Wednesday split. If a later snapshot falls because the source explicitly removes duplicate registrations, preserve that correction rather than depicting negative new people or silently replacing it with zero. Without a rendering, these are checks of the supplied meanings and arithmetic, not measured slopes, spacing, or legibility.

## Check missingness without inventing observations

Compare the artifact’s coverage with source-established categories and observation schedules. Check both empty values and entirely absent records. A missing timestamp can disappear when remaining points are connected or equally spaced, and an omitted bar can look like an observed zero. Report the specific loss of meaning when the task needs that distinction; preserve true zero values and the source’s status definitions. Unknown blank codes are a verification limit, not automatically zero or missing. Irregular observation dates alone do not establish missing scheduled readings, and an unspecified cause remains unknown.

Read the marks together with their stated convention. A connector may merely join observations, or represent interpolation or a modeled trajectory. Do not demand a break when the source-supported convention and context already preserve the distinction. Conversely, flag an imputed point presented as observed or a line that claims measurements across a known unobserved interval. Recommend explicit status wording, restored time/category context, or a distinct labeled estimate as appropriate, rather than inventing values or enforcing one visual treatment. Preserve isolated observations when a repair breaks their connecting segments.

Check conclusions and derived summaries too: a mean over available records must not silently become a mean over the whole requested period. Missing data can leave a claim unverified without proving its value false. Preserve a valid available-case summary when its scope and denominator answer the question. Without a rendering, review these specified meanings rather than asserting unseen gap visibility or label placement.

## Worked example: a zero-shaped absence

An invented brief specifies monthly counts **May: 8, June: not reported, July: 0**, but draws no bar for either June or July and gives neither a status label nor accompanying values. Readers must distinguish a recorded zero from no report. Keep July’s zero and add an explicit June “not reported” indication, retaining all three months. Do not replace June with 0 or infer its missingness cause.

A control brief already labels both statuses in an associated table and makes no stronger coverage claim. It needs no duplicate marks solely to satisfy a gap rule. If only the artifact is supplied without a source or stated schedule, an absent month is not by itself proof that a record was lost.

## Worked example: inconsistent units

An invented rainfall table reports **North: 12 mm** and **South: 1.5 cm** for the same day. A written bar-chart brief specifies a common axis labeled millimeters, with endpoints **12** and **1.5**, while retaining the original source values in the captions.

The South endpoint is inconsistent with the declared axis: 1.5 cm is 15 mm. Correct captions do not fix that encoding. A minimal repair is to specify an endpoint of 15 on the millimeter axis and label the value consistently. No new measurement or statistical claim is necessary.

A control version uses a table with an explicit unit beside each value and makes no numeric ranking claim. It preserves the source correctly. Converting both values to one unit could make comparison easier, but the mixed-unit table is not automatically a factual defect. If a rendered version is unavailable, do not claim its labels overlap or its bars have measured lengths.

## Worked example: a gap hidden by labels

An invented static-chart brief asks readers to retrieve **control: 51.2 seconds** and **test: 51.4 seconds**, but specifies zero-based bars, 10-second ticks, “51 s” labels, and no accompanying values. Restore “51.2 s” and “51.4 s” at the corresponding bar ends. A control version with an adequate associated value table needs no duplicate labels. Actual placement remains untested without the rendering.

## Worked example: a correct percentage answering the wrong question

An invented survey covers **200 visitors**: **50 attended a workshop**, of whom **40 are local**, and **150 did not**, of whom **60 are local**. A brief shows the correct workshop-group value, **40/50 = 80%**, but labels it “80% of local visitors attended the workshop.”

The label reverses the condition. The local-visitor denominator is **40 + 60 = 100**, so the supported share for that label is **40/100 = 40%**. If the task asks about local visitors' attendance, repair the value and specify the local-visitor comparison group. If the task asks where workshop attendees live, keep 80% and repair the wording to “80% of workshop attendees were local.” The reader's question determines which repair fits.

A control brief already uses the latter wording and clearly associates 40/50 with the workshop group. It has no reversal defect. If the source instead supplies only the 40-of-50 workshop count, a claimed share of all local visitors remains unverified; missing information alone does not establish that it is 40%.

## Return a bounded finding

Name the location, affected comparison, supporting source or internal arithmetic, and smallest repair. Preserve uncertainty and source precision in replacement wording. If the necessary denominator or definition is unavailable, explain what would resolve the concern; do not substitute an invented value.

Accept legitimate conventions and summaries when no material mismatch is established. A preference for dots over bars is not itself evidence that the existing explanation fails.

## Basis and limits

- [D3 log-scale documentation](https://d3js.org/d3-scale/log) describes the logarithmic position transform and its domain restriction. [ONS axis guidance](https://service-manual.ons.gov.uk/data-visualisation/guidance/axes-and-gridlines) explains why linear scales are usually easier to read. The monthly-count contrast checks the arithmetic, not reader performance.

- [NIST's analysis of paired observations](https://www.itl.nist.gov/div898/handbook/prc/section3/prc311.htm) defines a paired difference using corresponding measurements. The machine scores are invented; they do not establish causal effects or reader comprehension.

- [BLS CPI concepts](https://www.bls.gov/opub/hom/cpi/concepts.htm) distinguishes a change since the base period from a comparison of absolute price levels. [BLS rebasing guidance](https://www.bls.gov/cpi/factsheets/rebasing.htm) explains what changing the reference period preserves. These sources motivate the distinction; the visit counts are invented and do not measure reader comprehension.

- [Diagram Design’s waterfall reference](https://github.com/cathrynlavery/diagram-design/blob/d74d8c2d0c78a9e1efd43137f6a9a51182a8b5f0/skills/diagram-design/references/type-waterfall.md) inspired checking a floating change against its before-and-after totals. The example here is original and does not adopt the upstream renderer, markup, or layout rules.
- [Cochrane Handbook chapter 6](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-06), sections 6.4.1.1–3, distinguishes risks, odds and their ratios. [Chapter 15](https://www.cochrane.org/authors/handbooks-and-manuals/handbook/current/chapter-15), section 15.4.4, requires comparator risk for conversion and identifies baseline-uncertainty limits. [A Most Odd Ratio](https://pmc.ncbi.nlm.nih.gov/articles/PMC5253299/) discusses design-dependent interpretation and model-based probabilities. These support preserving measure and scope, not a universal conversion rule or measured benefit of this skill. The delay examples are original arithmetic controls.

- [Gelman and Stern, The Difference Between “Significant” and “Not Significant” Is Not Itself Statistically Significant](https://sites.stat.columbia.edu/gelman/research/published/signif4.pdf) distinguishes separate significance decisions from the comparison between effects. [Coulson et al.'s two interpretation studies](https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2010.00026/full) found that displaying confidence intervals alone did not reliably prevent this mistake; low survey response rates limit generalization. These motivate preserving the comparison's meaning, not a prescribed threshold or a measured improvement in this skill. The time-saving examples are original teaching controls.

- [U.S. Census reporting standard E2](https://www.census.gov/about/policies/quality/standards/standarde2.html) distinguishes an inconclusive comparison from equality of estimated population quantities. [Greenland et al.'s interpretation guide](https://pmc.ncbi.nlm.nih.gov/articles/PMC4877414/) discusses null compatibility, practical size and confidence-interval assumptions. These support the claim checks, not a universal confidence level, a new equivalence analysis, or measured review effectiveness. The queue and ratio controls are original teaching material.

- [D3 stack documentation](https://d3js.org/d3-shape/stack) defines layer boundaries and distinguishes stack offsets. [Datawrapper's area-chart guidance](https://www.datawrapper.de/academy/what-to-consider-when-creating-area-charts) discusses total/composition and individual-series tasks. The two-period example is original arithmetic, not measured model behavior or reader comprehension; neither tool is required.

- [BLS percent-change guidance](https://www.bls.gov/cpi/factsheets/calculating-percent-changes.htm) distinguishes endpoint change from the sum of monthly rates. [Bank of England growth-rate documentation](https://www.bankofengland.co.uk/statistics/details/further-details-about-changes-flows-growth-rates-data) compounds successive rates and explains why adjusted growth can differ from raw endpoint changes. The activity-index example is original arithmetic, not a model or reader-comprehension evaluation.

- [Prometheus histogram and summary guidance](https://prometheus.io/docs/practices/histograms/) documents why averaging precomputed quantiles does not generally recover a service-wide percentile and distinguishes histogram estimates. [NIST's percentile reference](https://www.itl.nist.gov/div898/handbook/prc/section2/prc262.htm) describes ordered observations and differing percentile conventions. The desk-wait counterexamples are original arithmetic controls, not a model-behavior or reader-comprehension evaluation.

- [ONS's December 2025 public-finance bulletin](https://www.ons.gov.uk/economy/governmentpublicsectorandtaxes/publicsectorfinance/bulletins/publicsectorfinances/december2025) distinguishes a month's borrowing from the cumulative financial-year amount and compares matched periods. [WHO's case-dashboard notes](https://data.who.int/dashboards/COVID19/cases?n=c) document reporting intervals and retrospective corrections that can produce spikes or negative values. These are real reporting examples motivating the distinction, not evaluations of this skill or a requirement to use either domain's chart format.

- [ONS's dual-axis critique](https://digitalblog.ons.gov.uk/2019/07/03/dueling-with-axis-the-problems-with-dual-axis-charts/) motivates checking claims separately from faithful point plotting. [Datawrapper's guide](https://www.datawrapper.de/blog/dual-axis-charts-guide) discusses alternatives and valid uses; [Matplotlib's secondary-axis examples](https://matplotlib.org/stable/gallery/subplots_axes_and_figures/secondary_axis.html) show linked conversions. These are guidance and implementation examples, not a behavioral evaluation of this reviewer. The order-series and temperature controls are original arithmetic illustrations.

- [Pearl, Understanding Simpson's Paradox](https://ftp.cs.ucla.edu/pub/stat_ser/r414.pdf) motivates keeping association reversal separate from causal interpretation. [CDC's age-adjustment definition](https://www.cdc.gov/nchs/hus/sources-definitions/age-adjustment.htm) illustrates explicitly weighted standardization. The support-record example is original; these sources do not validate this reviewer or make disaggregation a universal repair.

- [NIST's histogram guidance](https://www.itl.nist.gov/div898/handbook/eda/section3/eda33e.htm) describes the normalization choices. [NumPy's histogram documentation](https://numpy.org/doc/stable/reference/generated/numpy.histogram.html) distinguishes density's unit integral from the sum of heights and documents explicit bin edges. These support the quantitative checks, not a universal plotting convention or a behavioral evaluation of this skill.

- [Song and Szafir, Where’s My Data?](https://cmci.colorado.edu/visualab/papers/song_VIS_2018.pdf) evaluates missing-data displays and imputation in synthetic time-series tasks. The observed tradeoffs motivate checking what missingness communicates, not prescribing one universally superior encoding.
- [D3’s line documentation](https://d3js.org/d3-shape/line#line_defined) explains how supplied undefined points can terminate segments; absent rows need separate consideration. This is implementation evidence, not an evaluation of this review skill.

- [data.europa.eu, Grids versus data labels](https://data.europa.eu/apps/data-visualisation-guide/grids-versus-data-labels-in-bar-charts) recommends end-of-bar values for direct lookup. [ONS rounding guidance](https://service-manual.ons.gov.uk/content/numbers/rounding) balances readability with task-relevant precision. These are authored guidance, not tests of this skill or rules to label every mark.
- [Heer and Bostock, Crowdsourcing Graphical Perception](https://idl.uw.edu/papers/crowdsourcing-graphical-perception) studies particular comparison judgments, not an all-purpose ranking of finished charts.
- [Wilke, Proportional ink](https://clauswilke.com/dataviz/proportional-ink.html) and [Visualizing uncertainty](https://clauswilke.com/dataviz/visualizing-uncertainty.html) provide authored guidance on quantitative marks and uncertainty displays.
- [Munzner's nested validation model](https://www.cs.ubc.ca/labs/imager/tr/2009/NestedModel/) motivates separating data/task assumptions from representation and implementation checks.
- [Böcherer-Linder and Eichler, How to Improve Performance in Bayesian Inference Tasks](https://pmc.ncbi.nlm.nih.gov/articles/PMC6401595/) studies visual representations of sets and subsets in undergraduate calculation tasks. It informs the reference-group check, not a requirement to use one chart type or a measured benefit of this review skill.

The inspection procedures, rainfall, close-bar, visitor, support-record, arrival-interval, campaign-registration, and missing-month examples are original applications. A passed inspection does not establish statistical validity of an unavailable analysis or measured reader comprehension.
