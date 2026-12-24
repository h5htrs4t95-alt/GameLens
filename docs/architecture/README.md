# System boundaries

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

[Module responsibilities](../../HANDOFF.md). The diagram includes ongoing research.
