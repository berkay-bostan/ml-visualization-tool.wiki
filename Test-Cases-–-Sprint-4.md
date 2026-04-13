

| ID | Test Scenario | Steps | Expected Result | Priority |
|----|--------------|------|----------------|----------|
| TC-401 | Feature Importance Chart | Open Step 6 | Chart visible, values between 0–1 | High |
| TC-402 | Sorting | Open Step 6 | Sorted descending | High |
| TC-403 | Clinical Names | Open Step 6 | Clinical names shown | High |
| TC-404 | Patient Selector | Select patient | Visualization updates | High |
| TC-405 | Waterfall Colors | Select patient | Red=Risk, Green=Safe | Medium |
| TC-406 | Caution Banner | Open Step 6 | Banner visible | Medium |
| TC-407 | What-if Analysis | Change inputs | Probability updates | Medium |
| TC-408 | Subgroup Table | Open Step 7 | Table visible | High |
| TC-409 | Sensitivity | Open Step 7 | Values calculated | High |
| TC-410 | Bias Trigger | Diff >10% | Banner shown | High |
| TC-411 | No Bias | Diff ≤10% | No banner | High |
| TC-412 | EU Checklist | Open Step 7 | 8 items, toggle works | Medium |
| TC-413 | Certificate | Call API | PDF generated | High |
| TC-414 | Performance | Generate PDF | <10 sec | Medium |
| TC-415 | End-to-End | Run full pipeline | No crash | Critical |