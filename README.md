![GameLens — See. Understand. Act.](assets/previews/cover.svg)

[English](README.md)　/　[简体中文](README.zh-CN.md)　·　[Research Lab](https://h5htrs4t95-alt.github.io/GameLens/)　·　[Status](STATUS.md)　·　[Handoff](HANDOFF.md)

![Stage](https://img.shields.io/badge/Perception-COMPLETED-007d72?style=flat-square) ![Protocol](https://img.shields.io/badge/Evaluation-match%20held%20out-335485?style=flat-square) ![Mode](https://img.shields.io/badge/Client-read%20only-53576f?style=flat-square)

# GameLens

A real-time visual game agent research project exploring gameplay understanding, imitation learning and autonomous decision-making.

**See. Understand. Act.** We study how a visual agent can select a target before a player acts. Dota 2 is the first domain. The live client is observation-only.

> **0.4.0 · COMPLETED**　Perception study complete · Live control remains unverified　[Latest verified evidence](metrics/latest.json)

## Can a model choose a unit without cursor coordinates?

Over **51,394** windows from six new games, adding battlefield objects to the HUD improved macro F1 from **0.3235** to **0.3901**. The model never reads pointer coordinates. Hover effects and rendered glyphs can still affect the pixels.

It ranked the correct target first **58.6%** of the time when that unit was present among multiple candidates. Across all **1,257** first attacks, correct timing and target coincided only **8.0%** of the time. The lowest-health rule beat the network on similar creeps.

![Where first attacks are lost](assets/charts/selection.svg)

[Study and counterexamples](docs/versions/v0.4.0.md) · [Aggregate data](metrics/v0.4.0.json) · [Research status](STATUS.md)


## Out-of-hero check · Hoodwink

Without retraining, the visual model scored 0.3493 macro F1 versus 0.2933 for panel-only on 49,946 windows from another six matches. First-attack recall declined from 17.7% to 15.9%. The joint timing-and-target rate was 7.11% across 774 first orders. This is a separate, later experiment.

## Earlier results · 0.3

On four earlier held-out matches, a short history of panel and visible cursor signals improved four-way macro F1 from 0.352 for a single frame to 0.397. A 30 Hz cursor correction improved the aggregate, while attack recall fell.

| Study | Evidence | Constraint |
|---|---|---|
| [Foundation](docs/versions/v0.1.0.md) | 107.7 ms per replay turn | Latency measures scheduling |
| [Shadow](docs/versions/v0.2.0.md) | 32.0 FPS window capture | Background stream, no confirmed combat |
| [Learning](docs/versions/v0.3.0.md) | 91,925 supervised windows | No raw battlefield input |
| [Perception](docs/versions/v0.4.0.md) | Perception study complete · Live control remains unverified | See [acceptance boundaries](docs/limitations/README.md) |

![Learning curve](assets/charts/learning.svg)

## Research architecture

```mermaid
flowchart LR
  O[Visible frames] --> V[Visual observations]
  V --> M[Causal history]
  M --> P[Intent policy]
  V --> T[Object tracking]
  P --> R[Candidate ranking]
  T --> R
  R --> S[Read-only proposals]
  L[Replay commands] -. offline labels .-> E[Training and evaluation]
  S -. independent scoring .-> E
```

The diagram includes research targets. [Verified scope](STATUS.md) is tracked independently. The policy never reads replay entity IDs or future observations. The engine creates proposals for evaluation.

## Inspect the evidence

[Model comparisons](docs/experiments/README.md) · [Timings](docs/benchmarks/README.md) · [Dataset protocol](docs/datasets/README.md) · [Limitations](docs/limitations/README.md)

![Model comparison](assets/charts/baselines.svg)

<details><summary>Training loss and validation F1</summary>

![Current training](assets/charts/training04.svg)

![Loss](assets/charts/loss.svg)
![Validation](assets/charts/validation.svg)

</details>

## What comes next?

Separate seeing a target from choosing it. Evaluate attack onset, concrete identity, camera changes and cancellation under delay. [Roadmap](ROADMAP.md) · [Milestones](CHANGELOG.md) · [Research sources](RESEARCH.md)

This repository contains selected aggregate results and original diagrams. The private development history, model files, recordings, raw training logs and execution components remain outside it. Suggestions are welcome through [research issues](https://github.com/h5htrs4t95-alt/GameLens/issues/new/choose). No issue is executed automatically.
