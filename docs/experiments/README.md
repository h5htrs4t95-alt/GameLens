# Learning from gameplay

A causal model predicts the first hero command in the next 200 ms. Labels are quiet, move, attack and spell. A quiet window may contain ongoing activity. Match-level partitions contain every derived slice. Epoch and probability choices use validation only. Three independent initializations use seeds 301, 302 and 303.

| Arm | Macro F1 | Accuracy | Active accuracy | Quiet recall |
|---|---:|---:|---:|---:|
| majority | 0.1729 | 0.5285 | 0.0000 | 1.0000 |
| rules | 0.2867 | 0.4278 | 0.4000 | 0.4526 |
| uniform | 0.1991 | 0.2499 | 0.2500 | 0.2498 |
| previous_truth | 0.4347 | 0.6008 | 0.5123 | 0.6797 |
| current | 0.3520 | 0.5060 | 0.5292 | 0.4853 |
| t | 0.3973 | 0.5309 | 0.5585 | 0.5063 |
| cnn | 0.4021 | 0.5260 | 0.5495 | 0.5050 |
| panel | 0.3294 | 0.4626 | 0.4373 | 0.4852 |
| cursor | 0.3542 | 0.5361 | 0.4587 | 0.6052 |
| kd | 0.3691 | 0.5021 | 0.5298 | 0.4774 |
| hybrid | 0.3956 | 0.5236 | 0.5752 | 0.4775 |
| rapid | 0.4127 | 0.5628 | 0.5409 | 0.5822 |
| sparse | 0.4021 | 0.5441 | 0.5386 | 0.5490 |
| pseud | 0.4029 | 0.5412 | 0.5421 | 0.5404 |

The previous-truth arm has additional information and rapid uses a higher cursor rate. The native generalist had no nonempty outputs on the shared restricted observation. Its score on 1,453 matched windows must not be compared to full-cohort scores. A separate full-image positive control yielded 212 active turns out of 300, without synchronized ground truth.

A previous implementation passed integer availability to a Boolean rule. Casting it correctly changed only the rule predictions. The figures above reflect that correction. [Metric record](../../metrics/v0.3.0.json)

## Frozen study · perception-lina-frozen

The 5 Hz classifier forecasts the first hero command in the next 200 ms. A uses panel cells only. B adds a rendered arrow location. C adds the visible battlefield to A. D sees all three signals. E feeds back probabilities from its own finite history. Each arm uses the same 76,692 parameters and 12 training epochs. The t03, rapid03 and sparse03 models use their original weights on the same new windows. Historical reports use other cohorts.

| Arm | Macro F1 | Active accuracy | Attack recall | Cast recall | First attack recall |
|---|---:|---:|---:|---:|---:|
| A | 0.3235 | 0.412 | 0.175 | 0.108 | 0.143 |
| B | 0.3891 | 0.508 | 0.317 | 0.198 | 0.274 |
| C | 0.3901 | 0.525 | 0.299 | 0.197 | 0.246 |
| D | 0.4278 | 0.586 | 0.404 | 0.236 | 0.381 |
| E | 0.3931 | 0.532 | 0.337 | 0.203 | 0.291 |
| onset | 0.3919 | 0.523 | 0.402 | 0.191 | 0.377 |
| set | 0.3921 | 0.544 | 0.331 | 0.222 | 0.279 |
| stripe | 0.3873 | 0.514 | 0.320 | 0.205 | 0.297 |
| friendly | 0.3790 | 0.524 | 0.302 | 0.112 | 0.238 |
| self | 0.3741 | 0.563 | 0.260 | 0.121 | 0.178 |
| field | 0.3848 | 0.574 | 0.450 | 0.134 | 0.384 |
| coarse | 0.3832 | 0.506 | 0.397 | 0.270 | 0.347 |
| nohurt | 0.3848 | 0.490 | 0.305 | 0.213 | 0.265 |
| delay | 0.3641 | 0.539 | 0.370 | 0.194 | 0.323 |
| short | 0.3911 | 0.506 | 0.315 | 0.237 | 0.283 |
| drop | 0.3903 | 0.520 | 0.315 | 0.241 | 0.264 |
| quarter | 0.3706 | 0.476 | 0.378 | 0.227 | 0.335 |
| half | 0.3802 | 0.496 | 0.362 | 0.294 | 0.315 |
| t03 | 0.3874 | 0.530 | 0.367 | 0.161 | 0.289 |
| rapid03 | 0.4002 | 0.522 | 0.288 | 0.146 | 0.240 |
| sparse03 | 0.3888 | 0.514 | 0.301 | 0.162 | 0.238 |

![Matched comparison](../figures/perception.svg)

Across three seeds, C minus A was +0.0666 and D minus B was +0.0387. C minus B was +0.0011 with interval [-0.0104, +0.0151]. E changed the C score by +0.0030. Intervals use 5,000 whole-game resamples across only six matches. A shared player or patch can reduce independence.

## Finding the first target

Require a directed attack after one second free of attack orders. Join the recorded handle with replay geometry and an independently visible health stripe. Ignore ambiguous mappings for conditional ranking, but retain them as unconfirmed in the joint denominator. A track needs at least two appearances. At most 16 candidates within 455 px of a recognized self are passed to the ranker.

- 1,257 first attacks → 900 with verified reference → 591 in set → 561 in multi-candidate ranking.
- Conditional top-1 58.59%, top-3 93.35%, nearest 25.67%, lowest health 47.59%.
- Joint timing, unit and score threshold 0.35 gave 115, 100 and 87 verified calls. An additional deployment guard drops just-recovered tracks, leaving 113, 99, 84.
- Same-type creeps were harder. Learned 46.88% versus lowest health 53.87%. This comparison uses 310 multi-candidate cases.
- Conditional single-target spell rank 71.07% on 159 windows. Timing, ability and target together 2.02% across 380 orders.

## Diagnostics

Bar AP50 was 0.816 on 36 frames with 196 blind-read health stripes. Box thickness and identity uncertainty limit interpretation. The tracking IDF1 proxy rose from 0.217 to 0.309. Camera correction helps local continuity. Long reappearance remains difficult.

On 2,796 development windows, changing the white arrow pixels changed 109 classifications, compared to 9 in the shifted-area control. Both perturb the scene. Cursor-free inputs cannot establish full independence from visible player behavior.

A separate local spectator run observed 30 minutes of Drow Ranger. Capture 31.99 FPS, full perception 8.11 Hz, valid decisions 3.51 Hz, published P95 28.00 ms. These rates measure client observation, including rejected scenes and warm-up in the wall-clock denominator. The timing distribution is for completed decisions only.

The next study needs independently checked identity, a better trigger and consented motor data. Do not tune on these games. [Numerical study](../../metrics/v0.4.0.json)


## Out-of-hero check · Hoodwink

Without retraining, the visual model scored 0.3493 macro F1 versus 0.2933 for panel-only on 49,946 windows from another six matches. First-attack recall declined from 17.7% to 15.9%. The joint timing-and-target rate was 7.11% across 774 first orders. This is a separate, later experiment.

**Design**　Six additional games with separate replay digests, three on each team. The lowest file sizes among eligible games were chosen within sides to control transfer cost. Each clip covers the first 30 minutes. The held-out labels were joined only after visual prediction. Shared player identity and game-version effects cannot be excluded. The paired 95% game interval for C minus A was [+0.0423, +0.0714]. Ability group labels do not carry across heroes.

**Counterexample**　Only 250 decisions had multiple candidates including the recorded target. Conditional top-1 was 69.20% against 48.40% for the lowest-health rule. Switching to that rule for two or more same-side creeps without an enemy hero yielded 69.33% conditional success and 6.68% joint success. The interval on the joint difference includes zero. Keep the original comparison intact.

**Implementation check**　Repeating seed 301 from a saved fourth epoch reproduced the original numerical weights byte for byte. We counted this as a reproducibility check. The deployment measurements are documented separately.

## Expanded observation stack

Another local Drow Ranger replay test ran for 30 minutes and included preview serialization. It captured 31.99 FPS, ran full perception at 7.94 Hz and processed 25.41 visual updates/s including optical flow. Published decisions averaged 3.39 Hz. P95 through proposal was 31.85 ms, excluding browser paint. Invalid visuals, identity checks and warm-up reduced coverage. There was no action execution.

On separate development video, 108,000 frames yielded 17,990 decisions. CPU FP32 was best for isolated single requests in the measured setup. GPU FP32 improved batch throughput. Low precision changed some predicted classes. See the supplement in the aggregate metric record.

## Why a cast can miss its target

The original entity path only accepted one ability. Lina's first skill alone accounted for 313 unit orders and 399 ground orders. This limits joint success even at a correctly predicted time. A separate 1,605-sample logistic probe was evaluated on 114 first-skill orders in four more Hoodwink matches. Its conditional macro F1 of 0.748 did not reliably beat a visible-enemy rule at 0.761. The paired change interval spans -0.092 to +0.032. The primary study remains unchanged.
