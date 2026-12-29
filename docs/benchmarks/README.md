# Latency and throughput

| Experiment | Measurement | Boundary |
|---|---|---|
| foundation-stream | 130.944 ms p95, 9,000 responses | Recorded video, local generalist |
| shadow-background | 32.001 frames/s, 0 nonempty model proposals | Live background window. No semantic accuracy claim |
| learning-lina | 9.27 s | Sum of seed 301 training epochs only |

The standalone CPU replay and the live game have different costs. Capture throughput does not determine policy throughput. Do not rank different clocks or workloads together.

## 0.4 local replay

At 1920 × 1080 over 30 minutes the window delivered 31.99 frames/s, 8.11 full observations/s and 3.51 in-budget outputs/s. Published decisions had P95 28.00 ms. The new-game command metrics are a separate offline result.

## Expanded observation stack

Another local Drow Ranger replay test ran for 30 minutes and included preview serialization. It captured 31.99 FPS, ran full perception at 7.94 Hz and processed 25.41 visual updates/s including optical flow. Published decisions averaged 3.39 Hz. P95 through proposal was 31.85 ms, excluding browser paint. Invalid visuals, identity checks and warm-up reduced coverage. There was no action execution.

On separate development video, 108,000 frames yielded 17,990 decisions. CPU FP32 was best for isolated single requests in the measured setup. GPU FP32 improved batch throughput. Low precision changed some predicted classes. See the supplement in the aggregate metric record.
