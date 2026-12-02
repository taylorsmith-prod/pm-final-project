# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** Fleet Coordinator (dispatcher)
Role: A fleet coordinator at a mid-size 3PL who assigns and reassigns routes all day and relies on the dispatch dashboard to know where every driver and stop stands (UXR-02, UXR-09).
- **Goal, what is this user ultimately trying to achieve?:** Goal: To keep the fleet moving by getting every route assigned or reassigned quickly, with drivers acting on the current route and a dashboard the coordinator can trust.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** Friction: After reassigning a route in RouteLogic, the driver doesn't see the change for 8-15 minutes and gets no push notification (UXR-02, BUG-2044), so the driver keeps driving the old route. The coordinator has stopped trusting the app to deliver the change and runs a WhatsApp group alongside it.
- **External tools, the outside platforms or tools the user is forced to use:** The research documents one external tool for the Fleet Coordinator: a WhatsApp group with drivers, which one dispatcher calls "the real system" (UXR-02). The sequence below is reconstructed from that quote and the related bug reports.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** Reassigns the route in RouteLogic after a disruption.
Knows the change won't reach the driver for 8-15 minutes (BUG-2044), so messages the driver in the WhatsApp group as well.
Checks the dashboard to see whether the driver is on the new route, but driver status lags 20-60 minutes and completed stops show "in progress" (BUG-2072, UXR-09), so the board can't confirm anything.
Falls back on the group chat to confirm the driver has the new route, and keeps the stop status in their head.
Repeats this for every reassignment, so the app becomes a record of intent while the chat does the real coordinating.
- **Core frustration, the exact moment the process feels most "broken":** Core frustration: The Fleet Coordinator does the right thing in the tool, and the tool doesn't get that action to the driver in time.

The exact moment it feels most broken: A disruption hits, the coordinator reassigns the route, and the driver keeps going the wrong way because the change takes ten to fifteen minutes to arrive with no alert (UXR-02, BUG-2044). The coordinator can't check the dashboard to catch it, since status lags by up to an hour (UXR-09, BUG-2072). The app fails at the moment speed matters most, so the coordinator reaches for WhatsApp.
- **The evidence, a specific quote or behavior from the research that proves this:** The evidence: UXR-02, Fleet dispatcher, mid-size 3PL:

"I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system."

Supporting: UXR-09, dispatcher, night shift: "A stop shows 'in progress' when it was delivered an hour ago. I can't trust the board."
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** https://github.com/taylorsmith-prod/pm-final-project/blob/c83a38e8ddede60c3068f84335abde3126fa61e1/02-discovery/velocity-future-state-journey.html
