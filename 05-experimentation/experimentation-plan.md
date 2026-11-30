# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B1 One-Click Compliance Checklist (pre-filled, single-screen checklist launched from route assignment) |
| Persona | The Fleet Coordinator |
| Expected outcome | Coordinators spend about 41% less active time per logged route, saving ≥ 6 min/day at baseline route volume (compliance logging 14.6 → ≤ 8.6 min/day), with no loss in completion rate, record accuracy, or Manager Reporting CSAT. |
| Primary success metric | Median active time per logged route, in both arms. The clock starts at the first navigation toward the checklist (control) or the "Log compliance" click (variant), and stops at Submit. Idle gaps over 60 seconds are excluded, and the measure is instrumented silently. CUPED-adjusted using each coordinator's pre-period value. |
| Baseline rate | 14.6 min/day of compliance logging per coordinator, within the 31 min/day lost to manual workarounds. Per-route baseline: [pull from pre-period data before launch]. |
| Guardrail metric | Compliance record accuracy, measured by an audit that compares submitted values against source route data (route, driver, vehicle, assignment time). Run in both arms, on a random sample of ≥ 300 records per arm. |
| Guardrail boundary | Mismatch rate in the variant ≤ control + 1 pp. Completion rate (% of assigned routes logged) no more than 2 pp below control. Fail-rate ratio (variant/control) within 0.8-1.25. |
| Second guardrail | Manager Reporting CSAT (baseline 4.5), monitored with a hard stop. The variant mean must stay ≥ 4.0 with ≥ 30 responses per arm. Also track compliance record corrections or reopens per 100 records, no higher than control. |
| Minimum Detectable Effect | -41% active time per logged route, equivalent to about -6 min/day at baseline route volume. Ship threshold: effect ≤ -6 min/day, with the 95% CI upper bound < -3 min/day. |
| Sample size per arm | ~200 coordinators. At 80% power and two-sided α = 0.05 this detects about -4 min/day if the SD is around 14.6 min, and about 93 per arm are needed for the full -6. Confirm the SD from pre-period data, since the per-route metric may behave differently. |
| Traffic split | 50 / 50, randomized by coordinator, stratified by account. |
| Test duration | 17 days. Days 1-3 are a learning-curve window, reported as a trend. Primary analysis is days 4-17 (two full weeks). |
| Significance threshold | p < 0.05 (95%), two-sided, 80% power. No early stopping for efficacy. The safety stops (CSAT below 4.0 on 30+ responses, or an accuracy or fail-rate spike) can end the test at any time. |

## Control vs. Variant
- **Control (A):** Fleet Coordinators assign routes, then leave the assignment screen and navigate through other modules to reach the checklist. They type in route, driver, vehicle and assignment time, mark each check, fill every required field, and submit. The result is written to the existing compliance record and feeds the daily report and Manager Reporting. Time in flow is logged silently, with nothing shown to the coordinator.
- **Variant (B):** Pre-fill the checklist from known route data at assignment. The route assignment screen lists just-assigned routes, each with a "Log compliance" button that opens a single-screen checklist with route, driver, vehicle and assignment time pre-filled. Pre-filled values are editable, and edited fields are marked as changed. Each check is a one-tap pass/fail with nothing pre-selected. A failed check is recorded as in the current flow, with no new required reason. One Submit button, disabled only while a required field is empty, writes to the existing compliance record. Time in flow is logged silently, with no time-taken screen.
- **Held constant (isolation check):** Every required field from the current flow stays on the checklist, and no new required fields are added.
Failed-check handling is identical to the current flow.
The compliance record is written in the same shape as the existing one.
The daily report and Manager Reporting output are untouched.
The coordinator decides every value and explicitly clicks Submit. Nothing is auto-answered, defaulted or AI-generated.
No push or driver-facing alerts, per-account configurable checklists, audit PDF export, or mobile redesign.
Same persona, same pilot accounts, same standard checklist.
Not in the test: required failure reasons, save-as-draft, repeat-route pre-fill, bulk-confirm.

## Hypothesis
> I believe that B1 One-Click Compliance Checklist (pre-filled, single-screen checklist launched from route assignment) for The Fleet Coordinator will result in Coordinators spend about 41% less active time per logged route, saving ≥ 6 min/day at baseline route volume (compliance logging 14.6 → ≤ 8.6 min/day), with no loss in completion rate, record accuracy, or Manager Reporting CSAT., as measured by a -41% active time per logged route, equivalent to about -6 min/day at baseline route volume. Ship threshold: effect ≤ -6 min/day, with the 95% CI upper bound < -3 min/day. change in Median active time per logged route, in both arms. The clock starts at the first navigation toward the checklist (control) or the "Log compliance" click (variant), and stops at Submit. Idle gaps over 60 seconds are excluded, and the measure is instrumented silently. CUPED-adjusted using each coordinator's pre-period value. within 17 days. Days 1-3 are a learning-curve window, reported as a trend. Primary analysis is days 4-17 (two full weeks).. We will protect Compliance record accuracy, measured by an audit that compares submitted values against source route data (route, driver, vehicle, assignment time). Run in both arms, on a random sample of ≥ 300 records per arm. throughout the test.

## Shipping criteria
> We will **ship** if Median active time per logged route, in both arms. The clock starts at the first navigation toward the checklist (control) or the "Log compliance" click (variant), and stops at Submit. Idle gaps over 60 seconds are excluded, and the measure is instrumented silently. CUPED-adjusted using each coordinator's pre-period value. improves by ≥ -41% active time per logged route, equivalent to about -6 min/day at baseline route volume. Ship threshold: effect ≤ -6 min/day, with the 95% CI upper bound < -3 min/day. at p < 0.05 (95%), two-sided, 80% power. No early stopping for efficacy. The safety stops (CSAT below 4.0 on 30+ responses, or an accuracy or fail-rate spike) can end the test at any time. and Compliance record accuracy, measured by an audit that compares submitted values against source route data (route, driver, vehicle, assignment time). Run in both arms, on a random sample of ≥ 300 records per arm. does not reach Mismatch rate in the variant ≤ control + 1 pp. Completion rate (% of assigned routes logged) no more than 2 pp below control. Fail-rate ratio (variant/control) within 0.8-1.25. after 17 days. Days 1-3 are a learning-curve window, reported as a trend. Primary analysis is days 4-17 (two full weeks)..
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 17 days. Days 1-3 are a learning-curve window, reported as a trend. Primary analysis is days 4-17 (two full weeks)., no results reviewed before this date.
