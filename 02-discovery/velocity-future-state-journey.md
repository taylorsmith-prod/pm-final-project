# RouteLogic Velocity: Fleet Coordinator's Future-State Journey

**Strategy:** Reclaim operational simplicity by stripping away legacy noise, so the tool is the fastest way to do everyday work.

**Persona:** Fleet Coordinator (dispatcher). They want to assign and reassign routes quickly, trust what the board shows, and close out compliance without leaving the product, so the fleet keeps moving.

## Timeline

```
 (1) Start  ------>  (2) Reassign  ------>  (3) Trust  ------>  (4) Close out
 Fleet view          One step                the board           Compliance
 UXR-04, M3          UXR-02, BUG-2044        UXR-09, BUG-2072    M3 data
 [ coordinator ]     [ driver-linked ]       [ driver-linked ]   [ coordinator ]
```

## The 4 Stages

### 1. Start from the Core
- **User Action:** Opens Velocity, lands on the fleet view with Assign Routes and the live board up front -> zero menu hunting.
- **Internal State:** Sees what the day needs at a glance -> feels in control.
- **Pain Point Addressed:** Core actions on the home screen -> fixes the sprawl that hides the 5% frontline users need (UXR-04) and the 8.2-minute Assign Routes step against a 4.0 benchmark (M3).

### 2. Reassign in One Step
- **User Action:** Reassigns a route after a disruption -> change pushes to the driver at once, no side message.
- **Internal State:** Trusts the change will land -> feels safe moving on to the next problem.
- **Pain Point Addressed:** Push on route change -> replaces the 8-15 minute lag and the WhatsApp group (UXR-02, BUG-2044).

### 3. Trust the Board
- **User Action:** Glances at the dispatch board -> stop status reflects what drivers have done, no chat check needed.
- **Internal State:** Stops cross-checking messages -> feels the board is the real system.
- **Pain Point Addressed:** Live status -> fixes the 20-60 minute lag and stale "in progress" stops (UXR-09, BUG-2072).

### 4. Close Out Compliance in One Click
- **User Action:** Clicks Log compliance on an assigned route -> pre-filled checklist, one tap per check, one Submit.
- **Internal State:** Confirms instead of retyping -> feels the paperwork no longer takes over the day.
- **Pain Point Addressed:** Pre-filled single-screen checklist -> collapses the 14.6-minute compliance log (3.0 benchmark, 48% completion) (M3 workflow snapshot).

## 3 Competitive Advantages Over the Manual Workaround

1. **One reassignment, one record:** The change is made in the system and pushed to the driver with a timestamp -> auditable, where a WhatsApp message isn't tied to the route.
2. **Single source of truth:** The board becomes the real system -> no reconciling chat messages against the dashboard.
3. **Reporting-ready compliance:** The pre-filled checklist writes to the existing compliance record -> Manager Reporting output stays the same, protecting what enterprise buyers value.

## Notes

- Internal State entries are interpretations of UXR-02 and UXR-09 and should be validated in follow-up research.
- The push notification (Stage 2) and live status sync (Stage 3) go beyond B1, whose PRD excludes push and driver-facing alerts; confirm scope.
- Stage 4 rests on M3 data, because the M2 research has no coordinator quote about compliance logging.
