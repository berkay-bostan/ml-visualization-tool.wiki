# Sprint 2 Metrics

This page defines the quality metrics used to evaluate Sprint 2 features.

| Metric | What to Measure | Target / Threshold |
|------|------|------|
| CSV Upload Success Rate | Test with 5 valid + 5 invalid files | 100% correct handling (accept valid, reject invalid with friendly error) |
| Column Mapper Gate | Attempt Step 3 before and after save | Step 3 blocked before save; accessible after save — 0 bypass bugs |
| Step 3 Controls | All 4 dropdowns + slider functional | All options selectable; apply button triggers API call |
| Domain Count (Step 1) | How many domains update Step 1 text correctly | All 20 domains return correct clinical context text |
| Test Coverage | User stories with passing test cases ÷ total done stories | 100% of completed stories have passing tests |