# Part 2 — KPI Framework, Business Experiment Analysis & Decision Recommendation

**Student:** Manisha Bhardwaj
**Student ID:** bitsom_ba_25111070

## Business Context
A subscription-based digital product company tested a **new onboarding and activation campaign** (Treatment) against the existing experience (Control). Leadership must decide whether to launch the new experience to all users. The objective is to improve user conversion and early engagement without harming customer quality or operational load.

**Decision to make:** launch / do not launch / launch for selected segments / continue testing.
**Who it impacts:** new signups, the support team, and revenue.
**Metric that should improve:** paid conversion rate.
**Risks to monitor:** refunds, support tickets, revenue quality, time-to-convert, segment declines.
**Evidence required:** a significant North Star lift **and** healthy guardrails.

## Dataset Description
`data/campaign_experiment_data.xlsx` — 1,408 rows, 16 columns (user-level). Fields include experiment_group, signup_date, segment fields (region, device_type, traffic_source, plan_type), funnel flags (visited_landing_page, started_trial, completed_onboarding, converted_to_paid), revenue_30d, support_tickets_30d, refund_requested, days_to_convert, and engagement_score. After removing 8 duplicate user IDs, 1,400 users remain (690 Control, 710 Treatment).

## North Star Metric Selected
**Paid conversion rate** (paid users / total users) — the campaign's objective and the metric closest to revenue. Supporting metrics (landing visits, trial starts, onboarding completion) explain the conversion movement; guardrails protect against optimising conversion at the expense of quality.

## KPI Tree Summary
North Star (paid conversion) → 3 primary drivers (landing page visit rate; trial start & onboarding rate; revenue quality per converted user), each with 2 sub-drivers, plus 5 guardrails (refund rate, support ticket rate, days-to-convert, engagement score, segment-level decline). See `outputs/kpi_tree.png`.

## Experiment Analysis Approach
Performed in `analysis/experiment_analysis.xlsx`. Data quality checks: duplicate user IDs (8 removed), group counts (690 vs 710), missing values (device_type 18, traffic_source 24, engagement 14, days_to_convert expected for non-converters), invalid binary values (none), revenue outliers (18 flagged, capped version added), and segment balance (groups well balanced across all segments). Metrics then compared Control vs Treatment in `outputs/experiment_summary.xlsx`, including segment cuts by region, device type, and plan type.

## Hypothesis Test Summary
Two-proportion z-test (one-tailed, alpha = 0.05) on paid conversion: Control 3.19% vs Treatment 7.04%, z = 3.264, p = 0.0005 → reject H0. The improvement is statistically significant and large (+120.9% relative). Detail in `analysis/hypothesis_test_notes.md`.

## Guardrail Metrics Considered
- **Support ticket rate:** 14.8% → 24.8% (significant increase — risk).
- **Revenue per converted user:** ₹1,630 → ₹770 (dilution — risk).
- **Refund rate:** 0.0% → 0.42% (minor, not significant).
- **Engagement score:** 57.0 → 62.9 (positive).
- **Days to convert:** 8.9 → 6.4 (positive).

## Final Recommendation
**Launch as a staged rollout** to all segments **except Basic** (no lift there), conditional on a **support-readiness plan** to absorb the higher ticket load, while monitoring revenue quality. Full reasoning in `outputs/recommendation_memo.md`.

## Assumptions and Limitations
- Allowed/expected behaviour: only converters have days_to_convert.
- 30-day revenue window may understate long-term value.
- A few segment cuts exclude rows with missing device_type/traffic_source.
- Single test window assumed representative; support-cost impact observed but not yet dollar-quantified.

## Screenshots Included
- `screenshots/summary_metrics.png` — Control vs Treatment summary table
- `screenshots/hypothesis_test_output.png` — hypothesis test output
- `screenshots/kpi_tree_preview.png` — KPI tree image
