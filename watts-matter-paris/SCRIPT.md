# Watts Matter — Paris lightning edition

Cloud Native AI Summit · Paris 2026 · extended lightning edition

13 speaking slides + 3 untimed slides (VOLT Datacenters, About me and sources). Planned delivery 11:50, excluding untimed profiles; the timer counts down to the plan, not a strict ten-minute cutoff. Press T to start the timer, N for notes, F for fullscreen, P for print. Arrow keys move between slides; End opens the backup sources; press Left for the closing slide. VOLT Datacenters and About me come immediately before the closing slide, in that order.

| Slide | Target | Cumulative |
|---|---:|---:|
| 1. Watts Matter | 0:45 | 0:45 |
| 2. Where do watts fit? — AI infrastructure stack | 0:45 | 1:30 |
| 3. Power is a rate. Energy adds up. | 1:15 | 2:45 |
| 4. Your scheduler doesn't see the breaker | 0:55 | 3:40 |
| 5. Measure with Kepler | 1:00 | 4:40 |
| 6. Burning crude, refining nothing | 0:55 | 5:35 |
| 7. Shift with a power budget | 1:05 | 6:40 |
| 8. Paris: cheap power at lunchtime | 1:00 | 7:40 |
| 9. Pack workloads | 1:10 | 8:50 |
| 10. Production guardrails | 0:50 | 9:40 |
| 11. Recap — energy policy control loop | 1:00 | 10:40 |
| 12. Three moves | 0:45 | 11:25 |
| 13. VOLT Datacenters (untimed) | — | 11:25 |
| 14. About me (untimed) | — | 11:25 |
| 15. Close | 0:25 | 11:50 |

## Delivery

The complete per-slide notes are embedded in index.html. The VOLT Datacenters slide is untimed, uses the company profile from Beyond the Clouds (September 2026), and precedes About me and the closing slide. Treat the company capacity figures as initial or planned capacity; confirm current project status before presenting. The About me slide is also untimed and immediately precedes the closing slide. Briefly introduce your background if time allows, then close with the refinery metaphor. On slide 2, position energy-aware orchestration between the cloud-native and physical infrastructure layers: measure, shift, pack. On slide 3, spend 75 seconds establishing J (energy), W (J/s, power), Wh/kWh (energy), and the GPU example: 700 W × 1 h = 700 Wh = 0.7 kWh = 2.52 MJ. Then bridge to the scheduler: capacity is constrained by power, energy charges depend on accumulated energy. Tokens/s divided by W gives tokens/J. Compare like-for-like output quality and measurement boundaries. If necessary, save time elsewhere rather than rushing the units. On slide 11, recap the proposed energy policy control loop: telemetry, energy market and facility constraints feed a custom controller that coordinates Kueue admission, KEDA scaling and placement. The feedback loop compares results against SLOs and measured power. Explain that this is a proposed integration, not an existing all-in-one controller, and independent physical safety enforcement remains necessary. Keep the two questions on the opening slide, the one-second silence after the idle GPU, and the final three-line refinery metaphor. If short on time, compress the guardrails into one sentence and combine the action slide with the close.

## Before presenting

- Verify the original deck's French electricity-price example and NVIDIA rack figure against the cited source. The price example refers to wholesale day-ahead, not a customer tariff.
- If available, substitute a genuine DCGM plot for the explicitly illustrative idle GPU telemetry.
- Check your Kepler version and hardware support. The GPU attribution flag and metric names are carried over from the original deck.
- The quota example is conceptual, not an electrical safety mechanism. `power.acme.io/watts` is an illustrative custom Kubernetes extended resource that we define ourselves; neither Kubernetes, Kepler nor Kueue supplies it automatically. Implement a controller or device plugin to advertise modeled node capacity and have workloads request integer units (e.g. 700). Kueue accounts for requests against ClusterQueue quota; it does not measure watts or enforce electrical limits. Kepler/DCGM/PDU telemetry can inform a custom controller that updates the admission budget. Reserve physical headroom, coordinate shared rack limits and handle already-admitted jobs before shifting quota.
- Rehearse once with the timer. The deck has no external font or JS dependency. The Le Monde opening photograph is remotely hosted; check it loads, confirm reuse rights, and verify the offline fallback.

## Editorial changes

Added the AI stack positioning diagram immediately after the opening and the proposed energy policy control-loop recap immediately before the action slide, based on the two reference diagrams. Retained the visual energy-units primer. Cut the standalone token definition, detailed margin trends, section dividers, additional dashboard, full Kueue/KEDA YAML, standalone contribution slide and the full four-week roadmap. Keep the original manifests and full 25-minute version in GitHub; the revised deck is a drop-in replacement for index.html only if you choose to replace it.
