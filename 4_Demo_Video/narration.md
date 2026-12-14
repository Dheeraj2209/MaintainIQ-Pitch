# MaintainIQ demo video: narration script

Two and a half minutes. Every screen is the real product, recorded while it ran: a real run-to-failure bearing (XJTU-SY Bearing1_1) replayed through the live system at 60× speed, live sensor nodes over MQTT, real alert emails, and the full alert → work order → repair → health reset workflow.

| # | Scene | Narration |
|---|---|---|
| 1 | Title card: MaintainIQ over the lit bearing photo | Every bearing gives a warning before it fails. Most plants never hear it. MaintainIQ does. |
| 2 | The closed loop: sense, predict, alert, act, learn | It reads vibration from every machine, every minute, predicts how long each bearing has left, and turns that into the right action, for the right person. |
| 3 | Fleet dashboard: zoom risk horizon, shortest remaining life, machines at risk | This is the whole fleet at a glance. The risk horizon shows when the next machine needs attention. The machines with the least life left sit at the top, and every machine at risk is ranked by urgency. |
| 4 | Sensor nodes page: online count, signal strength | Each machine carries a small vibration sensor node. Here, three nodes are streaming live, and their signal, buffer and heartbeat are checked every few seconds. |
| 5 | Ingestion page: pick Bearing1_1, speed x60, Start replay | Now let's watch a real bearing fail. This one ran on a test rig until it broke. We'll replay its whole two-hour life, sixty times faster, through the live system. |
| 6 | Time-lapse of the machine page as the bearing degrades | First, MaintainIQ spends twenty readings learning this machine's healthy baseline. Then it starts forecasting. As wear sets in and vibration climbs, the predicted remaining life counts down, and the machine moves from degrading, to faulty, to critical. |
| 7 | Alerts page with the new alert, then the alert emails | The moment it crosses the line, an alert opens, and the right people are paged by email. |
| 8 | Phone view of the same alert | On the plant floor, the same alert is on the technician's phone, one tap to acknowledge, raise a work order, or see why. |
| 9 | Why this alert: triggering readings and key factors | And every alert explains itself: the readings that triggered it, and what changed most against this machine's own healthy baseline. |
| 10 | Create a work order from the alert, assign a technician | One click raises a work order, assigned to a technician. If nobody responds, it escalates to the next level. |
| 11 | Start, complete with health reset, machine back to baseline | When the repair is done, the technician closes it out, and the machine's health resets, ready to learn its new baseline. |
| 12 | Results: 15 of 15 warned, false-alarm comparison | The model is proven on bearings it had never seen. Tested one at a time, it warned before failure on all fifteen, with about three times fewer false alarms than common alternatives. |
| 13 | Learning loop, then closing card with the GitHub link | Every confirmed repair becomes new training data, so the model gets sharper on your own machines. MaintainIQ. Know which machine will fail, roughly when, and what to do about it. |

Voice: Kokoro text-to-speech (`af_heart`), generated locally.
