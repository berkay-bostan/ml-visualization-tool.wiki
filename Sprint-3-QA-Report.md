# Sprint 3 – QA Metrics Report (Steps 4–5)

| Metric | What to Measure | Target / Threshold | Test Result | Status |
|------|------|------|------|------|
| Model Training Latency | Time taken for POST /api/train response | < 3000 ms | ~2100–2400 ms | PASS |
| Slider Debounce | Time between slider release and API call | 300 ms ± 50 ms | ~300–320 ms | PASS |
| KNN Canvas Redraw | Time from K change to canvas repaint | ≤ 16 ms | ~10–14 ms | PASS |
| Danger Banner Trigger | Sensitivity < 50% scenario tested | Banner appears correctly | Appears at 48%, hides at 55% | PASS |
| Metric Colour Thresholds | All 6 metrics color-coded correctly | Green / Amber / Red applied correctly | All thresholds correct | PASS |
| Comparison Table | Add multiple models and compare results | No duplicate rows; correct color coding | 6 models added, no duplicates | PASS |
| Domain Switching (Steps 4–5) | Switch domain and retrain model | Metrics update correctly | Tested on 5 domains successfully | PASS |

## QA Evaluation Summary

All performance and functional metrics for Steps 4–5 were tested successfully.

- Model training response time remained under the required 3-second threshold.
- Slider debounce behavior was consistent and prevented excessive API calls.
- KNN visualization updated smoothly within a single animation frame.
- Clinical safety mechanism (low sensitivity warning) triggered correctly.
- All evaluation metrics were displayed with accurate clinical color thresholds.
- Model comparison feature worked correctly without duplication issues.
- Domain switching resulted in correct retraining and metric updates.

All tested features meet the required quality standards and are marked as PASS.