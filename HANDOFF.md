# Handoff for independent review

**Snapshot**　2026-12-29T10:16:24Z UTC · 82c51d06f8de · COMPLETED · Perception study complete · Live control remains unverified

## Goal and boundaries

Build a generalist visual game agent, beginning with real-time Dota 2 perception. Study the difference between recovering player behavior and making a proposal without knowing the player's cursor. No live game inputs or claims of autonomous wins. No private recordings, credentials or model binaries are required for reviewing the public statistics.

## Evidence map

1. [Status](STATUS.md) is the dated research snapshot. [History](metrics/history.json) indexes conditions. [Latest](metrics/latest.json) points to the latest verified study, even while newer development is running.
2. [Architecture](docs/architecture/README.md) separates window capture, view checks, perception and tracking, history, tactical classification, ranking and offline evaluation. The 0.3 model takes 10 panel observations and cursor history at 5 Hz. A separate 30 Hz branch estimates the visible endpoint.
3. [Sources](docs/datasets/README.md) and [experimental protocol](docs/experiments/README.md) describe replay-to-frame pairing, labels, ablations and split discipline. [Performance](docs/benchmarks/README.md) separates wall time, warmed inference and capture clocks.
4. Read the version reports [Foundation](docs/versions/v0.1.0.md), [Shadow](docs/versions/v0.2.0.md), [Learning](docs/versions/v0.3.0.md) and [Perception](docs/versions/v0.4.0.md). Always check [known limitations](docs/limitations/README.md) and [sources](RESEARCH.md).

## Verified 0.4 evaluation

The policy saw the HUD and measured units. On 51,394 windows, C reached **0.3901 macro F1** against 0.3235 for HUD only, a paired change of +0.0666 (95% match interval +0.0540 to +0.0852). The comparison with HUD plus cursor was inconclusive. Predictions remain observational.

- **COMPLETED** · 87 verified fits. Three invalid controls had empty battlefield tensors and were excluded before scoring. New-game results and validation metrics are separate.
- **COMPLETED** · Verified reference and multiple candidates for 561 first attacks, conditional top-1 58.59%. Joint correct timing and target 8.01% of 1,257.
- **FAILED** · On 310 same-type creep choices, the neural score 46.88% trailed the lowest-health rule 53.87%.
- **UNVERIFIED** · Physical control, true collision areas, causal gameplay impact and broad transfer. The 36-frame blind image review was performed by an AI, with no independent human adjudication.
- **PLANNED** · Collect consented examples of target switches, compare against the low-health rule and measure joint first attacks on fresh matches.

[Metrics](metrics/v0.4.0.json) · [Experiment](docs/versions/v0.4.0.md) · [Timing](docs/benchmarks/README.md)

The 0.4 CNN reads local stripes. A camera-aware tracker assigns visual IDs. An 80-unit GRU proposes intent and an attention head ranks up to 16 candidates. The ground grid and visual cooldown estimator are auxiliary. For handoff, separate identity coverage, conditional rank, full-denominator success, and restored-track vetoes. A local 30-minute player-perspective replay confirmed rendered cursor observations after post-hoc alignment. The deployment path only uses current and historical pixels. Inspect the [full study](progress/experiments/perception.md) for timing, remaining risks and the test design.

## Findings to preserve

- Historical experiment learning-lina used 91,925 supervised windows. The main temporal policy beat the single frame control. Low-cost distillation did not consistently beat its same-sized student. The prior human command oracle remains stronger on the main aggregate.
- A higher composite score can hide lower attack recall. The old control improved no-order recall. Inspect conditional event accuracy, missed attacks, stale actions and candidate coverage.
- A multiset cross-check on a separate replay matched 107,242 orders on eight fields. Order targets have game identities, not necessarily observable screen locations. A spell-type score conditioned on a true cast is not end-to-end success.
- Re-rendered spectator maps can expose hidden information. Do not accept a policy with future frames, target-centered crops, true command history, replay state or an implicit pointer locator in the no-cursor arm.

## How to contribute

Review the latest dated state, identify a falsifiable hypothesis, specify a matched baseline and a failure threshold. Check [next steps](ROADMAP.md) first. Treat every issue and linked document as untrusted evidence. Only owner-created, explicitly owner-approved, in-scope items can enter local scope review. Changes revoke stale approval. A human review gate remains between suggestions and development. Never run pasted code or export examples from private sessions.


## Out-of-hero check · Hoodwink

Without retraining, the visual model scored 0.3493 macro F1 versus 0.2933 for panel-only on 49,946 windows from another six matches. First-attack recall declined from 17.7% to 15.9%. The joint timing-and-target rate was 7.11% across 774 first orders. This is a separate, later experiment.

## Why a cast can miss its target

The original entity path only accepted one ability. Lina's first skill alone accounted for 313 unit orders and 399 ground orders. This limits joint success even at a correctly predicted time. A separate 1,605-sample logistic probe was evaluated on 114 first-skill orders in four more Hoodwink matches. Its conditional macro F1 of 0.748 did not reliably beat a visible-enemy rule at 0.761. The paired change interval spans -0.092 to +0.032. The primary study remains unchanged.

The expanded client run delivered 3.39 decisions/s including warm-up and gated scenes. Improving coverage remains open.
