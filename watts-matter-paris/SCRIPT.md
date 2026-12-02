# Watts Matter — Paris lightning edition

Cloud Native AI Summit · Paris 2026 · 10-minute slot

10 speaking slides + 1 backup sources slide. Planned delivery 8:50, with 1:10 buffer. Press T to start the timer, N for notes, F for fullscreen, P for print. Arrow keys move between slides; End opens backup sources.

| Slide | Target | Cumulative |
|---|---:|---:|
| 1. Watts Matter | 0:45 | 0:45 |
| 2. Your scheduler doesn't see the breaker | 0:55 | 1:40 |
| 3. Measure with Kepler | 1:00 | 2:40 |
| 4. Burning crude, refining nothing | 0:55 | 3:35 |
| 5. Shift with a power budget | 1:05 | 4:40 |
| 6. Paris: cheap power at lunchtime | 1:00 | 5:40 |
| 7. Pack workloads | 1:10 | 6:50 |
| 8. Production guardrails | 0:50 | 7:40 |
| 9. Three moves | 0:45 | 8:25 |
| 10. Close | 0:25 | 8:50 |

## Delivery

The complete per-slide notes are embedded in index.html. Keep the two questions on the opening slide, the one-second silence after the idle GPU, and the final three-line refinery metaphor. If short on time, compress the guardrails into one sentence and combine the action slide with the close.

## Before presenting

- Verify the original deck's French electricity-price example and NVIDIA rack figure against the cited source. The price example refers to wholesale day-ahead, not a customer tariff.
- If available, substitute a genuine DCGM plot for the explicitly illustrative idle GPU telemetry.
- Check your Kepler version and hardware support. The GPU attribution flag and metric names are carried over from the original deck.
- The quota example is conceptual, not an electrical safety mechanism. Validate advertised resources and workload requests; reserve physical headroom and handle already-admitted jobs before shifting quota.
- Rehearse once with the timer. The visual assets and typography are local/inline, with no external font or JS dependency.

## Editorial changes

Cut the standalone watt/token definitions, detailed margin trends, section dividers, additional dashboard, full Kueue/KEDA YAML, standalone contribution slide and the full four-week roadmap. Keep the original manifests and full 25-minute version in GitHub; the revised deck is a drop-in replacement for index.html only if you choose to replace it.
