# Watts Matter — Paris lightning edition

Cloud Native AI Summit · Paris 2026 · extended lightning edition

17 speaking slides + 3 untimed slides (VOLT Datacenters, About me and sources). Planned delivery 15:30, excluding untimed profiles; the timer counts down to the plan, not a strict ten-minute cutoff. Press T to start the timer, N for notes, F for fullscreen, P for print. Arrow keys move between slides; End opens the backup sources; press Left for the closing slide. VOLT Datacenters and About me come immediately before the closing slide, in that order.

| Slide | Target | Cumulative |
|---|---:|---:|
| 1. Watts Matter | 0:45 | 0:45 |
| 2. Where do watts fit? — AI infrastructure stack | 0:45 | 1:30 |
| 3. Power is a rate. Energy adds up. | 1:15 | 2:45 |
| 4. The thesis — tokens are the new oil | 0:45 | 3:30 |
| 5. Paris: cheap power at lunchtime | 1:00 | 4:30 |
| 6. Your scheduler doesn't see the breaker | 0:55 | 5:25 |
| 7. Jevons' paradox — token economics | 1:00 | 6:25 |
| 8. Burning crude, refining nothing | 0:55 | 7:20 |
| 9. Measure with Kepler | 1:00 | 8:20 |
| 10. Meet Kepler — project and adopters | 1:00 | 9:20 |
| 11. Shift with a power budget | 1:05 | 10:25 |
| 12. Pack workloads | 1:10 | 11:35 |
| 13. Production guardrails | 0:50 | 12:25 |
| 14. Recap — energy policy control loop | 1:00 | 13:25 |
| 15. Three moves | 0:45 | 14:10 |
| 16. Carbon accounting — AI vs train | 0:55 | 15:05 |
| 17. VOLT Datacenters (untimed) | — | 15:05 |
| 18. About me (untimed) | — | 15:05 |
| 19. Close | 0:25 | 15:30 |

## Delivery

The complete per-slide notes are embedded in index.html. The VOLT Datacenters slide is untimed, uses the company profile from Beyond the Clouds (September 2026), and precedes About me and the closing slide. Treat the company capacity figures as initial or planned capacity; confirm current project status before presenting. The About me slide is also untimed and immediately precedes the closing slide. Briefly introduce your background if time allows, then close with the refinery metaphor. On slide 2, position energy-aware orchestration between the cloud-native and physical infrastructure layers: measure, shift, pack. On slide 3, spend 75 seconds establishing J (energy), W (J/s, power), Wh/kWh (energy), and the GPU example: 700 W × 1 h = 700 Wh = 0.7 kWh = 2.52 MJ. Then bridge to the scheduler: capacity is constrained by power, energy charges depend on accumulated energy. Tokens/s divided by W gives tokens/J. Compare like-for-like output quality and measurement boundaries. If necessary, save time elsewhere rather than rushing the units. On slide 4, state the core thesis: tokens are the new oil (the refined product), energy is the crude, and GPU factories are the refineries. Emphasize useful tokens per joule and lower cost per useful token, including facility overhead. This is an economic metaphor, not a literal conversion of energy into matter. On slide 5, establish French electricity price variability and explain that time of consumption matters as well as total energy. On slide 7, use the rhetorical commercial question from Hanoi: how can I make money if my commodity gets cheaper? Illustrate Jevons’ paradox with half the energy per token and three times the demand, yielding 50% more total energy. Efficiency can induce greater demand; it is not inevitable. Argue for optimization and tuning, while measuring absolute energy and carbon. On slide 8, show the idle GPU as a concrete waste example before introducing Kepler on slide 9. On slide 10, introduce the Kepler project, its legacy dashboard screenshot, public repository and self-identified adopters. The rewrite began at v0.10.0; GPU monitoring remains experimental. On slide 14, recap the proposed energy policy control loop: telemetry, energy market and facility constraints feed a custom controller that coordinates Kueue admission, KEDA scaling and placement. The feedback loop compares results against SLOs and measured power. Explain that this is a proposed integration, not an existing all-in-one controller, and independent physical safety enforcement remains necessary. On slide 16, compare AI-assisted preparation with the one-way Amsterdam–Paris train journey. The final HTML and script contain approximately 16–21k text/code tokens by a rough character-based estimate (3–4 characters/token, excluding embedded logo and QR assets); this is not the total AI session usage. The 100k output-token-equivalent scenario is illustrative, not measured: 1–4 J/token gives 27.8–111.1 Wh; at an assumed 400 gCO₂e/kWh, this is 11.1–44.4 g CO₂e. Eurostar/EcoRes (2024) reports 3.0 kg CO₂ per passenger per journey. The ratio is 0.37–1.48%, with different accounting boundaries. Benchmark examples: [Joule 2026](https://doi.org/10.1016/j.joule.2026.102430), 0.11 Wh/389 output tokens and 9.30 Wh/8,968 output tokens, roughly 1.0 and 3.7 J/token respectively, not ChatGPT measurements. Train source: [Eurostar sustainability](https://www.eurostar.com/be-en/sustainability). Actual session token usage, serving hardware and grid are unknown; exclusions include training, embodied emissions and unmodeled overhead. Replace scenario inputs with real provider telemetry if available. Keep the two questions on the opening slide, the one-second silence after the idle GPU, and the final three-line refinery metaphor. If short on time, compress the guardrails into one sentence and combine the action slide with the close.

## Before presenting

- Verify the original deck's French electricity-price example and NVIDIA rack figure against the cited source. The price example refers to wholesale day-ahead, not a customer tariff.
- If available, substitute a genuine DCGM plot for the explicitly illustrative idle GPU telemetry.
- Check your Kepler version and hardware support. The GPU attribution flag and metric names are carried over from the original deck.
- The quota example is conceptual, not an electrical safety mechanism. `power.acme.io/watts` is an illustrative custom Kubernetes extended resource that we define ourselves; neither Kubernetes, Kepler nor Kueue supplies it automatically. Implement a controller or device plugin to advertise modeled node capacity and have workloads request integer units (e.g. 700). Kueue accounts for requests against ClusterQueue quota; it does not measure watts or enforce electrical limits. Kepler/DCGM/PDU telemetry can inform a custom controller that updates the admission budget. Reserve physical headroom, coordinate shared rack limits and handle already-admitted jobs before shifting quota.
- Rehearse once with the timer. The deck has no external font or JS dependency. The Le Monde opening photograph is remotely hosted; check it loads, confirm reuse rights, and verify the offline fallback.

## Editorial changes

Added the AI stack positioning diagram immediately after the opening and the proposed energy policy control-loop recap immediately before the action slide, based on the two reference diagrams. Retained the visual energy-units primer. Cut the standalone token definition, detailed margin trends, section dividers, additional dashboard, full Kueue/KEDA YAML, standalone contribution slide and the full four-week roadmap. Keep the original manifests and full 25-minute version in GitHub; the revised deck is a drop-in replacement for index.html only if you choose to replace it.
