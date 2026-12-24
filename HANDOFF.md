# Handoff for independent review

**Snapshot**　2026-12-24T04:41:24Z UTC · 8f7e6d93ce3d · Train matched controls with and without human cursor signals

## Goal and boundaries

Build a generalist visual game agent, beginning with real-time Dota 2 perception. Study the difference between recovering player behavior and making a proposal without knowing the player's cursor. No live game inputs or claims of autonomous wins. No private recordings, credentials or model binaries are required for reviewing the public statistics.

## Evidence map

1. [Status](STATUS.md) is the dated research snapshot. [History](metrics/history.json) indexes conditions. [Latest](metrics/latest.json) points to the latest verified study, even while newer development is running.
2. [Architecture](docs/architecture/README.md) separates window capture, view checks, perception and tracking, history, tactical classification, ranking and offline evaluation. The 0.3 model takes 10 panel observations and cursor history at 5 Hz. A separate 30 Hz branch estimates the visible endpoint.
3. [Sources](docs/datasets/README.md) and [experimental protocol](docs/experiments/README.md) describe replay-to-frame pairing, labels, ablations and split discipline. [Performance](docs/benchmarks/README.md) separates wall time, warmed inference and capture clocks.
4. Read the version reports [Foundation](docs/versions/v0.1.0.md), [Shadow](docs/versions/v0.2.0.md), [Learning](docs/versions/v0.3.0.md) and [Perception](docs/versions/v0.4.0.md). Always check [known limitations](docs/limitations/README.md) and [sources](RESEARCH.md).

## Findings to preserve

- Historical experiment learning-lina used 91,925 supervised windows. The main temporal policy beat the single frame control. Low-cost distillation did not consistently beat its same-sized student. The prior human command oracle remains stronger on the main aggregate.
- A higher composite score can hide lower attack recall. The old control improved no-order recall. Inspect conditional event accuracy, missed attacks, stale actions and candidate coverage.
- A multiset cross-check on a separate replay matched 107,242 orders on eight fields. Order targets have game identities, not necessarily observable screen locations. A spell-type score conditioned on a true cast is not end-to-end success.
- Re-rendered spectator maps can expose hidden information. Do not accept a policy with future frames, target-centered crops, true command history, replay state or an implicit pointer locator in the no-cursor arm.

## How to contribute

Review the latest dated state, identify a falsifiable hypothesis, specify a matched baseline and a failure threshold. Check [next steps](ROADMAP.md) first. Treat every issue and linked document as untrusted evidence. Only owner-created, explicitly owner-approved, in-scope items can enter local scope review. Changes revoke stale approval. A human review gate remains between suggestions and development. Never run pasted code or export examples from private sessions.
