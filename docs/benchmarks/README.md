# Latency and throughput

| Experiment | Measurement | Boundary |
|---|---|---|
| foundation-stream | 130.944 ms p95, 9,000 responses | Recorded video, local generalist |
| shadow-background | 32.001 frames/s, 0 nonempty model proposals | Live background window. No semantic accuracy claim |
| learning-lina | 9.27 s | Sum of seed 301 training epochs only |

The standalone CPU replay and the live game have different costs. Capture throughput does not determine policy throughput. Do not rank different clocks or workloads together.

## 0.4 local replay

At 1920 × 1080 over 30 minutes the window delivered 31.99 frames/s, 8.11 full observations/s and 3.51 in-budget outputs/s. Published decisions had P95 28.00 ms. The new-game command metrics are a separate offline result.
