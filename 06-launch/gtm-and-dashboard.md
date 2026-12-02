# GTM Strategy & Success Dashboard (Module 6)

## Get your prior work ready
- **The feature you're launching from your M4 PRD, one feature, not a list:** B1 One-Click Compliance Checklist (pre-filled, single-screen checklist launched from route assignment)
- **What your M5 experiment told you shipped / iterating, the evidence behind the launch:** Ship if the effect is ≤ -6 min/day, the 95% CI upper bound is below -3 min/day, p < 0.05, and every guardrail holds.
Iterate if the direction is positive but the lift is below the MDE.
Kill if there's no improvement or the metric moves the wrong way.
- **Your persona pull your M2 persona, this anchors your audience:** The Fleet Coordinator

## Set your goal, then your audience
- **Primary GTM goal awareness · engagement · conversion, pick one:** Engagement
- **Why this goal? what makes this the right goal for this feature right now:** Engagement, because the feature deepens how existing Fleet Coordinators use RouteLogic in their daily workflow by making compliance logging a one-click step inside the product, measured by time per logged route and completion rate.
- **Target audience the specific segment your goal implies, be precise:** Fleet Coordinators at the three pilot accounts who already assign routes in RouteLogic and log compliance for each one.

## Size your launch
- **Launch tier S (minimal) · M (targeted) · L (multi-channel) · XL (full GTM):** S
- **Justification reach + revenue impact + what silence would risk:** Reach is narrow: one persona (Fleet Coordinators) at the three pilot accounts, all existing users, and nobody outside that group sees the change. There's no direct revenue impact, since the feature doesn't add a paid tier, a new buyer, or new pricing. It removes friction from a step coordinators already do. The risk of silence is low but not zero. Coordinators who don't know the 'Log compliance' button exists would keep taking the old route, which would only make the experiment results look weaker. Because the checklist writes to the same compliance record and leaves Manager Reporting untouched, the downside of a quiet rollout is small. A short in-product cue and a heads-up from the CS lead covers it, and anything bigger would be over-investing in a pilot-scale release.
- **Is this a launch or a release? does it need go-to-market, or can it just ship?:** Release. It ships into an existing workflow for existing users, with no new audience, positioning, or story to tell, so it doesn't need go-to-market. It does need light enablement: a short note to pilot coordinators and a tooltip on the new button. After the experiment, if the result clears the ship threshold and the guardrails hold, I'd revisit the tier before a wider rollout.

## Choose your top three channels and plan assets
- **Channel 1 owned / earned / paid, and why it reaches your audience:** Owned: in-app. A tooltip or banner on the Route Assignment screen pointing at the new "Log compliance" button. Coordinators open this screen every day to assign routes, so this reaches them at the exact moment of the old pain, with no extra effort from them. (The channel check doesn't apply here, because they're active users, not lapsed ones.)
- **Channel 2 owned / earned / paid, and why:** Owned: direct CS outreach. A short email plus a 10-15 minute walkthrough from the CS lead at each of the three pilot accounts. Coordinators are a small, known group, so a direct touchpoint is more reliable than a broadcast and gives you a chance to confirm the 14.6-minute baseline at each account.
- **Channel 3 owned / earned / paid, and why:** Earned: peer word-of-mouth. Ask one coordinator per account to try it first and show their teammates. Coordinators trust peers who do the same job, and it costs nothing. It also gives you real quotes for a wider rollout later
- **Enablement & assets what Sales / CS / Support need, plus the assets to build (one-pager, demo, etc.):** CS: Owns the rollout. Needs a 3-line talk track (what changed, what stayed the same, how to give feedback) and a baseline timing sheet for each account.
Support: Needs a short FAQ covering where the button is, why fields are pre-filled, how to edit a pre-filled value, and what happens on a failed check. Also an escalation path for wrong pre-fills.
Sales: Light touch only. A heads-up so they don't promise this beyond the pilot, plus the one-pager if a prospect asks.
Assets to build:
One-page summary for CS and Support.
A 60-second demo clip or GIF of the all-pass flow.
In-app tooltip copy.
Support FAQ.
CS talk track.

## Make it executable
- **Ownership named owner per key activity, individual, not department:** Taylor Smith, PM. Owns the plan and the ship/iterate/kill call.
Experiment readout and guardrail audit: [Analyst name]. Owns the 17-day read, the CUPED-adjusted analysis, and the ≥ 300-record accuracy audit per arm.
Instrumentation (silent time-on-task): [Engineer name]. Owns the logging and confirms it works before day 1.
Pilot account rollout and baseline timing: [CS lead name]. Owns the walkthroughs at all three accounts and confirming the 14.6-minute baseline.
Support FAQ and escalation path: [Support lead name].
In-app tooltip copy and demo clip: Taylor Smith or [Designer name].
- **Budget & resource gaps what costs extra, and any asset you can't currently build:** No new spend is needed, since the tier is S and no paid channel is used. What costs extra is people's time:

Analyst time for the accuracy audit (≥ 300 records per arm) and the readout.
Engineering time to instrument time-on-task before the test starts.
CS time for three account walkthroughs plus baseline timing.
- **Timeline Phase 1 beta → Phase 2 launch moment → Phase 3 post-launch:** Phase 1, beta (the experiment, 17 days): Before day 1, instrumentation is live, pre-period data is pulled, the baseline is confirmed at each account, and the in-app tooltip and CS talk track are ready. Days 1-3 are the learning curve and are reported as a trend. Days 4-17 are the primary analysis. No results are reviewed before day 17.
Phase 2, launch moment (read date and the days after): The analyst presents the result against the ship criteria and guardrails. If it ships, the CS lead tells the pilot accounts, the Support FAQ goes live, and the button and tooltip roll out to everyone in those accounts. If it iterates or is killed, you document what to change or why you're stopping.
Phase 3, post-launch (first 2-4 weeks after rollout): Keep watching time per route, completion rate, mismatch rate, and Manager Reporting CSAT (hard stop at 4.0). Collect CS and coordinator feedback, then decide whether to expand beyond the pilot, which is also when to revisit the launch tier.

## Define how you'll know it worked
- **Success metrics 2 to 3 metrics that match your GTM goal:** Median active time per logged route (primary): about 41% lower, saving at least 6 min/day (14.6 → ≤ 8.6 min/day), CUPED-adjusted, with the 95% CI upper bound below -3 min/day.
Checklist completion and adoption: the share of assigned routes that get logged, and the share logged through the new "Log compliance" button. Completion must stay within 2 pp of control. This is the engagement metric, because it shows coordinators doing the task inside the product.
Compliance record accuracy (guardrail): audit mismatch rate no more than 1 pp above control, on at least 300 records per arm.
- **Bad signal to watch for e.g. high reach, zero signups = message-market mismatch:** Time drops but mismatch rate rises: coordinators are rubber-stamping the pre-fills, so you've traded speed for accuracy on a regulatory record. Check whether the edit rate on pre-filled fields fell suspiciously low.
Time doesn't drop and adoption is low: coordinators aren't finding or trusting the button and are still using the old path. That's a discoverability or trust problem, not a design failure.
Completion falls more than 2 pp: coordinators are skipping logging, so the feature is adding friction somewhere.
Manager Reporting CSAT below 4.0 on 30+ responses: this is the hard stop. End the test and look at what changed in the record.
A big time drop in days 1-3 that fades by days 4-17: a novelty effect, so don't trust the early lift.
- **Most likely post-launch decision double-down · iterate · pivot · deprioritize, and what would trigger it:** Iterate. A 41% cut is an aggressive target, so the likeliest outcome is a positive lift that lands below the ship threshold. The trigger is the brief's own rule: direction is positive, but the effect is smaller than -6 min/day or the CI upper bound isn't below -3, with all guardrails intact. In that case, look at where the time still goes (missing pre-fill values, manual edits, failed-check handling) and fix that before widening the rollout.

If the result clears the ship threshold and every guardrail holds, the decision becomes double down: expand beyond the three pilot accounts and revisit the launch tier.
