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
