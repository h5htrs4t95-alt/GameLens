# Latest snapshot

2026-12-29T10:16:24Z UTC · COMPLETED · Perception study complete · Live control remains unverified

[Status](../STATUS.md) · [Handoff](../HANDOFF.md)

## Verified 0.4 evaluation

The policy saw the HUD and measured units. On 51,394 windows, C reached **0.3901 macro F1** against 0.3235 for HUD only, a paired change of +0.0666 (95% match interval +0.0540 to +0.0852). The comparison with HUD plus cursor was inconclusive. Predictions remain observational.

- **COMPLETED** · 87 verified fits. Three invalid controls had empty battlefield tensors and were excluded before scoring. New-game results and validation metrics are separate.
- **COMPLETED** · Verified reference and multiple candidates for 561 first attacks, conditional top-1 58.59%. Joint correct timing and target 8.01% of 1,257.
- **FAILED** · On 310 same-type creep choices, the neural score 46.88% trailed the lowest-health rule 53.87%.
- **UNVERIFIED** · Physical control, true collision areas, causal gameplay impact and broad transfer. The 36-frame blind image review was performed by an AI, with no independent human adjudication.
- **PLANNED** · Collect consented examples of target switches, compare against the low-health rule and measure joint first attacks on fresh matches.

[Metrics](../metrics/v0.4.0.json) · [Experiment](../docs/versions/v0.4.0.md) · [Timing](../docs/benchmarks/README.md)

## Out-of-hero check · Hoodwink

Without retraining, the visual model scored 0.3493 macro F1 versus 0.2933 for panel-only on 49,946 windows from another six matches. First-attack recall declined from 17.7% to 15.9%. The joint timing-and-target rate was 7.11% across 774 first orders. This is a separate, later experiment.

## Why a cast can miss its target

The original entity path only accepted one ability. Lina's first skill alone accounted for 313 unit orders and 399 ground orders. This limits joint success even at a correctly predicted time. A separate 1,605-sample logistic probe was evaluated on 114 first-skill orders in four more Hoodwink matches. Its conditional macro F1 of 0.748 did not reliably beat a visible-enemy rule at 0.761. The paired change interval spans -0.092 to +0.032. The primary study remains unchanged.

The expanded client run delivered 3.39 decisions/s including warm-up and gated scenes. Improving coverage remains open.
