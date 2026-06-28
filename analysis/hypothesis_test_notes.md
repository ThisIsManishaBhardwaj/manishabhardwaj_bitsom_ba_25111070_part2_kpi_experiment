# Hypothesis Test Notes

**Student:** Manisha Bhardwaj
**Student ID:** bitsom_ba_25111070
**Experiment:** New onboarding & activation campaign (Treatment) vs existing experience (Control)

## Metric Being Tested
**Paid conversion rate** = users converted to paid / total users in the group.

## Reason for Choosing This Metric
Paid conversion is the campaign's stated objective and the chosen North Star metric. It sits closest to revenue, it is unambiguous (a binary outcome per user), and a change in it directly informs the launch decision. Upper-funnel metrics (landing visits, trial starts) are supporting indicators, but a lift there only matters if it carries through to paid conversion.

## Hypotheses
- **Null hypothesis (H0):** The treatment paid conversion rate is less than or equal to the control rate. (p_treatment ≤ p_control)
- **Alternate hypothesis (H1):** The treatment paid conversion rate is greater than the control rate. (p_treatment > p_control)

## One-tailed or Two-tailed
**One-tailed.** The business question is specifically whether the new experience *improves* conversion — we only act if Treatment is better, so the test is directional. The two-tailed p-value is also reported for completeness.

## Significance Level
**alpha = 0.05.**

## Test Used
**Two-proportion z-test**, appropriate for comparing two independent conversion rates (binary outcomes) across two groups with large samples.

## Test Inputs
- Control: 22 conversions / 690 users = 3.19%
- Treatment: 50 conversions / 710 users = 7.04%
- Absolute lift: +3.85 percentage points
- Relative lift: +120.9%

## Test Output
- z-statistic = 3.264
- p-value (one-tailed) = 0.0005
- p-value (two-tailed) = 0.0011

## Decision Rule
If p-value < alpha (0.05), reject H0 and conclude the treatment produced a statistically significant improvement in paid conversion. Otherwise, fail to reject H0.

## Result & Interpretation
The one-tailed p-value (0.0005) is far below 0.05, so we **reject H0**. The treatment more than doubled the paid conversion rate, and the result is highly statistically significant — it is very unlikely to be due to random chance. The improvement is also supported by upper-funnel gains (landing visit, trial start, onboarding completion all higher) and faster time-to-convert (8.9 → 6.4 days), which makes the conversion lift mechanically credible rather than a fluke.

## Connection to the Business Decision
A significant, large conversion lift is the primary evidence required to consider launching. However, statistical significance on the North Star alone is **not sufficient** — the decision must also pass the guardrail review (refunds, support load, revenue quality, segment-level performance), which is evaluated separately in the recommendation memo.
