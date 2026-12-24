# GameLens · research status

| Field | Last recorded value |
|---|---|
| Version | 0.4.0 · Perception |
| Stage | **RUNNING** · Seal models and scoring rules before independent evaluation |
| Observed | 2026-12-24T09:27:57Z UTC |
| Development revision | `77d166249be2` |
| Training | encoder · COMPLETED · epoch 12/12 · last observed 2026-12-24T09:18:19+00:00 |
| Next | Score frozen policies on unseen games |
| Human assistance | No blocking request recorded. Human input studies require new consent. |

This is a point-in-time snapshot. A stopped publisher leaves the previous timestamp in place. [Latest verified metrics](metrics/latest.json) are independent of work in progress.

## Verified baseline

0.3 Temporal GRU · 0.3973 macro F1, +0.1106 versus fixed rules. Only 185 of 1151 true cast windows passed both the action and spell group checks. The old high-rate arm's net gain after a quiet window was five correct calls.

## Research log

- **COMPLETED**　Reproduce the missing-cursor failure
- **COMPLETED**　Validate screen targets against offline replay geometry
- **COMPLETED**　Evaluate detection and role assignment on visible bars
- **COMPLETED**　Measure camera compensation and track continuity
- **COMPLETED**　Train matched controls with and without human cursor signals
- **COMPLETED**　Test directed attack timing and candidate ranking
- **RUNNING**　Seal models and scoring rules before independent evaluation
- **PLANNED**　Score frozen policies on unseen games
- **PLANNED**　Check read-only inference, review and data controls
- **PLANNED**　Review evidence and document remaining gaps

## Limits and current checks

- Screen-to-entity correspondence requires independent geometric and visual agreement.
- Report unmapped targets and missed detections alongside conditional scores.
- The same supervision, time horizon and seed schedule must be used across inputs.
- Small match counts limit inference across players and game patches.
- A valid client capture alone cannot establish a stable player camera.
- No synchronized participant keyboard or mouse demonstration is in this study.
- New evaluation games remain sealed during model selection.

Test correspondence before using automatic labels. Audit the signals available to a cursor-free policy and score failures separately. Use matched data, separate game splits and a fixed horizon.

Status vocabulary · PLANNED / RUNNING / COMPLETED / FAILED / BLOCKED / UNVERIFIED.

[Handoff](HANDOFF.md) · [Experiment history](metrics/history.json) · [Changes](CHANGELOG.md)
