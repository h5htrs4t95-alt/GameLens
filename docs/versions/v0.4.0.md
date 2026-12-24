# 0.4.0 · Perception

**Question**　Can a policy propose a directed attack and identify its exact visible target without human cursor history?

**Design**　Compare HUD only, HUD and cursor, HUD and battlefield objects, and all three. Keep replay labels offline. Reject ambiguous mappings. Report availability separately from conditional top-k ranking. Use camera motion to update a proposal only while the target is visible.

**Precursor audit**　Across 7,512 restarts the previous high-frequency model gained 83 correct moves but lost 69 attacks and 9 spells. This result belongs to the older cohort.

**Next**　[Read the dated research state](../../STATUS.md) before drawing any capability conclusion.
