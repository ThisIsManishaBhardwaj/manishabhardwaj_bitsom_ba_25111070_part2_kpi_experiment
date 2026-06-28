# Recommendation Memo — New Onboarding & Activation Campaign

**To:** Leadership
**From:** Manisha Bhardwaj (Business Analyst) — bitsom_ba_25111070
**Re:** Should the new onboarding/activation campaign be launched to all users?

## Executive Summary
The new campaign (Treatment) **more than doubled paid conversion** versus the existing experience (3.19% → 7.04%, +120.9% relative, p = 0.0005), with consistent gains across the funnel, higher engagement, and faster time-to-convert. However, it also **significantly increased the support ticket rate** (14.8% → 24.8%) and produced **lower revenue per converted user** (₹1,630 → ₹770), with effectively **no lift for Basic-plan users**. Recommendation: **Launch, but as a staged rollout with a support-readiness plan**, and hold/iterate for the Basic segment.

## Business Problem
**Decision:** Whether to launch the new onboarding experience to all users, reject it, keep testing, or launch only for selected segments.
**Who it impacts:** New signups (onboarding experience), the support team (ticket load), and revenue/finance (conversion and revenue quality).
**Metric that should improve:** Paid conversion rate (North Star).
**Risks to monitor:** Refund rate, support ticket rate, revenue quality per converted user, time-to-convert, and any segment where conversion declines.
**Evidence required:** A statistically significant lift in the North Star **and** no material deterioration in guardrail metrics.

## North Star Metric
**Paid conversion rate** (paid users / total users). It is the campaign's objective, is closest to revenue, and is the cleanest single signal for the launch decision. Landing-page visits, trial starts, and onboarding completion are **supporting metrics** — they explain *why* conversion moves but do not by themselves create revenue. Optimised blindly, conversion could be inflated by pushing low-quality signups that refund or overwhelm support, which is exactly why guardrails are tracked.

## KPI Tree Explanation
The North Star breaks into three primary drivers — **landing page visit rate** (funnel entry), **trial start & onboarding rate** (mid-funnel activation), and **revenue quality per converted user** (monetisation) — each with two sub-drivers. Five guardrails sit alongside: refund rate, support ticket rate, days-to-convert, engagement score, and segment-level conversion decline. See `outputs/kpi_tree.png`.

## Experiment Result Summary
| Metric | Control | Treatment |
|---|---|---|
| Users | 690 | 710 |
| Landing page visit rate | 63.6% | 72.4% |
| Trial start rate | 25.1% | 29.0% |
| Onboarding completion | 15.6% | 21.1% |
| **Paid conversion rate** | **3.19%** | **7.04%** |
| Avg revenue per user | ₹51.97 | ₹54.25 |
| Avg revenue per converted user | ₹1,630 | ₹770 |
| Refund rate | 0.00% | 0.42% |
| Support ticket rate | 14.8% | 24.8% |
| Avg engagement score | 57.0 | 62.9 |
| Avg days to convert | 8.9 | 6.4 |

## Hypothesis Test Interpretation
Two-proportion z-test (one-tailed, alpha 0.05) on paid conversion: z = 3.264, p = 0.0005. We reject the null hypothesis — the treatment's conversion improvement is statistically significant and large. Full detail in `analysis/hypothesis_test_notes.md`.

## Guardrail Analysis
1. **Support ticket rate — RISK.** Rose from 14.8% to 24.8% (statistically significant, p < 0.0001). More conversions bring more users, but support load grew faster than users; this needs staffing/self-serve mitigation before full launch.
2. **Revenue per converted user — RISK.** Fell from ₹1,630 to ₹770. The campaign converts more users but at lower individual value (it pulls in more Free/Basic-leaning users). Total ARPU still rose slightly (₹52.0 → ₹54.3), so aggregate revenue is not harmed, but revenue *quality* per customer is diluted.
3. **Refund rate — MINOR.** Rose from 0.0% to 0.42%; small in absolute terms and not significant at 0.05 (p = 0.09). Monitor, not a blocker.
4. **Engagement score — POSITIVE.** Improved 57.0 → 62.9 (p < 0.0001), supporting durable activation rather than a hollow conversion bump.
5. **Days to convert — POSITIVE.** Dropped 8.9 → 6.4 days, indicating a smoother path to paid.

## Segment-Level Insight
The conversion lift holds across nearly every segment (region, device), and is strongest for **Free** (3.1% → 9.3%) and **Mobile/Tablet** users. The exception is the **Basic plan**, which barely moved (3.62% → 3.88%) — the campaign does not help that segment. (See segment tabs in `outputs/experiment_summary.xlsx`.)

## Final Recommendation
**Launch — staged, with conditions.**
- Roll out to all segments **except Basic**, where the lift is negligible — keep Basic on the existing flow and iterate.
- **Pre-launch requirement:** a support-readiness plan (added capacity and/or in-product self-serve) to absorb the ~10pp jump in ticket rate.
- Track revenue-per-converted-user post-launch to ensure the lower-value mix does not erode unit economics.

## Risks and Limitations
- Single experiment window; results assume the test period is representative.
- 30-day revenue window may understate long-term value of newly converted users.
- Some missing device_type/traffic_source values mean a few segment cuts exclude those users.
- Support-cost increase is observed but its dollar impact is not yet quantified.

## Next Steps
1. Build the support-readiness/self-serve plan and re-estimate support cost per incremental conversion.
2. Launch to non-Basic segments; keep a holdback to monitor refunds and revenue quality for 60–90 days.
3. Design a follow-up test tailored to the Basic segment.
4. Add a longer (90-day) revenue follow-up to confirm lifetime value of converts.
